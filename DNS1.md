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

*Après avoir examiné le sous-réseau, j'ai constaté qu'il n'est pas correct. Il faut vérifier la configuration de l'adresse IP dans la directive allow-recursion et identifier qu'elle autorise un sous-réseau qui ne correspond pas à celui attendu.
![sous-d](https://github.com/user-attachments/assets/345f51c2-83c6-4c87-a4da-11149e6a33c8)


# Résultats : 
![résultat](https://github.com/user-attachments/assets/49ca6822-f651-4cd3-81a1-a8df07b09120)

![test1](https://github.com/user-attachments/assets/d949c4e8-6840-44e6-a89f-a18746485278)

![test1](https://github.com/user-attachments/assets/1f492e62-6cc3-4e15-b9ab-ed857c2ad819)

