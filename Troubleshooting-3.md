# Troubleshooting DHCP
* Auteur(s) : Grégory Ly - HE201552
* Date : 09-11-2025
* Situation : 2
* Usage des IAG's : Correction de l'orthographe
## 1. Bug Report
* Retours utilisateurs : Impossibilité de consulter les mails depuis les clients mails.  

* Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :
  * Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
  * Démarrer les deux postes clients et les 4 serveurs. (DHCP, RESOLVEUR, SOA, MAIL).
  * Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
  * Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.
  * Sur le serveur mail : lancer la commande "postfix start" et "dovecot".

Voici le schéma représentant l'infrastructure IT de l'entreprise Woodytoys : 
<img width="1031" height="873" alt="image" src="https://github.com/user-attachments/assets/44f48702-936c-42ae-b3a8-00369c368ed9" />

* Pour mettre en évidence le bug, on ouvre une console et on lance le programme mutt et on regarde ce que l'on obtient : 
Nous obtenons effectivement une erreur 

<img width="1748" height="1214" alt="image" src="https://github.com/user-attachments/assets/5a36564a-8738-4b43-9b5a-f5a93bc9c95a" />

## 2. Collecte des symptômes
Pour les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

### Connectivité réseau:
On va commencer par vérifier la connectivité entre le serveur mail et les hôtes.
On effectue un ping ip depuis atelier et direction ==> mail.


<img width="688" height="256" alt="image" src="https://github.com/user-attachments/assets/3f2ca479-650f-4ffc-afc7-e8e674dcbdd8" />
<img width="682" height="323" alt="image" src="https://github.com/user-attachments/assets/df9877f7-11d9-49f9-897d-f4a27141480d" />

On effectue également un ping par nom.


<img width="798" height="278" alt="image" src="https://github.com/user-attachments/assets/f4dbb3f8-fcf0-4525-ace5-a5986cf4a0ab" />


**Conclusion : Les postes clients savent communiquer avec le serveur mail, ce qui veut également dire que la résolution de nom interne fonctionne bien.**

### Connectivité Transport : 
Pour commencer on va d'abord vérifier si le serveur mail écoute bien sur les bons ports en utilisant la commande `netstat -nltp` (pas besoin de U car nous n'utilisons que du TCP en mail).


<img width="1010" height="332" alt="image" src="https://github.com/user-attachments/assets/8fd6babc-9e31-4701-a44e-f3276b771ec9" />

**On peut voir sur l'image ci-dessus que le serveur mail écoute bien sur les ports 25, 110 et 143.**

### Connectivité Applicative : 
Pour continuer on va vérifier que les services mail fonctionnent et répondent correctement on se connectant avec telnet sur le port 25 pour l'envoi de mail.
(Capture Wireshark entre l'hôte tutu et le serveur mail.)


<img width="1962" height="562" alt="image" src="https://github.com/user-attachments/assets/bb1f61e5-8f7f-4ebe-b527-f1a517e32df2" />
<img width="810" height="333" alt="image" src="https://github.com/user-attachments/assets/556583a5-5ae1-41e0-bc59-0e61b16aab5c" />
<img width="823" height="948" alt="image" src="https://github.com/user-attachments/assets/bd9b9939-0461-4d9a-8d1c-1bf0cef98c75" />



**On peut voir que la liaison se fait bien en tcp avec le 3 way handshake et le flux tcp.
On a également été voir sur le serveur mail que le celui a bien réceptionné le mail dans la boite de toto et c'est effectivement le cas.**

Avec la commande `ps -A`, nous pouvons également observer que dovecot est bien en état de marche.

<img width="465" height="424" alt="image" src="https://github.com/user-attachments/assets/b70bc2cd-9ca4-4c66-8ae9-99d86eeb8b05" />


## 3. Identification et description du problème

Avec toutes ces informations, on peut voir que le serveur mail n'est pas impliquer dans le bug, ni le resolveur, ni le soa.
Il ne reste plus qu'une piste qui vient du programme mutt. Celui ci serait-il mal configuré dans son fichier de configuration ? 

Pour commencer on var aller voir les logs sur le serveur mail.


<img width="1733" height="142" alt="image" src="https://github.com/user-attachments/assets/3a76533b-71ef-4f4c-93f1-018f69d31aeb" />

**La on a une piste, on peut voir que le service dovecot essaie d'accéder au fichier /etc/mail.tutu ce qui n'est pas un répertoire de mbox.**



## 4. Proposition de solution

La solution est toute simple, il suffit de modifier le répertoire de mbox dans le fichier de configuation de dovecot.

Une fois le fichier dovecot.conf modifié, nous pouvons relancer mutt sur atelier.

<img width="1090" height="599" alt="image" src="https://github.com/user-attachments/assets/bfd9b497-914e-4500-a267-510dbdbe19fb" />


<img width="1155" height="293" alt="image" src="https://github.com/user-attachments/assets/aca54ead-addf-45dc-a694-66eec84f4cb2" />


**Nous y trouvons notre mail de test envoyé ci-dessus.
Les utilisateurs vont de nouveau pouvoir accéder a leur boite mail depuis mutt**


