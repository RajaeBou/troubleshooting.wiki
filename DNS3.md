# Identification du problème
* Le message "Name or service not known" indique que le résolveur DNS n'arrive pas à traduire le domaine woodytoys.lab en adresse IP.

![ping-2](https://github.com/user-attachments/assets/81cc1c1d-0231-4de6-9fb6-4ec8e7c44184)

* Le test dig pour la zone inverse a échoué avec une erreur NXDOMAIN :

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/inverse.png)

# Collecte des symptômes 

* Une requête nslookup vers [www.woodytoys.lab](http://www.woodytoys.lab/) renvoie que l'adresse est introuvable.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/nslookup3.png)

* Une requête nslookup vers [www.woodytoys.lab](http://www.woodytoys.lab/) indique que l'adresse est introuvable.
Un dig depuis le serveur du résolveur vers [www.woodytoys.lab](http://www.woodytoys.lab/) retourne une erreur NXDOMAIN, indiquant que le domaine est inexistant.Cependant, une commande dig depuis le serveur SOA vers la même adresse aboutit avec succès.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/inverse.png)

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/389974964-764d1dcf-b140-4af4-90b1-16201557d869.png)


# Description du problème
* Le résolveur DNS ne redirige pas correctement les requêtes vers le serveur DNS approprié.

 - La commande named-checkconf ne détecte aucun problème.
 - Une capture Wireshark réalisée lors d'une requête dig montre que le résolveur renvoie un message "no such 
  name". Cette réponse provient des serveurs DNS racines (comme a.root-servers.net), ce qui correspond au 
  comportement par défaut d'un résolveur sans configuration spécifique.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/wireshark3.png)

* La configuration du résolveur ne prévoit ni zones autoritaires ni redirections vers le serveur SOA pour [www.woodytoys.lab](http://www.woodytoys.lab/), ni pour la zone inverse.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/zone3.png)


# Proposition de solution
* Ajoutez des zones de type forward dans la configuration du résolveur afin de rediriger les requêtes vers le serveur SOA approprié.


![](https://github.com/RajaeBou/troubleshooting/blob/main/image/forward3.png)

# Résultats 

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/inverse.png)

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/389974964-764d1dcf-b140-4af4-90b1-16201557d869.png)







