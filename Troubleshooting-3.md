# Troubleshooting DHCP
* Auteur(s) : Grégory Ly - HE201552
* Date : 09-11-2025
* Situation : 2
* Usage des IAG's : Correction de l'orthographe
## 1. Bug Report
* Retours utilisateurs : Impossibilité de consulter les mails depuis les clients mails.  

* Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :
* * Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
* * Démarrer les deux postes clients et les 4 serveurs. (DHCP, RESOLVEUR, SOA, MAIL).
* * Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
* * Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.
* * Sur le serveur mail : lancer la commande "postfix start" et "dovecot".

Voici le schéma représentant l'infrastructure IT de l'entreprise Woodytoys : 
<img width="1031" height="873" alt="image" src="https://github.com/user-attachments/assets/44f48702-936c-42ae-b3a8-00369c368ed9" />

* Pour mettre en évidence le bug, on ouvre une console et on lance le programme mutt et on regarde ce que l'on obtient : 
Nous obtenons effectivement une erreur 

<img width="1748" height="1214" alt="image" src="https://github.com/user-attachments/assets/5a36564a-8738-4b43-9b5a-f5a93bc9c95a" />

## 2. Collecte des symptômes



## 3. Identification et description du problème


## 4. Proposition de solution

