# Rapport de Troubleshooting - Service Web

## Identification du problème

Je lance d'abord le service web et je vais analyser ce qui ne fonctionne pas. En utilisant la commande **`links http://www.woodytoys.lab`**, je constate qu'une erreur **404 Not Found** apparaît, aussi bien sur le PC directeur que sur le PC client.

![Erreur 404 pour www.woodytoys.lab](https://github.com/user-attachments/assets/5680746c-a0c7-4f29-8146-3d7d55baad07)

Ensuite, je fais de même pour **`blog.woodytoys.lab`**, et je constate que cette page fonctionne correctement.

![Accès réussi à blog.woodytoys.lab](https://github.com/user-attachments/assets/d860a8e0-8b76-4ae8-a27b-c5152c549efd)

---

### Hypothèse initiale

Ma première hypothèse est que le chemin du fichier **HTML** est mal configuré ou que le fichier **HTML** n'est pas à la bonne place. Pour confirmer cela, je vais examiner le chemin dans le fichier de configuration du virtual host **`www-woodytoys-lab.conf`**.

---

### Vérification du Virtual Host avec **`apache2ctl -S` et wireshark**

Je constate sur la trace wireshark que la page 404 est trouvée quand même ce qui signifie que c'est juste le mauvais fichier qui est utilisé pour index 
![image](https://github.com/user-attachments/assets/d7e072a4-13b7-4be4-8a74-b6ba79f207cf)

Je lance la commande **`apache2ctl -S`** pour obtenir des informations sur les virtual hosts configurés et déterminer comment accéder au fichier de configuration.

![Commande apache2ctl -S](https://github.com/user-attachments/assets/fad95390-e23a-4176-91e2-1c28a9ba74b3)

---

### Accès au fichier de configuration **`www-woodytoys-lab.conf`**

Je localise et accède au fichier **`www-woodytoys-lab.conf`** pour vérifier sa configuration.

![Accès au fichier www-woodytoys-lab.conf](https://github.com/user-attachments/assets/48441512-e07e-41a4-98b2-e102ef7cc86c)

---

### Correction de l'erreur

Je remarque que dans le fichier **`www-woodytoys-lab.conf`**, le **`DirectoryIndex`** pointe vers **`home.html`**, alors que le fichier existe sous le nom **`index.html`**. Je corrige cette erreur.

![Correction du DirectoryIndex](https://github.com/user-attachments/assets/83a9acb0-4750-4261-b6cc-f2b103ed9c02)

---

### Redémarrage du Service Web

Après avoir corrigé l'erreur, je recharge le service web puis je le redémarre pour appliquer les modifications.

![Reload et restart du service web](https://github.com/user-attachments/assets/eb68a45b-5448-49d2-aeac-36bf9a4fca18)

---

### Vérification de la solution

Après le redémarrage, le problème est résolu et l'accès à **`www.woodytoys.lab`** fonctionne maintenant correctement.

![Page www.woodytoys.lab fonctionnelle](https://github.com/user-attachments/assets/9afa1722-2c6d-4c9b-9841-45e3c8023129)

---

## Conclusion

Le problème était dû à une mauvaise configuration du **`DirectoryIndex`** dans le fichier de configuration du virtual host. Après avoir corrigé le chemin vers **`index.html`** et redémarré le service web, le problème a été résolu.
