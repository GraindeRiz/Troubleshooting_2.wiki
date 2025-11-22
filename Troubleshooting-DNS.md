# Troubleshooting DNS
Auteur(s) : Grégory LY
* Date : 22 novembre 2025
* Usage des IAGs : Aucun.
* Usage de template : [Template DHCP](https://github.com/EphecLLN/template-rapport-troubleshooting/wiki/Troubleshooting-DHCP)

## 1. Bug Report

* Retour utilisateurs : Impossibilité de se connecter aux services internes de l'entreprise(Intranet et mail). Impossible de contacter les serveurs internes 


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


2. Collecte des symptômes
Après la description du bug vient la phase d'enquête. Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré. Pour cela, à vous d'utiliser les bons outils !

Dans ce rapport, pour chaque outil utilisé :

Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres
Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu)
Donnez l'output obtenu (screenshot ou output textuel selon les circonstances)
Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse)
Liste des outils :
Dans le cadre de ce cours, vous devez autant que possible utiliser systématiquement :

Wireshark,
netstat,
les logs du/des services concernés
Selon les cas, vous pourriez aussi utiliser :

ping,
traceroute,
ip a,
dig/nslookup,
affichage de fichiers systèmes,
nmap, ...
Note : Au stade actuel, vous ne devez toujours pas aller examiner les fichiers de configuration. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.

3. Identification et description du problème
Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.

Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.
Exemple fictif et non technique :

Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.
J'investigue et récolte un indice : mon fils a du chocolat sur le visage
Hypothèse : mon fils a mangé le chocolat.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident.
Votre hypothèse devrait vous indiquer une erreur probable dans les configurations. Allez à présent vérifier dans les fichiers de configuration si elle est correcte.
4. Proposition de solution
Une fois le problème identifié, il faut le corriger.

Expliquez les changements effectués pour rétablir l'état attendu du système.
Validez votre résolution :
donnez les commandes à utiliser pour prouver que le bug est résolu.
montrer une preuve (screenshot) que c'est bien le cas
