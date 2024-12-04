# Rapport de Troubleshooting DNS

## Identification du problème & Ping vers www.woodytoys.lab (échec)

Lors de l'investigation, les commandes **ping** vers **`google.com`** fonctionnent correctement, confirmant que la connectivité réseau externe et la résolution DNS externe sont opérationnelles. Cependant, le **ping** vers **`www.woodytoys.lab`** échoue.

### Ping vers google.com (fonctionne)

![Ping google.com](https://github.com/user-attachments/assets/c911c499-070d-4029-bcd2-47727dd8cbf2)

### De plus, la commande **`dig -x 192.168.0.5`** pour effectuer une recherche inverse échoue également.

![Ping www.woodytoys.lab](https://github.com/user-attachments/assets/1465e47a-3b07-44bb-bade-04aa0ca6a443)



---

## Collecte des symptômes

### Outil 1 : `nslookup` pour www.woodytoys.lab

- **Machine :** Poste client
- **Commande utilisée :** `nslookup www.woodytoys.lab`
- **Paramètres :** Résolution du domaine local via le serveur de noms configuré.

**Résultat obtenu :**  
Le domaine **`www.woodytoys.lab`** n'est pas reconnu par le serveur de résolution DNS.

![Nslookup www.woodytoys.lab](https://github.com/user-attachments/assets/78717210-03e8-4669-81bd-1c453428fca6)

---

### Outil 2 : Trace Wireshark pendant un ping vers www.woodytoys.lab

- **Machine :** Client et réseau (analyse entre le client et le resolveur DNS)
- **Paramètres :** Capture des paquets DNS liés au domaine **`www.woodytoys.lab`**.

**Résultat obtenu :**  
Le resolveur ne connaît pas le domaine **`www.woodytoys.lab`**, comme l'indique la capture ci-dessous.

![Trace Wireshark](https://github.com/user-attachments/assets/00398da2-b726-4f54-9c40-a8c0614ec037)

---

## Détermination du problème

Les analyses précédentes montrent clairement que le resolveur DNS ne possède pas les informations nécessaires pour gérer les requêtes liées au domaine **`woodytoys.lab`**. Cela indique que :

- Le resolveur n’a pas connaissance des zones DNS correspondantes.
- Les zones DNS du domaine local (directe et inverse) ne sont pas configurées.

Pour confirmer cela, il est nécessaire de vérifier la configuration du fichier **`named.conf`**.

---

## Description du problème

Après avoir examiné le fichier **`named.conf`**, il apparaît que les zones DNS (directe et inverse) ne sont pas annoncées, ce qui empêche le resolveur de connaître les informations relatives au domaine local **`woodytoys.lab`**.

### Configuration actuelle de `named.conf`

- Aucune zone n'est configurée pour le domaine **`woodytoys.lab`**.

![Named.conf sans zones](https://github.com/user-attachments/assets/1ce3c777-4ca8-4a2a-b810-1d0324221c71)

---

## Proposition de solution

### Étapes pour résoudre le problème

1. **Modifier le fichier `named.conf` :**  
   Ajouter les zones DNS pour la résolution directe et inverse du domaine **`woodytoys.lab`**.

2. **Zones ajoutées :**
   - Zone directe : **`woodytoys.lab`**
   - Zone inverse : correspondance avec l'IP locale.

3. **Redémarrer le service DNS (`named`) :**  
   Appliquer les modifications pour que le serveur prenne en charge ces zones.

### Fichier `named.conf` après modification

- Ajout des zones :

![Named.conf avec zones ajoutées](https://github.com/user-attachments/assets/3cfb627f-bf88-4a85-a6d5-4eee4c984bb1)

---

## Validation de la solution

Après avoir ajouté les zones et redémarré le service DNS, les tests montrent que tout fonctionne correctement.

### Ping vers www.woodytoys.lab

![Ping www.woodytoys.lab](https://github.com/user-attachments/assets/adb6a1a9-ffda-4fcb-a3ed-59b3d51ba303)

### Dig -x 192.168.0.5

![Dig -x 192.168.0.5](https://github.com/user-attachments/assets/479b33cf-4804-4a9b-b525-7f14bcb2d910)

---

## Conclusion

Le problème était dû à l'absence de configuration des zones DNS dans le fichier **`named.conf`** du serveur de résolution DNS. Après avoir ajouté les zones correspondantes pour le domaine **`woodytoys.lab`**, la résolution des noms DNS locaux (directe et inverse) a été rétablie avec succès. Toutes les commandes fonctionnent désormais comme prévu.
