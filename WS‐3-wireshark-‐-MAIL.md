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

# Échange de mail via le protocole POP3
![image](https://github.com/user-attachments/assets/6ca25cda-bd39-4a5e-a503-50871e3cba61)
## 1. Initialisation de la session POP3
Le client (128.241.194.229) envoie une requête pour se connecter au serveur POP3 (67.161.34.229) sur le port 110.

**Réponse** : Le serveur répond avec un message de bienvenue :

+OK POP3 [128.241.194.229] v2000.7b server ready<cr><lf>


## 2. Authentification

### 2.1 USER (Nom d'utilisateur)
Le client envoie la commande `USER` avec le nom d'utilisateur `frantrcyl`.

**Réponse** : Le serveur accepte le nom d'utilisateur.

### 2.2 PASS (Mot de passe)
Le client envoie la commande `PASS` avec le mot de passe encodé `abcdefgh`.

**Réponse** : Le serveur accepte le mot de passe et répond avec un message de succès.

## 3. Vérification de l'état du serveur

### 3.1 STAT
Le client envoie la commande `STAT` pour vérifier le statut de la boîte aux lettres.

**Réponse** : Le serveur répond avec le nombre de messages et la taille totale en octets :
+OK 1 11110

## 4. Lister les messages

### 4.1 LIST
Le client envoie la commande `LIST` pour obtenir la liste des messages dans la boîte aux lettres.

**Réponse** : Le serveur répond avec les identifiants uniques et les tailles des messages :


+OK Unique-ID listing follows 1 11110 .

## 5. Récupération des messages

### 5.1 RETR (Récupérer un message)
Le client envoie la commande `RETR` pour récupérer le contenu d'un message spécifique (par exemple, le message avec l'ID 1).

**Réponse** : Le serveur répond avec le contenu du message, y compris les en-têtes et le corps du message.

## 6. Suppression des messages (optionnel)

### 6.1 DELE (Supprimer un message)
Le client envoie la commande `DELE` pour supprimer un message spécifique (par exemple, le message avec l'ID 1).

**Réponse** : Le serveur confirme la suppression du message.

## 7. Mise à jour du statut du serveur

### 7.1 STAT
Le client peut envoyer à nouveau la commande `STAT` pour vérifier le statut mis à jour de la boîte aux lettres.

**Réponse** : Le serveur répond avec le nombre de messages restants et la taille totale en octets.

## 8. Fermeture de la session

### 8.1 QUIT
Le client envoie la commande `QUIT` pour fermer la session POP3.

**Réponse** : Le serveur répond avec un message de fermeture :
+OK Mailbox scan listing follows

rust
Copier le code

## Conclusion
Cet échange montre le processus complet de récupération d'un e-mail via le protocole POP3. Toutes les étapes POP3 (USER, PASS, STAT, LIST, RETR, DELE, QUIT) sont respectées, et les messages ont été récupérés avec succès.

