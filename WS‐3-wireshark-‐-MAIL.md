L'image montre les différentes étapes d’un échange de mail via le protocole SMTP (Simple Mail Transfer Protocol). Voici un détail étape par étape des interactions entre l’expéditeur et le serveur de messagerie :

![image](https://github.com/user-attachments/assets/33186080-eebc-458b-b649-04f64bb212a4)

---

1. Initialisation de la session SMTP

EHLO (Extended Hello) :
La source 192.168.0.6 envoie une commande EHLO pour se présenter au serveur mail.example.com.

Réponse : Le serveur répond avec un code 250, indiquant que la connexion est acceptée et qu'il est prêt pour la communication.




---

2. Authentification

AUTH PLAIN :
L'expéditeur s’authentifie avec une commande AUTH PLAIN. Les informations d’identification (nom d’utilisateur et mot de passe encodés) sont envoyées.

Réponse : Le serveur répond avec un code 235, indiquant que l’authentification a réussi.




---

3. Envoi des informations de l’expéditeur

MAIL FROM :
La commande MAIL FROM informe le serveur de l’adresse e-mail de l’expéditeur :

MAIL FROM: user1@example.com

Réponse : Le serveur renvoie le code 250 2.1.0 Ok, signifiant que l’adresse est acceptée.




---

4. Envoi des informations du destinataire

RCPT TO :
La commande RCPT TO spécifie l’adresse e-mail du destinataire :

RCPT TO: user2@example.com

Réponse : Le serveur répond avec le code 250 2.1.5 Ok, indiquant que le destinataire est accepté.




---

5. Transmission du contenu de l'e-mail

DATA :
La commande DATA indique que l’expéditeur va transmettre le contenu de l’e-mail. Le serveur répond avec un 354, signalant qu’il attend les données.


Contenu transmis :

En-têtes du message :

To : user2@example.com

From : user1@example.com

Subject : This is the subject line

Date : La date d’envoi est incluse.

User-Agent : Thunderbird 45.2.0


Corps du message :
Le contenu est composé de texte brut :

This is the body

Thanks,

Fin des données : L’expéditeur termine la transmission avec <CR><LF>.<CR><LF> (séquence pour indiquer la fin des données).

Réponse : Le serveur répond avec 250 2.0.0 Ok, signifiant que le message a été accepté et placé dans la file d'attente.



---

6. Fermeture de la session

QUIT :
L’expéditeur envoie la commande QUIT pour fermer la session SMTP.

Réponse : Le serveur renvoie 221 2.0.0 Bye, indiquant que la connexion est fermée proprement.




---

Conclusion

Cet échange montre le processus complet d'envoi d'un e-mail depuis une adresse user1@example.com vers user2@example.com. Toutes les étapes SMTP (EHLO, AUTH, MAIL FROM, RCPT TO, DATA, QUIT) sont respectées, et le message a été accepté avec succès.

