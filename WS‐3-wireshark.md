# Échange HTTP 1.1

L'image 2 montre une capture réseau avec plusieurs requêtes et réponses HTTP. Examinons les éléments clés d'un échange HTTP 1.1 :

## Requête

Le client (source) envoie une requête au serveur (destination).  
Par exemple, on peut voir une requête :  
GET /rfc-vf/rfc2616.html HTTP/1.1

(Ligne 43). Cette requête demande au serveur de renvoyer le fichier `rfc2616.html`.

## Réponse

Le serveur répond à la requête du client.  
Par exemple, on peut voir la réponse :  
HTTP/1.1 200 OK (text/html)

(Ligne 46). Cette réponse indique que la requête a été traitée avec succès et que le serveur renvoie un contenu de type `text/html`.

## En-têtes

Des en-têtes HTTP sont transmis dans la requête et la réponse pour fournir des informations supplémentaires.  
- Dans la requête, l'en-tête `Host: rfc-vf/rfc2616.html` indique l'hôte cible.  
- Dans la réponse, l'en-tête `Content-Type: text/html` spécifie le type de contenu renvoyé.

## Corps

Le corps de la requête ou de la réponse contient les données réelles transmises.  
Par exemple, dans la réponse, le corps contient du texte HTML.


