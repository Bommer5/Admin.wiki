1
 
J'ai essayé de pinger 8.8.8.8 et google.com depuis mon client, mais ça ne fonctionnait pas. Je me suis rendu compte que dans le fichier de configuration du serveur DNS, il y avait une règle appelée allow-recursion. Cette règle disait que le serveur DNS devait uniquement répondre aux demandes venant de certaines adresses, comme celles du réseau 192.168.1.0/24 ou de l'adresse 127.0.0.1 (qui est l'ordinateur local). C'est ce qui bloquait la résolution des adresses comme google.com, car elles viennent de l'extérieur.

Pour régler ça, j'ai modifié cette règle pour que le serveur accepte aussi les demandes venant du réseau 192.168.0.0/24. Après avoir fait ça, tout a fonctionné et j'ai pu pinger 8.8.8.8 et résoudre google.com. 
![Screenshot 2024-11-28 125704](https://github.com/user-attachments/assets/3378dad0-7742-412c-83cc-547ac6a71081)
![Screenshot 2024-11-28 131433](https://github.com/user-attachments/assets/188905b0-3826-4dca-84ad-2d294886088f)

2
 
Après avoir réglé le problème avec Google, j'ai voulu tester si la résolution pour mon propre domaine www.woodytoys.lab fonctionnait. Le ping ne marchait pas, et quand j'ai fait un dig -x pour tester la résolution inverse (par exemple, pour 192.168.0.1), ça ne fonctionnait pas non plus.

J'ai utilisé Wireshark pour voir s'il y avait des demandes qui arrivaient au serveur SOA, mais il n'y en avait pas. En vérifiant la configuration du serveur, j'ai découvert que le serveur SOA n'accepte que les requêtes venant de l'adresse 127.0.0.1, c'est-à-dire de l'ordinateur local. Ça empêchait donc le serveur DNS de répondre correctement aux demandes provenant des autres machines du réseau.

J'ai corrigé ça en modifiant le fichier de configuration du serveur DNS pour permettre les requêtes venant de l'extérieur (pas seulement de 127.0.0.1). Après ça, la zone directe (par exemple www.woodytoys.lab) a commencé à répondre. Mais la zone inverse (qui permet de résoudre les adresses IP en noms de domaine, comme 192.168.0.1 en host1.woodytoys.lab) ne répondait toujours pas.

J'ai finalement ajouté une directive forward only; dans la zone inverse, et cela a réglé le problème. Maintenant, tout fonctionne.
![Screenshot 2024-11-28 133159](https://github.com/user-attachments/assets/352fc038-678d-4503-81e0-2771c7ace293)
![Screenshot 2024-11-28 141549](https://github.com/user-attachments/assets/01d6584e-96cb-4e13-8733-91397407483e)
![Screenshot 2024-11-28 152153](https://github.com/user-attachments/assets/2c62b112-cc5f-45f2-8982-10c877d1e9bd)


3.Ping www.woodytoys.lab et le dig -x marchent pas mais ping google.com marche=> problème au niveau du SOA qui n'est pas definit
 
En testant un peu plus, j'ai remarqué qu'il manquait des enregistrements SOA dans mes fichiers de zones. Le SOA est un enregistrement qui est nécessaire pour que le serveur DNS sache comment gérer la zone. Il contient des informations sur la zone, comme l'adresse du serveur principal (SOA) et les délais pour la mise à jour de la zone.

J'ai utilisé la commande named-checkzone pour vérifier si mes fichiers de zones étaient corrects, et effectivement, il manquait ces enregistrements SOA. Après avoir ajouté ces informations dans les fichiers de zone directe et inverse, tout a commencé à fonctionner correctement.
 
je les ai donc écrit rt ça marche!!!
![Screenshot 2024-11-28 141736](https://github.com/user-attachments/assets/f4dd769d-ab81-4aba-b684-94da985b98ce)
![Screenshot 2024-11-28 155339](https://github.com/user-attachments/assets/f0dfdf36-0113-45c0-9954-dbc9256e6703)
![Screenshot 2024-11-28 162705](https://github.com/user-attachments/assets/d5805a43-b1c2-4b24-b321-774f008dea7b)



