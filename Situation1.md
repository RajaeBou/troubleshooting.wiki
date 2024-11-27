### Identification du problème

 -L'utilisateur ne peut pas accéder au service ou à la machine derrière woodytoys.lab:
* Ping Error :

    **ping: woodytoys.lab: Temporary failure in name resolution**

-Même si un serveur DNS est configuré, il est inutilisable, ce qui bloque toutes les tentatives d'accès aux services liés à woodytoys.lab.
* Dig Error : 

    status: REFUSED

L'application ne fonctionne pas correctement car elle ne parvient pas à localiser les ressources nécessaires à l'emplacement spécifié.

* Links Error :

    Error loading file:///root/www.woodytoys.lab:
No such file or directory


### Collecte des symptômes

> **Symptôme 1 :** Échec de la commande ping

> Outil utilisé : ping

> Machine utilisée : atelier

> Commande :
> ping woodytoys.lab

* Ping Error :

![Ping Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/ping.png)

> **Déduction :**
> Le problème vient d'une défaillance DNS. La machine n'arrive pas à résoudre woodytoys.lab en une adresse IP.

>**Symptôme 2 :** Refus du DNS avec dig

>Outil utilisé : dig

>Machine utilisée : atelier

>Commande :
dig woodytoys.lab

>Déduction :**
Le serveur DNS (192.168.0.2) refuse la requête DNS.
***


* Dig Error : 

![dig Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/dig.png)

>**Symptôme 3 :** Fichier introuvable dans links

>Outil utilisé : links

>Machine utilisée : atelier

>Commande :

links file:///root/www.woodytoys.lab

>Déduction :** Le fichier ou répertoire /root/www.woodytoys.lab est introuvable.

* Links Error :

![Links Error](https://github.com/RajaeBou/troubleshooting/blob/main/image/links.png)


![Wireshark-DNS](https://github.com/RajaeBou/troubleshooting/blob/main/image/wireshark-dns.png)

### Description du problème

* L'erreur se situe au niveau de la résolution DNS. Les captures d'écran montrent que le domaine woodytoys.lab ne peut pas être résolu en une adresse IP, ce qui empêche toute communication réseau avec ce domaine.

* Tous les outils (ping, links, dig) confirment que le problème est lié à la résolution DNS.

### Proposition de solution 

1. Utiliser la commande named-checkconf pour vérifier la configuration DNS.

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/checkconf.png)

Ajouter la directive forward only; dans le fichier de configuration pour la zone '0.168.192.in-addr.arpa'.

2.Examiner la configuration de l'adresse IP dans allow-recursion et identifier qu'elle autorise un sous-réseau non conforme à celui attendu.

>Résultats obtenus :

* Commande : dig -x 192.168.0.1
 
![](https://github.com/RajaeBou/troubleshooting/blob/main/image/test1.png)

* Commande : dig woodytoys.lab 

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/test2.png)

* commande : dig @192.168.0.2 woodytoys.lab

![](https://github.com/RajaeBou/troubleshooting/blob/main/image/test3.png)












