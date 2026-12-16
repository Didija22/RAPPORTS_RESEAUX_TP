**Université Cheikh Anta Diop de Dakar**

![Logo UCAD](images/logo.png)

**École Supérieure Polytechnique**  
**Département Génie Informatique**  
**Année universitaire : 2026 – 2027**

**Services Réseaux Avancés**

# Rapport TP Mise en place d’un serveur DHCP avec Kea

**Étudiante :** Khadidiatou Samba  
**Professeur :** Dr Keba Gueye

---

## Environnement utilisé

- Serveur : machine virtuelle Ubuntu 22.04 avec Kea 2.0.2 et MariaDB 10.6.
- Réseau du TP : `192.168.10.0/24`. Le serveur DHCP a l’adresse `192.168.10.1`. Il distribue les adresses de `192.168.10.100` à `192.168.10.200` et réserve `192.168.10.50` à une adresse MAC précise.
- Le serveur a deux cartes : `enp0s3` (accès par pont, `192.168.1.17`) pour internet, et `enp0s8` (réseau privé hôte, `192.168.10.1`) pour le DHCP.
- Client : mon ordinateur Windows, avec la carte « Ethernet 4 » (VirtualBox Host-Only), d’adresse MAC `0A-00-27-00-00-11`.

## Étape 1 : Installation et configuration de Kea

### Installer Kea et vérifier la version

Kea est le serveur DHCP : il donne automatiquement une adresse IP aux machines qui se connectent au réseau. J’ai installé les paquets avec `sudo apt install kea-dhcp4-server kea-admin mariadb-server -y`. Ils étaient déjà installés. Le service est actif, et `kea-dhcp4 -V` indique la version 2.0.2.

![Capture 1 (page 2)](images/capture-01.png)

![Capture 2 (page 2)](images/capture-02.png)

![Capture 3 (page 3)](images/capture-03.png)

### Préparer le réseau

Le serveur DHCP doit écouter sur une carte réseau à part. La carte `enp0s3` garde internet (`192.168.1.17`), et la carte `enp0s8` reçoit l’adresse fixe `192.168.10.1/24`. J’ai aussi désactivé le DHCP de VirtualBox, pour qu’il ne réponde pas à la place de Kea.

![Capture 4 (page 3)](images/capture-04.png)

### Écrire la configuration

J’ai d’abord fait une copie de sécurité du fichier de configuration, puis je l’ai modifié avec nano. Le fichier `/etc/kea/kea-dhcp4.conf` indique : la carte qui écoute (`enp0s8`), l’endroit où garder les baux (base `mysql`, voir l’étape 5), le réseau `192.168.10.0/24`, la plage d’adresses (`192.168.10.100` à `192.168.10.200`), la réservation de `192.168.10.50` pour une MAC, et les infos données aux clients : passerelle `192.168.10.1`, DNS `1.1.1.1` et `8.8.8.8`, domaine `glsi.local`. Le mot de passe est masqué.

![Capture 5 (page 3)](images/capture-05.png)

![Capture 6 (page 4)](images/capture-06.png)

![Capture 7 (page 4)](images/capture-07.png)

Sur cette capture, la réservation utilise la MAC `0a:00:27:00:00:0f`, celle de ma carte Windows à ce moment-là. VirtualBox a ensuite recréé la carte, et sa MAC est devenue `0a:00:27:00:00:11`. Je l’ai corrigée à l’étape 4.

## Étape 2 : Validation de la syntaxe et redémarrage

La commande `kea-dhcp4 -t` vérifie le fichier de configuration sans démarrer le serveur. S’il n’y a pas d’erreur, le résultat est `0`. Ici, Kea indique qu’il écoute sur `enp0s8` et qu’il a chargé le réseau `192.168.10.0/24`, puis `echo $?` affiche `0` : le fichier est correct.

![Capture 8 (page 5)](images/capture-08.png)

J’ai ensuite redémarré le service. Il est bien `active (running)`.

![Capture 9 (page 5)](images/capture-09.png)

## Étape 3 : Demande d’adresse et cycle DORA dans Wireshark

Quand un client arrive sur le réseau, il n’a pas encore d’adresse. Il échange quatre messages avec le serveur, qu’on appelle DORA : Discover (le client cherche un serveur DHCP), Offer (le serveur propose une adresse), Request (le client accepte) et Acknowledge (le serveur confirme). Je les ai observés avec Wireshark, avec le filtre `bootp`.

Sur Windows, j’ai mis la carte « Ethernet 4 » en DHCP avec la commande `netsh`. Puis, avec Wireshark ouvert sur cette carte, j’ai redemandé une adresse avec `ipconfig /release` et `ipconfig /renew "Ethernet 4"`. La carte reçoit une adresse en `192.168.10.x`, la passerelle `192.168.10.1` et le domaine `glsi.local` : ces informations viennent bien de Kea.

![Capture 10 (page 5)](images/capture-10.png)

![Capture 11 (page 6)](images/capture-11.png)

Dans Wireshark, on voit les quatre messages : le Discover du client, l’Offer et l’ACK envoyés par `192.168.10.1`, et le Request du client. Lors de ce premier essai, Windows a reçu `192.168.10.100`, une adresse de la plage, et non `192.168.10.50`. La raison est que la MAC de la carte avait changé : je l’ai corrigé à l’étape 4.

![Capture 12 (page 6)](images/capture-12.png)

## Étape 4 : Réservation par adresse MAC

Une réservation dit à Kea : « la machine qui a cette MAC reçoit toujours cette adresse ». J’ai relevé la vraie MAC de la carte avec `ipconfig /all` : `0A-00-27-00-00-11`. Elle était différente de celle écrite dans le fichier (`0f`). J’ai donc corrigé la réservation, vérifié le fichier avec `kea-dhcp4 -t`, redémarré Kea, puis refait un `ipconfig /release` et un `ipconfig /renew`. Cette fois, Windows reçoit `192.168.10.50`, du serveur `192.168.10.1`.

![Capture 13 (page 6)](images/capture-13.png)

Dans Wireshark, le détail du paquet Offer le confirme : la ligne « Your (client) IP address » vaut `192.168.10.50`, pour la MAC `0a:00:27:00:00:11`.

![Capture 14 (page 7)](images/capture-14.png)

## Étape 5 : Base MySQL et API REST

### Mettre les baux dans MariaDB

Par défaut, Kea garde les baux (les adresses prêtées) dans un fichier. Je les ai mis dans une base MariaDB pour les conserver et les interroger. J’ai créé la base `kea` et l’utilisateur `kea` avec tous les droits sur cette base. Puis la commande `kea-admin db-init mysql` a créé les tables. J’ai enfin indiqué cette base dans la section `lease-database` du fichier de configuration. Les mots de passe sont masqués.

![Capture 15 (page 7)](images/capture-15.png)

![Capture 16 (page 8)](images/capture-16.png)

La base contient 52 tables, dont `lease4`, qui garde les baux IPv4.

![Capture 17 (page 8)](images/capture-17.png)

![Capture 18 (page 9)](images/capture-18.png)

### Interroger Kea avec l’API REST

L’API REST permet de poser des questions à Kea avec une requête HTTP, par exemple « donne-moi la liste des baux ». Il faut trois choses : la bibliothèque `libdhcp_lease_cmds.so` (qui ajoute à Kea les commandes sur les baux), un `control-socket` (le fichier par lequel Kea reçoit les commandes) et le programme `kea-ctrl-agent` (qui reçoit les requêtes HTTP et les envoie à Kea).

J’ai vérifié que la bibliothèque existe, puis je l’ai ajoutée au fichier de configuration avec le `control-socket`, grâce à un petit script Python. La commande `grep` montre que les deux blocs sont bien dans le fichier. Kea valide la configuration et je l’ai redémarré.

![Capture 19 (page 9)](images/capture-19.png)

![Capture 20 (page 9)](images/capture-20.png)

![Capture 21 (page 10)](images/capture-21.png)

![Capture 22 (page 10)](images/capture-22.png)

![Capture 23 (page 10)](images/capture-23.png)

Le programme `kea-ctrl-agent` est actif et écoute sur le port 8000 de la machine.

![Capture 24 (page 10)](images/capture-24.png)

![Capture 25 (page 11)](images/capture-25.png)

Un premier essai a échoué avec le message « unable to forward command to the dhcp4 service : No such file or directory ». L’agent cherchait le socket dans `/tmp`, alors que Kea l’avait créé dans `/run/kea`. J’ai corrigé le chemin dans le fichier `/etc/kea/kea-ctrl-agent.conf` et redémarré l’agent. La commande `lease4-get-all` répond alors `result: 0` et « 1 IPv4 lease(s) found » : le bail `192.168.10.50` pour la MAC `0a:00:27:00:00:11`, d’une durée de 3600 secondes.

![Capture 26 (page 11)](images/capture-26.png)

On retrouve le même bail dans la table `lease4` de MariaDB. La fonction `INET_NTOA` sert à afficher l’adresse en notation habituelle, car elle est stockée sous forme de nombre.

![Capture 27 (page 11)](images/capture-27.png)

## Difficultés rencontrées

- Le serveur DHCP de VirtualBox répondait avant Kea et donnait des adresses en `192.168.56.x`. Je l’ai désactivé et j’ai utilisé une carte dédiée, `enp0s8`.
- La MAC de la carte Windows a changé après la reconfiguration de VirtualBox (`0f` devenue `11`). La réservation ne marchait plus et la machine recevait une adresse de la plage. J’ai corrigé la MAC dans le fichier.
- L’agent `kea-ctrl-agent` cherchait le socket de Kea dans `/tmp` au lieu de `/run/kea`. J’ai corrigé le chemin dans son fichier de configuration.

## Conclusion

Ce TP m’a permis de mettre en place un serveur DHCP Kea de bout en bout : configuration d’un réseau avec une plage d’adresses et une réservation par adresse MAC, validation de la configuration, observation des quatre messages DORA dans Wireshark, stockage des baux dans MariaDB et consultation des baux avec l’API REST.
