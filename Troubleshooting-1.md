# Troubleshooting DHCP
Auteur(s) : Grégory Ly - HE201552
Date : 09-11-2025
## 1. Bug Report
Les employés de WoodyToys n'ont plus accès à internet suite au passage d'un consultant externe venu travailler sur le serveur DHCP.

* OS : Linux
* Plus d'accès à internet.


## 2. Collecte des symptômes

1.PING

* Hôtes : Direction
> * Destination : 1.1.1.1
> * Résultat : Ping de retour
> * Résultat attendu : Ping de retour

* Hôtes : Atelier
> * Destination : 1.1.1.1
> * Résultat : Ping de retour
> * Résultat attendu : Ping de retour

* Hôtes : DHCP
> * Destination : 1.1.1.1
> * Résultat : Ping de retour
> * Résultat attendu : Ping de retour

* Hôtes : Atelier
> * Destination : 1.1.1.1
> * Résultat : Ping de retour
> * Résultat attendu : Ping de retour

*  Hôtes : tous les appareils
> * Destination www.google.com
> * Résultat : Problème résolution de nom
> * Résultat attendu : Ping de retour

2. Wireshark

* Serveur DHCP - Switch
> * Requetes DORA fonctionnent --> relance plusieurs fois du leasing d'adresses
> * Source port 68 --> Correct
> * Destination port 67 --> Correct

## 3. Identification et description du problème
> Les appareils peuvent pinger des adresses IP mais ne peuvent pas pinger des URL. 
> Possibilité d'avoir une erreur dans la configuration du résolveur.
> Possibilité d'avoir une erreur dans la configuration du résolveur dans le fichier dhcpd.conf 

## 4. Proposition de solution
> L'adresse ip du resolveur dans le fichier ne correspondait pas à l'adresse ip du résolveur.

* Changement effectués : 

> addresse ip modifiée dans le fichier dhcpd.conf 
> tout le système a été relancé
> Renouvellement des demandes de tous les postes hôtes du réseau.

* Résolution : 
* ping www.google.com --> Réussi 👍 
<img width="1874" height="820" alt="Capture d&#39;écran 2025-11-09 194205" src="https://github.com/user-attachments/assets/67740063-0679-4dc7-b4c9-f8b05e12fe93" />
