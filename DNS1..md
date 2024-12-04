Premierement je fais un ifconfig pour voir si j'ai bien une ip 
![image](https://github.com/user-attachments/assets/35dd7882-3a94-43f4-9004-0245b4a8a24f)
Je peux donc voir si j'ai une ip 
ce qui est le cas je fais donc un ping de 8.8.8.8 et un ping de google.com
![image](https://github.com/user-attachments/assets/27b650da-2533-4a61-8fa8-90e34ae0dc9d)
je peux donc constater qu'il y a un probleme avec la resolution du nom de domaine
Apres cela j'utilise la commande dig -x
![image](https://github.com/user-attachments/assets/56bbbb59-8369-46a8-b5bf-35c15a214e13)
j'y vois que le status est refusé doncil reçoit bien la demande de traitement 
comme je sais cela je n'ai pas besoin d'utliser wireshark.
il me mets un warning recursion requested but not available
j'utilise donc la commande nslookup pour avoir plus d'information
![image](https://github.com/user-attachments/assets/6671a122-3ae3-4864-9a6a-0d03ae813db2)
sur cette image nous pouvont voir que il y a aussi un problème de recursion de la part de 192.168.0.2 qui est le resolveur et quil ecoute sur le port 53 ce qui normal car c'est le port attribuer pour les communications dns.
sur base des informations que j'ai eu je me rends sur le resolveur dans le named.conf pour voir dans la partie recursion ou est le problème
![image](https://github.com/user-attachments/assets/647b609b-ca02-4978-beb8-78670f917499)
on peut y voir que la reucursion est autorisé pour une range d'ip autre que celle attribué par le dhcp donc je vais devoir corriger ce problème
![image](https://github.com/user-attachments/assets/2914c042-c321-49e4-9315-5343d39fdada)
j'ai utilisé la commande nano pour voir le contenu du fichier et le corriger 
aprèes cela je relance named sur le resolveur en l'ayant kill auparavant puis je verifie si tte les commandes fonctions
aprèes cette modification je regarde si le ping de google.com et woodytoys.lab fonctionnent correctement 
![image](https://github.com/user-attachments/assets/feb90ed4-e10f-4c82-8a99-9e6e0a195eb0)


 
