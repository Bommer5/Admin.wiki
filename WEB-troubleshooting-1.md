# Rapport de Troubleshooting - Service Web

## Identification du problème

Le service web est censé servir à la fois **`www.woodytoys.lab`** et **`blog.woodytoys.lab`**, mais un problème empêche **`blog.woodytoys.lab`** de s'afficher correctement. La page affiche celle de **`www.woodytoys.lab`** à la place.

### Lancement du Service Web

J'ai d'abord rechargé la configuration avec les bons fichiers en utilisant des commandes shell.

![Rechargement du service web](https://github.com/user-attachments/assets/f792b98b-966a-4f51-aaa3-00cf22e54928)

En utilisant **`netstat`**, on peut voir que deux services **apache2** sont en cours d'exécution.

---

### Test avec **`links`**

Je tente ensuite d’accéder à la page **`www.woodytoys.lab`** en utilisant la commande **`links`**.

![Accès via links à www.woodytoys.lab](https://github.com/user-attachments/assets/7f7ef111-ee0d-42b8-8b20-1eb85a0bb318)

![Affichage de la page www.woodytoys.lab](https://github.com/user-attachments/assets/0e2da863-491d-4387-a8ab-12cffbf900bb)

Cela fonctionne comme prévu pour **`www.woodytoys.lab`**.

---

### Test avec **`blog.woodytoys.lab`**

Je fais le même test avec **`blog.woodytoys.lab`**, mais je remarque que cela me redirige toujours vers la page de **`www.woodytoys.lab`**.

![Accès via links à blog.woodytoys.lab](https://github.com/user-attachments/assets/25be888b-71a4-47f4-b99e-7ce9a7af0c15)

![Redirection vers www.woodytoys.lab](https://github.com/user-attachments/assets/87f6bc1a-d639-4107-9d21-c2e71e211c49)

---

### Vérification de la configuration dans **`blog-woodytoys-lab.conf`**

Je soupçonne un problème dans la configuration de **`blog-woodytoys-lab.conf`**, où le chemin vers le **`DocumentRoot`** pourrait être mal configuré.

![Vérification du DocumentRoot](https://github.com/user-attachments/assets/4ac0e6a5-769e-46c9-ba32-89e4225c3212)

En vérifiant cette configuration, le **`DocumentRoot`** semble correct. Je suspecte donc un problème avec le dossier du blog.

---

### Résolution du problème avec **`netstat`**

Je me rends compte que j'avais identifié une possible solution dès le début grâce à la commande **`netstat`**. Tout semble correctement configuré, mais je pense que le site fonctionne sur le port **8000** au lieu du port **80** par défaut.

---

### Vérification avec **`apache2ctl -S`**

Je lance la commande **`apache2ctl -S`** pour vérifier les ports sur lesquels Apache écoute.

![Vérification des ports avec apache2ctl -S](https://github.com/user-attachments/assets/2ae8b080-65bf-4d88-9d03-5945d5ce4e5f)

Il apparaît qu'Apache écoute bien sur le port **8000** pour le site **`blog.woodytoys.lab`**.

---

### Correction dans **`blog-woodytoys-lab.conf`**

Je corrige cela en modifiant le fichier **`blog-woodytoys-lab.conf`**, dans lequel je remplace le port **8000** par le port **80**.

![Modification du fichier blog-woodytoys-lab.conf](https://github.com/user-attachments/assets/cedda54b-43a6-45f6-a18c-f0858465db81)

---

### Redémarrage et Vérification

Après avoir effectué cette modification, je redémarre et recharge Apache pour appliquer les changements.

![Redémarrage de Apache](https://github.com/user-attachments/assets/19e7b001-165f-4540-ae6e-1fce9ffbc820)

---

### Vérification du fonctionnement

Je teste maintenant en accédant à **`http://blog.woodytoys.lab`**. La page s'affiche correctement cette fois.

![Accès à blog.woodytoys.lab](https://github.com/user-attachments/assets/1fdd3c8c-970c-4701-9fe5-5abfc871b22c)

---

## Conclusion

Le problème était que le site **`blog.woodytoys.lab`** était configuré pour écouter sur le port **8000** au lieu de **80**, ce qui causait la redirection vers la page de **`www.woodytoys.lab`**. Après avoir modifié la configuration et relancé Apache, le problème a été résolu et le site fonctionne correctement sur le port 80.

