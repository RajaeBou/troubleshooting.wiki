### Identification du problème

Le domaine woodytoys.lab ne peut pas être résolu en adresse IP par le résolveur DNS configuré, empêchant toute communication réseau.
* Ping Error :

    **ping: woodytoys.lab: Temporary failure in name resolution**


Ce message indique que le résolveur DNS (192.168.0.2) refuse de traiter la requête pour le domaine woodytoys.lab.
* Dig Error :

    status: REFUSED


### Collecte des symptômes

>**Symptôme 1 :** Refus des requêtes inverses (dig)

>Outil utilisé : dig

>Machine utilisée : direction

>Commande :
dig -x 192.168.0.1


![dig Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/test1.png)

> **Symptôme 2 :** Échec de la commande ping

> Outil utilisé : ping

> Machine utilisée : atelier

> Commande :
> ping woodytoys.lab

* Ping Error :

![Ping Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/ping.png)

> **Symptôme 3 :** Échec de résolution avec nslookup

> Outil utilisé : nslookup

> Machine utilisée : direction

> Commande :
> ping woodytoys.lab

* nslookup Error :

![Ping Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/nslookup.png)


### Description du problème

Étant donné que j'ai perdu cette trace, j'ai récupéré les flags depuis ChatGPT.
# Problème de récursion (Recursion Not Allowed)
![Ping Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/flags.png)
![image](https://github.com/user-attachments/assets/31d824b7-4d4a-47cb-b4a7-2aa2b97ef3ba)
![image](https://github.com/RajaeBou/troubleshooting/blob/main/image/wireshark%20RA.png)
*le serveur refuse la requête et désactive la récursion (flag RA = 0) :
![image](https://github.com/RajaeBou/troubleshooting/blob/main/image/checkconf.png)

#Erreur liée à forward only:
Le résolveur tente de résoudre les requêtes localement avant de les transmettre aux serveurs DNS autoritaires associés. Cela bloque certaines requêtes :
![image](https://github.com/RajaeBou/troubleshooting/blob/main/image/wireshark%20RA.png)

### Proposition de solution 
*Ajouter la directive forward only; dans le fichier de configuration pour la zone '0.168.192.in-addr.arpa'.
image: only 

* apres examiner le sous réseau j'ai remarque que le sous reseau n est pas bon , changer +ajouter image hassan + 
Examiner la configuration de l'adresse IP dans allow-recursion et identifier qu'elle autorise un sous-réseau non conforme à celui attendu.



