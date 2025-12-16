# Troubleshooting DNS
Auteur(s) : Grégory LY
* Date : 22 novembre 2025
* Usage des IAGs : Aucun.
* Usage de template : [Template DHCP](https://github.com/EphecLLN/template-rapport-troubleshooting/wiki/Troubleshooting-DHCP)
* Situation 2
* [Première soumission](https://github.com/GraindeRiz/Troubleshooting_2/wiki/Troubleshooting-DNS/87128629a55c57490879a37918f505f4e348c084)

## 1. Bug Report

* Retour utilisateurs : Le directeur signale des problèmes de connexion Internet et d’accès aux services de l’entreprise.(Intranet et mail). Impossible de contacter les serveurs internes 


* Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

  * Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
  * Démarrer les deux postes clients et les trois serveurs.
  * Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
  * Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.
  * Sur le SOA : lancer la commande "named -g" dans le répertoire /etc/bind/.

* Schéma représentant l'infrastructure du réseau avec son addresse IP : 
<img width="1915" height="1571" alt="image" src="https://github.com/user-attachments/assets/8aeb672b-1a69-4c52-aa7d-3d289e0c2e1e" />

* Pour mettre en évidence le bug,ouvrir le poste "direction" ou "atelier" et essayer de contacter une des machines/serveurs interne.
<img width="1570" height="470" alt="image" src="https://github.com/user-attachments/assets/f0b4f48e-d5cf-4e07-a53b-a1ec21bde49d" />


## 2. Collecte des symptômes
Pour les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

### Connectivité réseau:
Pour vérifier la connectivité interne on effectue des pings vers des hôtes internes.

> Résultat attendu : Ping de réponse

> Résultat obtenu : Les machines Resolveur et SOA ont bien répondus aux pings.

<img width="1817" height="902" alt="image" src="https://github.com/user-attachments/assets/1be0a377-1c62-4c73-87d4-cbf6cfe73155" />


### Couche transport:
Comme nous pouvons voir la connectivité interne fonctionne, on suppose que le problème vient de la résolution de noms gérée par le SOA.
* On va vérifier que le service **named** écoute bien sur les bons ports avec la commande `netstat`.
  * On peut voir que le service**named** écoute les port TCP 53 et TCP 953. 

<img width="2673" height="742" alt="image" src="https://github.com/user-attachments/assets/52a8d731-9871-408d-b663-6a3aa22dc1c1" />

**Conclusion : la couche transport semble bien fonctionner**

### Couche applicative
Puisque les couches 3 et 4 semblent fonctionnelles, le problème est probablement au niveau applicatif. Puisque la connectivité IP fonctionne, l'échec des pings vers les machines internes doit venir d'une autre cause.

La panne semble venir de la résolution de nom. Dans ce labo, la résolution de noms interne se fait par le SOA. 

* On utilise la commande `dig` pour vérifier si le programme `named` sur le SOA fonctionne depuis un des clients.
<img width="2175" height="624" alt="image" src="https://github.com/user-attachments/assets/4df1ec2a-8fac-4c4e-942f-400a541cd1c9" />

On peut voir que la connexion lui est refusée sur le port 53.

**Conclusion : Le résolveur répond bien mais refuse l'accès par le port 53.**

## 3. Identification et description du problème
* On sait que la connectivité fonctionne, les pings internes fonctionnent.
* Le service `named` est bien en état de fonctionnement. 
* Mais que l'accès est refusé sur le port 53.

Une piste pourrait être que l'écoute du SOA n'est pas bonne.

En consultant le fichier de configuration named.conf, on peut voir que le SOA n'écoute qu'en Loopback.



## 4. Proposition de solution
Pour résoudre le problème, il suffit d'entrer l'adresse du réseau privé dans la ligne de configuration listen-on (dans le fichier /etc/bind/named.conf du SOA) pour que le SOA puisse écouter sur cette adresse.

Pour vérifier que le bug est bien corrigé, il suffit de reproduire le ping qui mettait le problème en évidence :
<img width="2062" height="1483" alt="image" src="https://github.com/user-attachments/assets/83d42c8b-803e-4d99-8ac4-75ea71ae4aac" />

**On peut cette fois constater que l'on arrive a ping les services internes de l'entreprise.**

