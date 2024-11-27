### Identification du problème

 - Pour l'utilisateur, cela signifie que le domaine est "inconnu" ou que le service DNS ne fonctionne pas comme attendu.
* 


-L'utilisateur ne peut pas accéder à la machine ou au service associé au domaine woodytoys.lab, car le serveur DNS ne parvient pas à résoudre ce domaine.
* Dig Error : 

    status: NXDOMAIN

L'application ne fonctionne pas correctement car elle ne parvient pas à localiser les ressources nécessaires à l'emplacement spécifié.

* Links Error :

    Error loading file:///root/www.woodytoys.lab:
No such file or directory

### Collecte des symptômes

> **Symptôme 1 :** Échec de la commande ping

> Outil utilisé : ping

> Machine utilisée : direction

> Commande :
> ping woodytoys.lab

* Ping Error :

![Ping Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/ping-2.png)

> **Déduction :**
> le problème réside au niveau de la résolution DNS, soit à cause d'une absence d'enregistrement pour ce domaine, soit en raison d'une configuration incorrecte du serveur DNS



>**Symptôme 2 :** Refus du DNS avec dig

>Outil utilisé : dig

>Machine utilisée : atelier

>Commande :
dig woodytoys.lab

>Déduction :**
le serveur DNS local (192.168.0.2) renvoie une erreur NXDOMAIN, indiquant l'absence d'enregistrements pour ce domaine ou une mauvaise configuration du serveur DNS.
***


* Dig Error : 

![dig Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/dig-2.png)

>**Symptôme 3 :** Fichier introuvable dans links

>Outil utilisé : links

>Machine utilisée : atelier

>Commande :

links file:///root/www.woodytoys.lab

>Déduction :** Le fichier ou répertoire /root/www.woodytoys.lab est introuvable.

* Links Error :

![Links Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/links.png)


![Wireshark-DNS](https://github.com/RajaeBou/troubleshooting/blob/main/image/wireshark-2.png)

### Description du problème

* Le problème réside dans l'incapacité à résoudre le domaine woodytoys.lab,le serveur DNS local (192.168.0.2) ne possède pas d'enregistrements pour ce domaine, renvoyant une erreur NXDOMAIN.

* ping et dig, indiquent que le serveur DNS local (192.168.0.2) ne possède pas d'enregistrements pour le domaine woodytoys.lab.

### Proposition de solution 
1. Utiliser la commande named-checkconf pour vérifier la configuration DNS.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/checkzone-2.png)
Ajouter la directive forward only; dans le fichier de configuration pour la zone '0.168.192.in-addr.arpa'.

1. Utiliser la commande named-checkconf pour vérifier la configuration DNS.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/checkconf.png)

Ajouter la directive forward only; dans le fichier de configuration pour la zone '0.168.192.in-addr.arpa'.

2.ajuster la configuration du serveur DNS:
Modification du paramètre allow-query pour permettre à toutes les machines de faire des requêtes DNS.
Validation de l'écoute sur toutes les interfaces .

>Résultats obtenus :

* Commande : dig -x 192.168.0.1
 
![](https://github.com/RajaeBou/troubleshooting/blob/main/image/r%C3%A9sultat.png)

* Commande : dig woodytoys.lab 

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/resultats2.png)

* commande : dig @192.168.0.2 woodytoys.lab

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/resultat2.3.png)







