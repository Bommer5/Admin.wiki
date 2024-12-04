# Rapport de Troubleshooting DNS

## Identification du problème

Le problème rencontré dans l'infrastructure concerne la résolution des noms de domaine. Bien que la machine dispose d'une adresse IP valide, la résolution DNS échoue. J'ai d'abord vérifié la connectivité réseau en effectuant un **ping** vers l'adresse **`8.8.8.8`** (serveur DNS de Google), ce qui a fonctionné, confirmant que la connectivité réseau était présente. Cependant, un **ping** vers **`google.com`** a échoué, ce qui indique un problème avec la résolution des noms de domaine.

### Ping vers 8.8.8.8 (fonctionne)

```bash
![Ping vers 8.8.8.8](https://github.com/user-attachments/assets/35dd7882-3a94-43f4-9004-0245b4a8a24f)
Ping vers google.com (échec)
bash
Copier le code
![Ping vers google.com](https://github.com/user-attachments/assets/27b650da-2533-4a61-8fa8-90e34ae0dc9d)
Cela indique clairement un problème avec la résolution des noms de domaine, bien que la connectivité IP soit présente.

Collecte des symptômes
Outil 1 : dig -x (commande DNS inverse)
Machine : Serveur de résolution DNS
Commande utilisée : dig -x 192.168.0.1
Paramètres : Aucune option particulière, commande de base pour tester la résolution inverse.
Résultat obtenu :
L'output a indiqué un statut REFUSED, signifiant que le serveur DNS a bien reçu la requête, mais l'a rejetée. L'avertissement "recursion requested but not available" indique que la récursion n'est pas disponible sur le serveur DNS, ce qui empêche la résolution de certains noms de domaine.

Capture d'écran de l'output de dig -x :
bash
Copier le code
![Dig -x](https://github.com/user-attachments/assets/56bbbb59-8369-46a8-b5bf-35c15a214e13)
Outil 2 : nslookup (commande pour interroger un serveur DNS)
Machine : Serveur de résolution DNS
Commande utilisée : nslookup google.com 192.168.0.2
Paramètres : Interroger un serveur DNS spécifique (192.168.0.2) pour résoudre google.com.
Résultat obtenu :
Cet output a montré également un problème de récursion. Le serveur 192.168.0.2 a refusé la requête de récursion, ce qui empêche de résoudre des domaines externes comme google.com. Le serveur DNS écoute correctement sur le port 53, comme il se doit pour le service DNS.

Capture d'écran de l'output de nslookup :
bash
Copier le code
![Nslookup](https://github.com/user-attachments/assets/6671a122-3ae3-4864-9a6a-0d03ae813db2)
Description du problème
L'erreur provient du fait que la récursion est désactivée ou mal configurée pour l'IP attribuée par le serveur DHCP. Cela empêche le serveur DNS de traiter correctement les demandes pour des domaines externes. Le lien entre les symptômes observés (réponse REFUSED et avertissement sur la récursion) et cette erreur est évident : le serveur DNS reçoit la requête, mais refuse de la traiter à cause de la configuration restrictive de la récursion.

Proposition de solution
La solution consiste à modifier la configuration du serveur DNS pour autoriser la récursion pour la plage d'IP attribuée par le DHCP. Cette modification peut être effectuée en ajustant les paramètres dans le fichier de configuration named.conf sur le serveur DNS.

Étapes à suivre :
Modifier le fichier named.conf :

Ajoutez la plage d'IP du DHCP dans les options de récursion, ou modifiez la directive pour autoriser la récursion depuis toutes les sources nécessaires.
Redémarrer le service DNS (named) :

Utilisez la commande suivante pour appliquer les modifications :
bash
Copier le code
sudo kill $(pidof named)
sudo systemctl start named
Vérifier la résolution DNS :

Après avoir effectué ces modifications, vérifiez si la résolution DNS fonctionne correctement en effectuant des ping vers google.com et woodytoys.lab.
Capture d'écran des tests après modification :
bash
Copier le code
![Ping après modification](https://github.com/user-attachments/assets/feb90ed4-e10f-4c82-8a99-9e6e0a195eb0)
Validation que le problème est résolu :
Après la modification de la configuration et le redémarrage du service DNS, les tests de ping vers google.com et woodytoys.lab ont montré que la résolution DNS fonctionne à nouveau correctement. Cela prouve que la configuration du serveur DNS a été correctement ajustée et que le problème a été résolu.

Conclusion
En suivant une méthode structurée, j'ai identifié et résolu un problème de récursion mal configurée sur le serveur DNS. La mise à jour de la configuration du fichier named.conf a permis de restaurer la fonctionnalité de résolution DNS pour toutes les plages d'IP nécessaires, et le service DNS a été rétabli avec succès.

Ce rapport suit une approche méthodique en identifiant d'abord le problème, en utilisant des outils de diagnostic comme dig et nslookup, puis en proposant une solution pour résoudre le problème de récursion mal configurée dans le fichier named.conf. Après validation de la solution, le problème a été corrigé avec succès.

markdown
Copier le code

### Points clés de la mise en forme :

1. **Titres principaux** : Utilisation de `#` pour les titres principaux, comme "Rapport de Troubleshooting DNS".
2. **Sous-titres** : Utilisation de `##` pour les sous-titres, comme "Identification du problème", "Collecte des symptômes", etc.
3. **Sous-sections spécifiques** : Utilisation de `###` pour les titres des sections détaillées, comme "Ping vers 8.8.8.8" ou "Outil 1 : dig -x".
4. **Balises de code pour les commandes et les résultats** : Utilisation de ```bash ... ``` pour encadrer les commandes et résultats dans un format lisible.
5. **Captures d'écran avec des liens d'image** : Utilisation de `![Texte alternatif](URL)` pour insérer les images depuis des liens directs.

Cette version est prête pour être utilisée sur une plateforme GitHub avec une présentation claire et hiérarchisée.





