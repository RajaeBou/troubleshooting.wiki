### Identification du problème
*Le message "Name or service not known" indique que le résolveur DNS n'arrive pas à traduire le domaine woodytoys.lab en adresse IP.

![ping-2](https://github.com/user-attachments/assets/81cc1c1d-0231-4de6-9fb6-4ec8e7c44184)

*La commande dig indique que le serveur DNS interrogé (192.168.0.2) ne trouve pas de réponse pour woodytoys.lab et retourne un statut NXDOMAIN, ce qui signifie que le domaine n'existe pas dans la zone DNS.

![dig-2](https://github.com/user-attachments/assets/612e2656-e6c0-47b8-9509-5083da31df54)

### Collecte des symptômes
 
>**Symptôme 1 : Échec des requêtes dig

![dig-2](https://github.com/user-attachments/assets/612e2656-e6c0-47b8-9509-5083da31df54)

>**Symptôme 2 : Erreur détectée avec named-checkconf

![checkconf-2](https://github.com/user-attachments/assets/184dff0e-fa69-4ff3-bb91-a1cdff5ed75c)

>**Symptôme 3: Résolution DNS échouée avec nslookup

![nslookup](https://github.com/user-attachments/assets/c1915b25-233a-4382-86cd-2cb72fb14dac)
 
### Description du problème
1.  Problème lié à forward only:
L'absence de la directive forward only dans la configuration du résolveur le fait fonctionner en mode forward first par défaut, ce qui l'amène à interroger les serveurs racine DNS si aucune réponse n'est obtenue. Si cela échoue, une erreur NXDOMAIN est retournée.

2.  Mauvaise configuration du SOA (Start of Authority):
* Les requêtes DNS envoyées par le client vers [www.woodytoys.lab](http://www.woodytoys.lab/) échouent avec une erreur connection refused, indiquant qu'aucun serveur DNS n'a pu être contacté.

*L'erreur Port unreachable indique qu'aucun service DNS n'écoute sur le port 53 du serveur 192.168.0.2, provoquant l'échec de la requête.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/port_unrea.png)

*La commande netstat -nltpu montre que le serveur DNS est uniquement à l'écoute sur l'interface 127.0.0.1 (loopback), empêchant ainsi le traitement des requêtes provenant des autres adresses du sous-réseau.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/netstat2.png)

*Configuration fautive :

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/soa2.png)


### Proposition de solution:

1. Ajoutez la directive forward only pour que le résolveur redirige correctement les requêtes vers les serveurs DNS autoritaires configurés.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/only2.png)


2. Configurez le résolveur pour écouter sur toutes les interfaces réseau en remplaçant 127.0.0.1 par any dans la directive listen-on.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/query2.png)


### Résultat :


![](https://github.com/RajaeBou/troubleshooting/blob/main/image/r%C3%A9sultat.png)


![](https://github.com/RajaeBou/troubleshooting/blob/main/image/resultats2.png)


![](https://github.com/RajaeBou/troubleshooting/blob/main/image/resultat2.3.png)










