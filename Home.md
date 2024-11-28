Nathan Brico 2TM1

1. Problème de résolution DNS externe (8.8.8.8 et google.com)
Lors de mes tests de connectivité réseau, j'ai rencontré des problèmes pour pinger les adresses 8.8.8.8 et google.com depuis le client. Après analyse, j'ai constaté qu'une directive dans le fichier de configuration du serveur DNS, nommée allow-recursion, était configurée de manière restrictive. Cette règle limitait les réponses aux requêtes DNS aux seules adresses du réseau local 192.168.1.0/24 et à l'adresse 127.0.0.1 (localhost), ce qui empêchait le serveur DNS de résoudre les adresses externes telles que google.com.

Pour résoudre ce problème, j'ai modifié cette directive pour permettre les requêtes provenant du réseau 192.168.0.0/24. Après avoir effectué cette modification, la résolution DNS pour 8.8.8.8 et google.com a fonctionné correctement, ce qui a permis de rétablir la connectivité.
![Screenshot 2024-11-28 125704](https://github.com/user-attachments/assets/3378dad0-7742-412c-83cc-547ac6a71081)
![Screenshot 2024-11-28 131433](https://github.com/user-attachments/assets/188905b0-3826-4dca-84ad-2d294886088f)


2. Problème de résolution DNS pour le domaine interne www.woodytoys.lab et de la zone inverse
Après avoir résolu le problème de connectivité avec les serveurs externes, j'ai testé la résolution du domaine interne www.woodytoys.lab. Cependant, le ping vers ce domaine échouait, et la commande dig -x pour tester la résolution inverse (par exemple, pour l'adresse 192.168.0.1) ne fonctionnait pas non plus.

L'analyse à l'aide de Wireshark a révélé qu'aucune requête n'atteignait le serveur SOA. En vérifiant la configuration du serveur DNS, j'ai découvert que celui-ci était configuré pour accepter uniquement les requêtes venant de l'adresse 127.0.0.1 (localhost), ce qui bloquait les requêtes provenant des autres machines du réseau.

J'ai modifié la configuration du serveur DNS pour autoriser les requêtes en provenance d'adresses autres que 127.0.0.1. Une fois cette modification effectuée, la zone directe (www.woodytoys.lab) a commencé à répondre correctement. Cependant, la zone inverse, responsable de la résolution des adresses IP en noms de domaine (comme 192.168.0.1 en host1.woodytoys.lab), ne répondait toujours pas.

Le problème a été résolu après l'ajout de la directive forward only; dans la configuration de la zone inverse, permettant ainsi de rediriger correctement les requêtes de résolution inverse.
![Screenshot 2024-11-28 133159](https://github.com/user-attachments/assets/352fc038-678d-4503-81e0-2771c7ace293)
![Screenshot 2024-11-28 141549](https://github.com/user-attachments/assets/01d6584e-96cb-4e13-8733-91397407483e)
![Screenshot 2024-11-28 152153](https://github.com/user-attachments/assets/2c62b112-cc5f-45f2-8982-10c877d1e9bd)




3. Problème d'absence des enregistrements SOA dans les fichiers de zone
Lors de l'investigation sur le problème de la zone inverse, j'ai remarqué que les fichiers de zone, tant pour la zone directe que pour la zone inverse, ne contenaient pas d'enregistrements SOA (Start of Authority). Ces enregistrements sont essentiels pour qu'un serveur DNS puisse gérer correctement les zones, en spécifiant des informations importantes telles que le serveur principal et les paramètres de mise à jour.

J'ai utilisé la commande named-checkzone pour vérifier la configuration des fichiers de zones et ai confirmé que les enregistrements SOA étaient manquants. Après avoir ajouté les enregistrements SOA dans les fichiers de zone directe et inverse, le serveur DNS a commencé à répondre correctement aux requêtes.

Les configurations ont été mises à jour et vérifiées avec succès, assurant ainsi la fonctionnalité complète du serveur DNS.



En résumé, les problèmes rencontrés concernaient des restrictions de récursion sur le serveur DNS, des configurations erronées pour le serveur SOA, et l'absence d'enregistrements SOA dans les fichiers de zone. Après avoir apporté les modifications nécessaires, toutes les fonctionnalités ont été rétablies, assurant ainsi une résolution DNS correcte tant pour les domaines internes que pour les requêtes externes.

![Screenshot 2024-11-28 141736](https://github.com/user-attachments/assets/f4dd769d-ab81-4aba-b684-94da985b98ce)
![Screenshot 2024-11-28 155339](https://github.com/user-attachments/assets/f0dfdf36-0113-45c0-9954-dbc9256e6703)
![Screenshot 2024-11-28 162705](https://github.com/user-attachments/assets/d5805a43-b1c2-4b24-b321-774f008dea7b)

