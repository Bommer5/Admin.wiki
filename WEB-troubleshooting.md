je lance le service web apres avoir reload la config avec les bon fichiers grace aux commandes shell
![image](https://github.com/user-attachments/assets/f792b98b-966a-4f51-aaa3-00cf22e54928)
on peut déjà voir qu'il y a deux services apache2 qui tournent grâce à la commande netstat
je vais sur le directeur et je fais un links pour avoir accès à la page correspondant à la requete links www.woodytoys.lab
![image](https://github.com/user-attachments/assets/7f7ef111-ee0d-42b8-8b20-1eb85a0bb318)
![image](https://github.com/user-attachments/assets/0e2da863-491d-4387-a8ab-12cffbf900bb)
je fais de même avec blog mais je vois que ça me ramène sur la page de www
![image](https://github.com/user-attachments/assets/25be888b-71a4-47f4-b99e-7ce9a7af0c15)
![image](https://github.com/user-attachments/assets/87f6bc1a-d639-4107-9d21-c2e71e211c49)
le problème est surement due au fait que dans la config du blog-woodytoys-lab.conf ou on a configuré un mauvais chemin pour aller le html
![image](https://github.com/user-attachments/assets/4ac0e6a5-769e-46c9-ba32-89e4225c3212)
dans celui ci je vois que le documentRoot à l'air bien configuré je me dis donc que le problème viens peut être du dossier blog
Je viens de me rendre compte que j'avais trouvé la solution dès le début avec mon netstat !! 
car tout est bien configuré mais je pense que le site est sur le port 8000
pour voir si c'est bien le cas je vais utilisé la commande apache2ctl -S
![image](https://github.com/user-attachments/assets/2ae8b080-65bf-4d88-9d03-5945d5ce4e5f)
on peut donc y voir que il est bien en écoute sur le port 8000
je vais donc corrigé ça dans le fichier blog-woodytoys-lab.conf dans lequel j'ai déjà été
![image](https://github.com/user-attachments/assets/cedda54b-43a6-45f6-a18c-f0858465db81)
je remplace 8000 par 80
![image](https://github.com/user-attachments/assets/1cbd46a9-a4dc-4253-909b-b1c1fceef641)
je relance apache et je le reload 
![image](https://github.com/user-attachments/assets/19e7b001-165f-4540-ae6e-1fce9ffbc820)
ça marche avec cette commande links http://blog.woodytoys.lab:80 parce que sinon ça va chercher linfo dans le cash

![image](https://github.com/user-attachments/assets/1fdd3c8c-970c-4701-9fe5-5abfc871b22c)



