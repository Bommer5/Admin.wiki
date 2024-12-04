# Rapport de Troubleshooting DNS

## Identification du problème

Lors de l'investigation, les commandes **ping** vers **`8.8.8.8`** et **`google.com`** fonctionnent correctement, confirmant que la connectivité réseau et la résolution DNS externe sont opérationnelles.

### Ping vers 8.8.8.8 et google.com (fonctionne)

![Ping vers 8.8.8.8 et google.com](https://github.com/user-attachments/assets/a31e696b-5661-4587-944a-396d90adf8f9)

Cependant, les commandes **`dig -x woodytoys.lab`** et **`ping woodytoys.lab`** échouent, ce qui indique un problème avec la résolution DNS locale.

### Dig -x woodytoys.lab et ping woodytoys.lab (échec)

![Dig -x woodytoys.lab et ping woodytoys.lab](https://github.com/user-attachments/assets/af02a514-eca6-46c6-8291-4c0c78463636)

---

## Collecte des symptômes

### Outil 1 : `netstat` sur le resolveur

- **Machine :** Serveur de résolution DNS
- **Commande utilisée :** `netstat -tuln`
- **Paramètres :** Vérifier les services DNS actifs et les ports à l'écoute.

**Résultat obtenu :**  
Le service DNS est actif, et tous les ports nécessaires semblent correctement configurés.

![Netstat sur le resolveur](https://github.com/user-attachments/assets/036a24ba-5f83-414c-b0aa-035f666422ef)

---

### Analyse des paquets entre le switch et le SOA

- **Outil utilisé :** Analyseur de paquets (ex. Wireshark)
- **Paramètres :** Capture des paquets entre le switch et le serveur SOA.

**Résultat obtenu :**  
Aucun paquet n'est transmis entre le switch et le SOA, ce qui indique que le resolveur n'envoie pas de requêtes au SOA.

![Analyse entre le switch et le SOA](https://github.com/user-attachments/assets/91dd1a8e-9ec4-4a27-908a-78936383245d)

### Analyse des paquets entre le switch et le resolveur

- **Outil utilisé :** Analyseur de paquets
- **Paramètres :** Capture des paquets entre le switch et le serveur de résolution DNS.

**Résultat obtenu :**  
Le resolveur indique qu'il n'existe aucun nom de zone correspondant. Cela signifie que le resolveur n'est pas configuré pour savoir que **`www.woodytoys.lab`** est local au réseau.

![Analyse entre le switch et le resolveur](https://github.com/user-attachments/assets/a50c0979-1323-4eea-9a67-86446a803c7f)

---

## Description du problème

Après analyse, il a été constaté que le serveur SOA n'écoute que sur le localhost et ne prend pas en charge les requêtes provenant du réseau. Cela explique pourquoi les résolutions de noms locales échouent.

### Netstat sur le SOA

- **Commande utilisée :** `netstat -ptuln`
- **Résultat obtenu :** Le serveur SOA écoute uniquement sur **`127.0.0.1`**.

![Netstat sur le SOA](https://github.com/user-attachments/assets/639e3c08-2a7b-4a2a-bd83-6f73c75ed668)

---

## Proposition de solution

### Étapes pour résoudre le problème

1. **Modifier le fichier `named.conf` :**  
   Ajouter la plage d'adresses IP du réseau local (**`192.168.0.0`**) dans la configuration pour permettre au SOA de répondre aux requêtes provenant du réseau.

2. **Appliquer les modifications :**  
   Enregistrer les changements dans **`named.conf`**.

3. **Redémarrer le service DNS (`named`) :**  
   Relancer le service pour que les nouvelles configurations soient prises en compte.

### Fichier `named.conf` avant et après modification

- Avant modification :

![Named.conf avant modification](https://github.com/user-attachments/assets/7e836656-eb0f-4eff-8a48-40dcd03d4a69)

- Après modification :

![Named.conf après modification](https://github.com/user-attachments/assets/1d32ea8c-fee9-4d19-8f8e-c598aa7e5d58)

---

## Validation de la solution

Après avoir modifié la configuration et redémarré le service DNS, les tests montrent que tout fonctionne correctement.

### Ping vers google.com

![Ping google.com](https://github.com/user-attachments/assets/4941e397-3dac-44f3-bcbf-b1fc5b8575c7)

### Dig -x 192.168.0.4

![Dig -x 192.168.0.4](https://github.com/user-attachments/assets/5fec304f-e748-4b41-a697-75434c533ec6)

---

## Conclusion

Le problème était causé par le serveur SOA qui n'écoutait que sur **`127.0.0.1`**, ce qui empêchait les requêtes DNS locales d'être traitées. Après avoir ajouté la plage d'adresses IP locales dans le fichier **`named.conf`**, la résolution des noms DNS locaux a été rétablie avec succès. Toutes les commandes fonctionnent désormais comme attendu.
