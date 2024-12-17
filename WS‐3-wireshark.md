# Échange HTTP 1.1
![image](https://github.com/user-attachments/assets/ce041d57-b63f-41d3-a46a-6c7795a0f933)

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



# Analyse de la trace réseau HTTP2
![image](https://github.com/user-attachments/assets/172d0d56-86c5-463c-86fe-907621ef32c7)

## Comparaison avec le protocole HTTP classique

L'image montre une capture de trafic réseau utilisant le protocole HTTP2, qui est la version améliorée et plus performante du protocole HTTP traditionnel. Pour comparer les deux, il faut noter les principales différences observées :

### Éléments de l'échange HTTP2

- **Utilisation du protocole HTTP2 au lieu d'HTTP 1.1 classique**  
- **Présence de trames HTTP2** avec des en-têtes spécifiques au protocole (HEADERS, DATA, etc.)  
- **Transmission de données binaires** comme une image PNG décodée dans la trace  

### Différences par rapport à HTTP 1.1

- **HTTP2 est une refonte complète du protocole HTTP**, visant à réduire la latence et à améliorer les performances.  
- Introduction de nouvelles fonctionnalités, comme :  
  - Le multiplexage des requêtes  
  - La compression des en-têtes  
  - La priorisation du trafic  
- **Structure des paquets et mécanismes de communication** significativement différents d'HTTP 1.1.  

## Point de vue théorique vs pratique

- **D'un point de vue théorique**, HTTP2 apporte de nombreuses améliorations architecturales par rapport à la version précédente.  
- **En pratique**, cette trace montre les détails concrets de la façon dont ces améliorations se traduisent dans les échanges réseau :  
  - Trames HTTP2  
  - Transfert de données binaires  

## Conclusion

En résumé, cette trace illustre clairement les différences clés entre HTTP 1.1 et HTTP2, tant sur le plan conceptuel que dans l'observation des communications réseau. L'analyse de ce type de capture est très instructive pour comprendre l'évolution du protocole HTTP.


