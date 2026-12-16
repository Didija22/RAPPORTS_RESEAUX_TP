**Université Cheikh Anta Diop de Dakar**

![Logo UCAD](images/logo.png)

**École Supérieure Polytechnique**  
**Département Génie Informatique**  
**Année universitaire : 2026 – 2027**

**Services Réseaux Avancés**

# Rapport TP Mise en place d’un serveur DNS avec BIND9

**Étudiante :** Khadidiatou Samba  
**Professeur :** Dr Keba Gueye

---

## Environnement utilisé

- Serveur : machine virtuelle Ubuntu 22.04 avec BIND 9.18. Elle a deux cartes : `enp0s3` (`192.168.1.17`) et `enp0s8` (`192.168.10.1`).
- Client : mon ordinateur Windows.
- Domaine créé pour le TP : `glsi.local`. Le serveur DNS s’appelle `ns1.glsi.local`.

## Partie 1 : Comprendre le DNS

### À quoi sert le DNS ?

Le DNS traduit un nom en adresse IP, et inversement. Les gens retiennent plus facilement `www.esp.sn` qu’une suite de chiffres, alors que les machines communiquent avec des adresses IP.

### Les serveurs racines

Tout en haut du DNS, il y a 13 serveurs racines, nommés de `a` à `m` (`a.root-servers.net`, `b.root-servers.net`…). Ils savent où trouver les serveurs de chaque extension (`.sn`, `.org`, `.net`…). La commande `nslookup -type=NS .` les affiche tous, avec leur adresse IPv4. Dans cette réponse, `a` et `b` ont aussi une adresse IPv6.

![Capture 1 (page 2)](images/capture-01.png)

### Les domaines de premier niveau

Les domaines de premier niveau sont les extensions comme `.sn`, `.org` ou `.net`. Pour `.sn`, la commande `Resolve-DnsName -Name "sn." -type NS` donne six serveurs. Deux sont au Sénégal (`ns.ucad.sn` et `ns1.sonatel.sn`), les quatre autres sont situés dans le monde. L’organisme qui gère les noms d’une extension s’appelle un NIC : `nic.sn` pour le Sénégal.

![Capture 2 (page 3)](images/capture-02.png)

### Les domaines de deuxième niveau

Un domaine de deuxième niveau est un nom placé devant l’extension, comme `esp.sn`. Un nom devant lui, comme `www.esp.sn`, est un sous-domaine. Les serveurs de `esp.sn` sont `dns.ucad.sn` et `ns.ucad.sn`, et l’adresse de `ns.ucad.sn` est `196.1.95.1`. Dans ce TP, je crée mon propre domaine de ce niveau, `glsi.local`, avec le sous-domaine `www.glsi.local`.

![Capture 3 (page 3)](images/capture-03.png)

## Partie 2 : Associer un nom à une adresse avec le fichier hosts

Avant d’avoir un serveur DNS, une machine peut déjà associer un nom à une adresse avec son fichier `/etc/hosts`. J’ai d’abord essayé `ping www.glsi.sn` : le nom est inconnu (« Name or service not known »). J’ai alors ouvert `/etc/hosts` avec nano et ajouté le nom `www.glsi.sn` sur la ligne de `127.0.0.1`. Cette fois, le `ping` fonctionne, mais il répond depuis `localhost`, c’est-à-dire la machine elle-même.

![Capture 4 (page 4)](images/capture-04.png)

![Capture 5 (page 4)](images/capture-05.png)

J’ai ensuite relevé l’adresse de ma machine avec `ip -br a` : `192.168.1.17`. Puis j’ai ajouté dans `/etc/hosts` la ligne `192.168.1.17 www.glsi.sn`. Avec une autre machine virtuelle, on pourrait de la même façon lui associer son adresse et le nom du site qu’on veut. Le fichier `hosts` ne marche que sur la machine où on l’écrit : pour que tout le réseau connaisse les noms, il faut un serveur DNS.

![Capture 6 (page 4)](images/capture-06.png)

![Capture 7 (page 4)](images/capture-07.png)

## Partie 3 : Installation de BIND9

BIND9 est le logiciel de serveur DNS. Je l’ai installé avec `sudo apt install bind9 bind9utils bind9-doc -y`. Le service s’appelle `named`. Il est `active (running)`. Les messages « network unreachable » affichés en dessous viennent de l’IPv6 : la machine ne peut pas joindre les serveurs racines en IPv6, ce qui est sans gravité.

![Capture 8 (page 5)](images/capture-08.png)

![Capture 9 (page 5)](images/capture-09.png)

Un serveur DNS écoute sur le port 53. La commande `ss -lunp | grep :53` montre que `named` écoute bien sur ce port, sur les adresses de la machine (`192.168.1.17`, `192.168.10.1` et `127.0.0.1`).

![Capture 10 (page 5)](images/capture-10.png)

## Partie 4 : Configuration du serveur

### Sauvegarder les fichiers et préparer le dossier des zones

Avant de modifier la configuration, j’ai fait une copie de sécurité des fichiers `named.conf.local` et `named.conf.options` (extension `.old`). J’ai aussi créé un dossier `zones` dans `/etc/bind` pour ranger les fichiers de zone.

![Capture 11 (page 6)](images/capture-11.png)

### Les options du serveur (named.conf.options)

Chaque ligne a un rôle :

- `listen-on` : les adresses sur lesquelles le serveur écoute.
- `allow-query` : qui a le droit de poser des questions, ici ma machine et le réseau `192.168.1.0/24`.
- `recursion yes` et `allow-recursion` : le serveur accepte de chercher une réponse à la place du client, pour les mêmes réseaux.
- `forwarders` : si le serveur ne connaît pas la réponse, il la demande à `8.8.8.8` et `1.1.1.1`.
- `dnssec-validation auto` : il vérifie la signature des réponses.

![Capture 12 (page 6)](images/capture-12.png)

### Les zones (named.conf.local)

Une zone est la partie du DNS dont le serveur est responsable. J’en ai déclaré deux : `glsi.local` (zone directe, nom vers adresse) et `1.168.192.in-addr.arpa` (zone inverse, adresse vers nom). Chacune pointe vers un fichier de zone, et `type master` indique que ce serveur est la source de la zone.

![Capture 13 (page 7)](images/capture-13.png)

Remarque : sur cette capture, le chemin du fichier de la zone directe est `/etc/bind/db.glsi`, alors que le fichier est dans `/etc/bind/zones/`. Je l’ai corrigé ensuite (voir la partie « Difficultés rencontrées »).

### La zone directe (db.glsi)

Le fichier de zone `db.glsi` contient les enregistrements :

- `SOA` : l’identité de la zone (serveur principal `ns1.glsi.local.`, responsable, numéro de série et durées).
- `NS` : le serveur de noms de la zone, `ns1.glsi.local.`.
- `A` : un nom vers une adresse (`ns1` en `192.168.1.17`, `www` en `192.168.1.18`, `mail` en `192.168.1.17`, `cl1` en `192.168.1.5`).
- `CNAME` : un deuxième nom pour la même machine (`web` est un alias de `www`).
- `MX` : le serveur de messagerie du domaine, ici `mail.glsi.local.` avec la priorité 10.

![Capture 14 (page 7)](images/capture-14.png)

### La zone inverse (db.inv)

La zone inverse contient des enregistrements `PTR`, qui associent une adresse à un nom : `17` vers `ns1.glsi.local.` et `mail.glsi.local.`, `18` vers `www.glsi.local.` et `5` vers `cl1.glsi.local.`. Le nombre à gauche est le dernier chiffre de l’adresse `192.168.1.x`. L’adresse `.17` a deux noms, donc la recherche inverse en renvoie deux.

![Capture 15 (page 8)](images/capture-15.png)

### Vérifier les fichiers et redémarrer

`named-checkconf` vérifie la configuration (il n’affiche rien si tout va bien), et `named-checkzone` vérifie un fichier de zone : il répond `OK` et le numéro de série chargé. Pour la zone directe, j’ai testé `named-checkzone glsi.local /etc/bind/zones/db.glsi`, puis pour la zone inverse `named-checkzone 1.168.192.in-addr.arpa /etc/bind/zones/db.inv`. Ensuite, j’ai redémarré le service avec `systemctl restart named`.

![Capture 16 (page 8)](images/capture-16.png)

![Capture 17 (page 8)](images/capture-17.png)

![Capture 18 (page 8)](images/capture-18.png)

Enfin, j’ai modifié `/etc/resolv.conf` pour que la machine utilise son propre serveur DNS et complète les noms courts avec `search glsi.local`. Ainsi, `www` est automatiquement compris comme `www.glsi.local`.

![Capture 19 (page 9)](images/capture-19.png)

## Partie 5 : Tests

Les tests utilisent `nslookup` et `dig`, qui interrogent un serveur DNS. Le message « .local is reserved for Multicast DNS » affiché par `dig` n’est pas une erreur : l’extension `.local` est réservée à un autre mécanisme (mDNS), et on préfère une autre extension pour un vrai réseau.

### Résolution directe : nom vers adresse

`nslookup www.glsi.local 192.168.1.17` interroge mon serveur et répond `192.168.1.18`. `mail.glsi.local` donne `192.168.1.17`.

![Capture 20 (page 9)](images/capture-20.png)

![Capture 21 (page 9)](images/capture-21.png)

### Alias, messagerie et recherche inverse

Avec `dig`, `web.glsi.local` renvoie son alias `www.glsi.local` puis `192.168.1.18`. L’enregistrement MX de `glsi.local` est `10 mail.glsi.local.` et l’adresse du serveur de messagerie (`192.168.1.17`) est donnée en même temps. La recherche inverse de `192.168.1.18` retrouve `www.glsi.local`. Le drapeau `aa` des réponses signifie que le serveur est autoritatif pour la zone.

![Capture 22 (page 10)](images/capture-22.png)

![Capture 23 (page 10)](images/capture-23.png)

![Capture 24 (page 11)](images/capture-24.png)

### Test depuis Windows

Depuis mon ordinateur Windows, `nslookup www.glsi.local 192.168.1.17` répond aussi `192.168.1.18` : le serveur répond donc correctement à une autre machine du réseau. La ligne « Server » affiche `mail.glsi.local` parce que Windows retrouve le nom du serveur par une recherche inverse, et que `192.168.1.17` a deux noms.

![Capture 25 (page 11)](images/capture-25.png)

## Conclusion

Ce TP m’a permis de comprendre comment fonctionne le DNS, des serveurs racines jusqu’à un nom comme `www.esp.sn`, et de mettre en place mon propre serveur avec BIND9 : configuration du serveur, création d’une zone directe et d’une zone inverse, vérification des fichiers, puis tests avec `nslookup` et `dig` depuis Ubuntu et depuis Windows. Les erreurs rencontrées (un chemin de fichier de zone incorrect et une zone inverse pas encore chargée) m’ont appris à vérifier les fichiers et à redémarrer BIND pour que les changements soient pris en compte.
