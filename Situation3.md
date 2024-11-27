### Identification du problème

-L'utilisateur ne peut pas accéder à la machine ou au service associé au domaine woodytoys.lab, car le serveur DNS ne parvient pas à résoudre ce domaine.
* Dig Error : 

    status: NXDOMAIN


>**Symptôme 2 :** Refus du DNS avec dig

>Outil utilisé : dig

>Machine utilisée : atelier

>Commande :
dig @192.168.0.2 woodytoys.lab

>Déduction :**
le serveur DNS local (192.168.0.2) renvoie une erreur NXDOMAIN, indiquant l'absence d'enregistrements pour ce domaine ou une mauvaise configuration du serveur DNS.
***


* Dig Error : 

![dig Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/dig-2.png)

![Wireshark-DNS](https://github.com/RajaeBou/troubleshooting/blob/main/image/wireshark-2.png)

### Description du problème

* Le problème réside dans l'incapacité à résoudre le domaine woodytoys.lab,le serveur DNS local (192.168.0.2) ne possède pas d'enregistrements pour ce domaine, renvoyant une erreur NXDOMAIN.


dig, indique que le serveur DNS local (192.168.0.2) ne possède pas d'enregistrements pour le domaine woodytoys.lab.

### Proposition de solution 
1. Utiliser la commande named-checkconf pour vérifier la configuration DNS.

* Commande : dig woodytoys.lab 

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/resultats2.png)
