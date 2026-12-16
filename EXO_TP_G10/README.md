**Université Cheikh Anta Diop de Dakar**

![Logo UCAD](images/logo.png)

**École Supérieure Polytechnique**  
**Département Génie Informatique**  
**Année universitaire : 2026 – 2027**

**Services Réseaux Avancés**

# Rapport TP Mise en place d’un service DNS interne avec BIND9

**Étudiantes :** Khadidiatou Samba, Khadidjatou Thiam  
**Professeur :** Dr Keba Gueye

---

## Contexte et environnement utilisé

L’entreprise GLSI-Corp a déjà un serveur DHCP Kea et des accès distants (SSH, VNC/noVNC), mais les administrateurs se connectent encore par adresse IP. Nous avons mis en place une résolution de noms interne avec BIND9. Nous avons pris le numéro de groupe 10 : le domaine est `groupe10.lab` et le réseau `192.168.10.0/24`.

- `ns1` (serveur primaire), `dhcp` (Kea) et `srv-web` (SSH et noVNC) tournent sur la même machine virtuelle Ubuntu 22.04. Elle porte les adresses `192.168.10.10` (ns1), `192.168.10.5` (dhcp) et `192.168.10.20` (srv-web) sur la carte `enp0s8`.
- `ns2` (serveur secondaire) est une machine virtuelle Kali Linux, sur un autre ordinateur. Son adresse dans la zone est `192.168.10.11`.
- `client1` est un ordinateur Windows qui reçoit son adresse par DHCP (carte « Ethernet 4 »).
- Comme `ns1` et `ns2` sont sur deux ordinateurs différents, leurs réseaux privés VirtualBox ne se voient pas. Nous les avons reliés avec un réseau ZeroTier (`groupe10-lab`) : `ns1` y a l’adresse `10.31.147.223` et `ns2` l’adresse `10.31.147.244`.

## Étape 1 : Cache récursif

### Préparer les adresses de la machine

Nous avons ajouté les adresses `.5`, `.10` et `.20` à la carte `enp0s8` avec NetworkManager (`nmcli`), puis vérifié avec `ip -br a`. La même capture montre le fichier `named.conf.options` avant modification : il écoutait encore sur l’ancien réseau `192.168.1.x`.

Les trois commandes `nmcli` ajoutent les adresses `.5`, `.10` et `.20` à la carte `enp0s8`, puis `ip -br a show enp0s8` montre les quatre adresses (avec `.1`). En dessous, `cat` affiche l’ancien fichier `named.conf.options`, qui écoute encore sur `192.168.1.17`.

![Capture 1 (page 2)](images/capture-01.png)

### Configurer BIND9 en cache récursif

Dans `named.conf.options`, nous avons créé une liste d’adresses autorisées (`acl "lan"`) qui contient la machine et le réseau `192.168.10.0/24`. BIND n’écoute que sur `127.0.0.1` et `192.168.10.10`. Les requêtes (`allow-query`) et la récursion (`allow-recursion`) sont limitées à cette liste. Quand le serveur ne connaît pas la réponse, il la demande à `8.8.8.8` et `1.1.1.1` (`forwarders`). `named-checkconf` ne montre aucune erreur et le service est `active (running)`.

Le nouveau fichier `named.conf.options` : la liste `lan`, puis `listen-on`, `allow-query`, `allow-recursion` et `forwarders`.

![Capture 2 (page 3)](images/capture-02.png)

`grep` montre les lignes modifiées, `named-checkconf` ne renvoie aucune erreur, et `named` est `active (running)` après le redémarrage.

![Capture 3 (page 3)](images/capture-03.png)

### Comparer le Query time

Nous avons lancé deux fois la même commande `dig @192.168.10.10 www.wikipedia.org`. La première réponse prend 279 msec, car le serveur doit interroger le redirecteur. La deuxième prend 0 msec, car elle vient du cache. Le TTL de `dyna.wikimedia.org` est passé de 180 à 177 secondes : la réponse a donc bien été gardée en mémoire par notre serveur.

Première requête : `Query time: 279 msec`. La réponse vient du redirecteur.

![Capture 4 (page 4)](images/capture-04.png)

Même requête : `Query time: 0 msec`. La réponse vient du cache (le TTL est passé de 180 à 177).

![Capture 5 (page 4)](images/capture-05.png)

## Étape 2 : Zone directe

### Créer la zone groupe10.lab

Le fichier de zone `/etc/bind/zones/db.groupe10.lab` contient :

- `SOA` : l’identité de la zone (serveur principal `ns1.groupe10.lab.`, contact `admin`, numéro de série `2026121301`, et les durées de rafraîchissement).
- `NS` : les deux serveurs de noms, `ns1` et `ns2`.
- `A` : un nom vers une adresse (`ns1` en `.10`, `ns2` en `.11`, `dhcp` en `.5`, `srv-web` en `.20` et `client1` en `.100`).
- `CNAME` : `ssh` et `novnc` sont deux autres noms de `srv-web`.
- `MX` : le serveur de messagerie du domaine, `srv-web.groupe10.lab.` avec la priorité 10.
- `TXT` : un texte libre. Ici `"v=spf1 mx -all"`, qui indique que seuls les serveurs MX ont le droit d’envoyer du courrier pour le domaine.

Création du fichier de zone avec `tee` : on voit tous les enregistrements (SOA, NS, MX, TXT, A et CNAME).

![Capture 6 (page 5)](images/capture-06.png)

La zone est ensuite déclarée dans `named.conf.local` comme zone de type `master`. `named-checkzone` répond `OK` avec le numéro de série `2026121301`, puis nous avons redémarré BIND.

Ajout de la zone `groupe10.lab` (type `master`) dans `named.conf.local`.

![Capture 7 (page 5)](images/capture-07.png)

`named-checkzone` répond `OK` (serial `2026121301`), `named-checkconf` ne dit rien, puis BIND redémarre.

![Capture 8 (page 5)](images/capture-08.png)

### Tester avec dig

`srv-web` donne `192.168.10.20`. `ssh.groupe10.lab` renvoie son alias `srv-web.groupe10.lab` puis la même adresse. Les enregistrements MX, TXT et SOA sont aussi corrects. Le drapeau `aa` des réponses indique que le serveur est autoritatif pour la zone.

`dig` sur `srv-web` donne `192.168.10.20`. Sur `ssh`, la réponse contient l’alias (CNAME) puis l’adresse.

![Capture 9 (page 6)](images/capture-09.png)

Trois requêtes : MX (`10 srv-web.groupe10.lab.`), TXT (`"v=spf1 mx -all"`) et SOA.

![Capture 10 (page 6)](images/capture-10.png)

### Se connecter par nom en SSH

Le client Windows a une adresse du réseau (`192.168.10.100`). Nous lui avons indiqué notre serveur DNS avec `netsh interface ip set dns name="Ethernet 4" static 192.168.10.10` (le suffixe `glsi.local` qui s’affiche sur la première capture vient de l’ancien TP ; il change à l’étape 4). `nslookup ssh.groupe10.lab` répond `srv-web.groupe10.lab` (`192.168.10.20`) avec l’alias `ssh`. Le `ping` par le nom fonctionne, et `ssh nicababe@ssh.groupe10.lab` ouvre une session sur Ubuntu (à la première connexion, SSH demande de confirmer la clé du serveur : nous répondons `yes`).

`ipconfig` sur Windows : la carte Ethernet 4 a l’adresse `192.168.10.100`.

![Capture 11 (page 6)](images/capture-11.png)

`netsh` donne le DNS `192.168.10.10` à la carte, puis `nslookup ssh.groupe10.lab` répond `srv-web` (`192.168.10.20`) avec l’alias `ssh`.

![Capture 12 (page 7)](images/capture-12.png)

`ping ssh.groupe10.lab` réussit (4 réponses), puis `ssh nicababe@ssh.groupe10.lab` ouvre une session sur Ubuntu.

![Capture 13 (page 7)](images/capture-13.png)

### Se connecter par nom en noVNC

noVNC permet d’afficher le bureau distant dans un navigateur. Il a besoin de deux programmes sur le serveur : un serveur VNC (`vncserver :1`, qui écoute sur le port `5901`) et une passerelle web (`websockify`, qui écoute sur le port `6080` et relie le navigateur à VNC). Nous avons aussi installé les composants du bureau XFCE (`xfwm4`, `xfce4-panel`, `xfdesktop4`…).

`vncserver :1` crée la session VNC, et `ss -tlnp | grep 5901` montre qu’elle écoute sur le port 5901.

![Capture 14 (page 7)](images/capture-14.png)

`websockify` relie le port 6080 au port 5901 de VNC, et `ss` montre le port 6080 en écoute. Le message `Exit 1` vient d’un second lancement inutile, car le premier tournait déjà.

![Capture 15 (page 8)](images/capture-15.png)

`dpkg -l` : les paquets du bureau XFCE sont installés (lignes `ii`).

![Capture 16 (page 8)](images/capture-16.png)

Dans le navigateur de Windows, l’adresse `http://novnc.groupe10.lab:6080/vnc.html` s’ouvre : la connexion se fait bien par le nom `novnc.groupe10.lab`. Remarque : l’écran affiché est gris, car la session VNC n’affiche pas encore le bureau XFCE ; la résolution du nom, elle, fonctionne.

La page noVNC ouverte dans le navigateur, à l’adresse `novnc.groupe10.lab:6080/vnc.html`.

![Capture 17 (page 8)](images/capture-17.png)

## Étape 3 : Zone inverse

La zone inverse retrouve un nom à partir d’une adresse. Pour le réseau `192.168.10.0/24`, elle s’appelle `10.168.192.in-addr.arpa`. Son fichier contient les enregistrements `PTR` des machines fixes : `5` pour `dhcp`, `10` pour `ns1`, `11` pour `ns2` et `20` pour `srv-web`. Le nombre à gauche est le dernier chiffre de l’adresse.

Création du fichier de zone inverse avec les enregistrements PTR `5`, `10`, `11` et `20`.

![Capture 18 (page 9)](images/capture-18.png)

Déclaration de la zone `10.168.192.in-addr.arpa` dans `named.conf.local`.

![Capture 19 (page 9)](images/capture-19.png)

Avec `dig -x`, `192.168.10.20` retrouve `srv-web.groupe10.lab.`, et `.10`, `.5` et `.11` retrouvent `ns1`, `dhcp` et `ns2`.

`dig -x 192.168.10.20` renvoie `srv-web.groupe10.lab.` (réponse autoritative, drapeau `aa`).

![Capture 20 (page 9)](images/capture-20.png)

`dig -x` avec `+short` sur `.10`, `.5` et `.11` : on obtient `ns1`, `dhcp` et `ns2`.

![Capture 21 (page 10)](images/capture-21.png)

## Étape 4 : Intégration avec Kea

Kea peut envoyer le serveur DNS et le domaine aux clients en même temps que leur adresse. Après une copie de sécurité du fichier `kea-dhcp4.conf`, nous avons remplacé les DNS d’origine (`1.1.1.1, 8.8.8.8`) par notre serveur `192.168.10.10`, et le domaine `glsi.local` par `groupe10.lab`. Nous avons vérifié le résultat (le mot de passe de la base est masqué), validé le fichier avec `kea-dhcp4 -t` et redémarré Kea.

Copie de sécurité de la configuration de Kea, remplacement des DNS par `192.168.10.10` et du domaine par `groupe10.lab`, puis vérification des deux valeurs (mot de passe masqué).

![Capture 22 (page 10)](images/capture-22.png)

`kea-dhcp4 -t` valide la configuration (Kea écoute sur `enp0s8`, le sous-réseau est chargé), puis Kea redémarre.

![Capture 23 (page 10)](images/capture-23.png)

Sur le client Windows, `ipconfig /all` montre maintenant le suffixe DNS `groupe10.lab` et le serveur DNS `192.168.10.10`, reçus par DHCP. Le `ping srv-web` avec le nom court fonctionne : Windows ajoute tout seul le suffixe `groupe10.lab` et trouve `srv-web.groupe10.lab` (`192.168.10.20`).

`ipconfig /all` sur Windows : suffixe `groupe10.lab`, serveur DNS `192.168.10.10` et passerelle `192.168.10.1`, reçus par DHCP.

![Capture 24 (page 11)](images/capture-24.png)

`ping srv-web` avec le nom court répond depuis `192.168.10.20`.

![Capture 25 (page 11)](images/capture-25.png)

L’énoncé place le serveur DHCP en `192.168.10.5`. Comme Kea utilisait encore `192.168.10.1`, nous avons ajouté l’option `dhcp-server-identifier` avec la valeur `192.168.10.5`, validé et redémarré. Après un nouveau `ipconfig /renew`, le client affiche `DHCP Server : 192.168.10.5`.

Copie de sécurité, ajout de l’option `dhcp-server-identifier` à `192.168.10.5` avec un script Python, validation avec `kea-dhcp4 -t` et redémarrage de Kea.

![Capture 26 (page 12)](images/capture-26.png)

`ipconfig /all` après le renouvellement : `DHCP Server : 192.168.10.5`.

![Capture 27 (page 12)](images/capture-27.png)

## Étape 5 : Serveur secondaire ns2

Un serveur secondaire garde une copie de la zone, qu’il reçoit du serveur primaire. Si le primaire tombe, il continue de répondre. `allow-transfer` dit à `ns1` à qui il peut envoyer la zone, et `notify` prévient `ns2` à chaque modification de la zone.

### Relier les deux machines avec ZeroTier

Nous avons créé le réseau ZeroTier `groupe10-lab` et autorisé les deux machines : `ns1` (`10.31.147.223`) et `ns2` (`10.31.147.244`). Un `ping` dans les deux sens montre que le tunnel fonctionne (les adresses IP publiques sont masquées sur la première capture).

La page ZeroTier du réseau `groupe10-lab` : les deux machines (`10.31.147.223` et `10.31.147.244`) sont autorisées.

![Capture 28 (page 13)](images/capture-28.png)

Sur `ns2` : `zerotier-cli info` indique `ONLINE`, la carte ZeroTier a l’adresse `10.31.147.244`, et le ping vers `ns1` (`10.31.147.223`) répond 4 fois sur 4.

![Capture 29 (page 13)](images/capture-29.png)

Sur `ns1` : le ping vers `ns2` (`10.31.147.244`) répond 4 fois sur 4.

![Capture 30 (page 13)](images/capture-30.png)

### Configurer ns1 (le primaire)

Après une copie de sécurité des fichiers, nous avons autorisé le réseau ZeroTier dans la liste `lan` de `named.conf.options` et fait écouter `ns1` sur son adresse ZeroTier. Dans `named.conf.local`, les deux zones reçoivent `notify yes`, `allow-transfer` et `also-notify` vers `ns2` (`10.31.147.244`). Puis `named-checkconf` valide et BIND redémarre.

Copies de sécurité, puis deux `sed` : ajout de `10.31.147.0/24` à la liste `lan` et de `10.31.147.223` à `listen-on`. Le `grep` vérifie les deux changements.

![Capture 31 (page 14)](images/capture-31.png)

Deux `sed` ajoutent `notify yes`, `allow-transfer` et `also-notify` aux deux zones.

![Capture 32 (page 14)](images/capture-32.png)

`tail` de `named.conf.local` : les deux zones avec les trois lignes ajoutées.

![Capture 33 (page 14)](images/capture-33.png)

`named-checkconf` ne renvoie aucune erreur, puis BIND redémarre.

![Capture 34 (page 14)](images/capture-34.png)

### Configurer ns2 (le secondaire)

Sur Kali, BIND est installé et actif. Dans `named.conf.local`, nous avons sauvegardé le fichier, puis déclaré la zone `groupe10.lab` de type `secondary`, avec `ns1` comme source (`primaries { 10.31.147.223; }`). Après le redémarrage, le journal indique que la zone a été reçue (« transferred serial 2026121301 », « success »). Le message « notify to 192.168.10.11 failed : host unreachable » n’est pas gênant : dans la zone, `ns2` porte l’adresse `192.168.10.11`, qui n’existe pas du côté de Kali, alors que le transfert se fait bien par l’adresse ZeroTier.

Sur `ns2` : `systemctl status bind9` montre que le service BIND (`named`) est actif.

![Capture 35 (page 15)](images/capture-35.png)

Sur `ns2` : le contenu de `named.conf.local` avant modification (ses anciennes zones), la copie de sécurité `.bak`, `named-checkconf`, puis l’ouverture du fichier avec nano pour ajouter la zone.

![Capture 36 (page 15)](images/capture-36.png)

La zone secondaire ajoutée sur `ns2` : `type secondary`, fichier `/var/cache/bind/db.groupe10.lab` et `primaries { 10.31.147.223; }`.

![Capture 37 (page 15)](images/capture-37.png)

Redémarrage de BIND sur `ns2`. Le journal montre `transferred serial 2026121301` et « success » : la zone a été reçue de `10.31.147.223`. Les `notify` vers `192.168.10.11` échouent (cette adresse n’existe pas de ce côté).

![Capture 38 (page 16)](images/capture-38.png)

Le fichier de la zone reçue est dans `/var/cache/bind/db.groupe10.lab`. Il est enregistré en format binaire, donc illisible avec `cat`. Les numéros de série de `ns1` et de `ns2` sont identiques.

Sur `ns2` : `ls -l` montre le fichier de zone reçu, `cat` affiche son contenu binaire, puis `dig` donne le même SOA (serial `2026121301`) sur `ns1` (`10.31.147.223`) et sur `ns2` (`127.0.0.1`).

![Capture 39 (page 16)](images/capture-39.png)

`ns2` répond avec ses propres données, comme le montre le drapeau `aa` : SOA, NS, adresses de `ns1`, `ns2` et `srv-web`, alias `ssh` et `novnc`, enregistrements MX et TXT.

`dig @127.0.0.1 groupe10.lab SOA` : `ns2` répond avec le SOA de la zone (serial `2026121301`).

![Capture 40 (page 17)](images/capture-40.png)

`dig groupe10.lab NS` : les deux serveurs de noms, `ns1` et `ns2`, avec leurs adresses.

![Capture 41 (page 17)](images/capture-41.png)

`dig ns1.groupe10.lab A` : `192.168.10.10`.

![Capture 42 (page 17)](images/capture-42.png)

`dig ns2.groupe10.lab A` : `192.168.10.11`.

![Capture 43 (page 18)](images/capture-43.png)

`dig srv-web.groupe10.lab A` : `192.168.10.20`.

![Capture 44 (page 18)](images/capture-44.png)

`dig ssh.groupe10.lab CNAME` : alias de `srv-web.groupe10.lab.`

![Capture 45 (page 18)](images/capture-45.png)

`dig novnc.groupe10.lab CNAME` : alias de `srv-web.groupe10.lab.`

![Capture 46 (page 19)](images/capture-46.png)

`dig groupe10.lab MX` : `10 srv-web.groupe10.lab.`, avec l’adresse du serveur.

![Capture 47 (page 19)](images/capture-47.png)

`dig groupe10.lab TXT` : `"v=spf1 mx -all"`.

![Capture 48 (page 19)](images/capture-48.png)

Depuis `ns1`, on interroge aussi `ns2` par son adresse ZeroTier : les deux serveurs ont le même SOA, et `ns2` répond `192.168.10.20` pour `srv-web` et l’alias de `ssh` (réponse autoritative, avec `aa`). Le message « recursion requested but not available » est normal : un secondaire ne fait pas de cache.

`ns1` et `ns2` donnent le même SOA (serial `2026121301`), et `ns2` répond `192.168.10.20` pour `srv-web`. La dernière commande contient une faute de frappe (`sshgroupe10.lab`) : elle est refaite sur la capture suivante.

![Capture 49 (page 20)](images/capture-49.png)

`dig @10.31.147.244 ssh.groupe10.lab` : `ns2` répond avec l’alias et l’adresse, avec le drapeau `aa`.

![Capture 50 (page 20)](images/capture-50.png)

### Modifier la zone et vérifier la propagation

Sur `ns1`, nous avons augmenté le numéro de série de `2026121301` à `2026121302`, ajouté un enregistrement de test (`test.groupe10.lab` en `192.168.10.99`), vérifié le fichier avec `named-checkzone` (`OK`) et rechargé la zone avec `rndc reload`. `notify` prévient alors `ns2`. Peu après, les deux serveurs affichent le serial `2026121302`, et `ns2` répond `192.168.10.99` pour `test.groupe10.lab` : la modification s’est propagée.

Le serial passe de `2026121301` à `2026121302`, l’enregistrement `test` est ajouté à la zone, et `named-checkzone` répond `OK`.

![Capture 51 (page 20)](images/capture-51.png)

`rndc reload groupe10.lab` recharge la zone (« zone reload queued »).

![Capture 52 (page 20)](images/capture-52.png)

Les deux serveurs affichent le serial `2026121302`, et `ns2` répond `192.168.10.99` pour `test.groupe10.lab`.

![Capture 53 (page 21)](images/capture-53.png)

### Tenter un transfert de zone (AXFR)

Un AXFR demande toute la zone. Depuis le client Windows, la commande `ls -d groupe10.lab` dans `nslookup` est refusée (« Query refused ») : seul `ns2` a le droit de recevoir la zone. Depuis la machine de `ns2`, l’AXFR vers `ns1` est accepté : il renvoie les 13 enregistrements de la zone (en TCP). Un AXFR lancé sur `ns2` lui-même échoue (« Transfer failed »).

Dans `nslookup`, `server 192.168.10.10` puis `ls -d groupe10.lab` : le transfert est refusé (« Query refused »).

![Capture 54 (page 21)](images/capture-54.png)

Sur `ns2` : `dig @10.31.147.223 groupe10.lab AXFR`. `ns1` envoie toute la zone (13 enregistrements, en TCP) : ce transfert est autorisé.

![Capture 55 (page 21)](images/capture-55.png)

`dig @127.0.0.1 groupe10.lab AXFR` lancé sur `ns2` lui-même : « Transfer failed ».

![Capture 56 (page 22)](images/capture-56.png)

### Arrêter ns1

Nous avons arrêté `ns1` avec `systemctl stop named`. Pendant l’arrêt, `ns2` répond toujours `192.168.10.20` pour `srv-web` : la résolution continue grâce au secondaire. Puis `ns1` a été relancé : il est de nouveau `active (running)`.

`systemctl stop named` arrête `ns1`, puis deux `dig` vers `ns2` répondent `192.168.10.20`. `start` puis `status` montrent que `ns1` est de nouveau actif.

![Capture 57 (page 22)](images/capture-57.png)

## Étape 6 : Sécurisation

### Masquer la version de BIND

Par défaut, un client peut demander la version de BIND avec `dig version.bind chaos txt`. C’est utile à un attaquant, qui connaît ainsi les failles de cette version. Nous avons ajouté `version "none";` dans `named.conf.options`. La réponse passe de `"9.18.39-0ubuntu0.22.04.8-Ubuntu"` à `"none"`.

`dig version.bind` avant : la version de BIND s’affiche. Le `sed` ajoute `version "none";`, puis le même `dig` répond `"none"`.

![Capture 58 (page 23)](images/capture-58.png)

### Filtrer le port 53 (TCP et UDP)

Nous avons activé le pare-feu `ufw` avec la règle par défaut « autoriser le trafic entrant », pour ne pas couper SSH ni noVNC. Puis nous avons autorisé le port 53 depuis le réseau local (`192.168.10.0/24`), le réseau ZeroTier (`10.31.147.0/24`) et la machine elle-même (`127.0.0.1`), et refusé le port 53 pour tous les autres. Sans précision, une règle `ufw` s’applique au TCP et à l’UDP. L’ordre est important : les autorisations sont placées avant le refus.

Le pare-feu `ufw` était inactif. On garde « allow incoming » par défaut, on autorise le port 53 depuis `192.168.10.0/24`, `10.31.147.0/24` et `127.0.0.1`, on refuse le port 53 pour les autres, puis on active `ufw`.

![Capture 59 (page 23)](images/capture-59.png)

`ufw status verbose` : les règles du port 53, en IPv4 et en IPv6.

![Capture 60 (page 24)](images/capture-60.png)

Après le pare-feu, la résolution continue de fonctionner depuis le réseau local et depuis ZeroTier, et Kea est toujours actif.

Après le pare-feu, `dig` vers `ns1` en local et par l’adresse ZeroTier répond `192.168.10.20`, et Kea est toujours actif.

![Capture 61 (page 24)](images/capture-61.png)

### Protéger le transfert de zone avec une clé TSIG

Une clé TSIG est un secret partagé entre `ns1` et `ns2`. Une demande de transfert n’est acceptée que si elle est signée avec cette clé. Nous avons créé la clé `transfer-key` (algorithme `hmac-sha256`) dans `/etc/bind/transfer-key.key`, avec les droits `root:bind` et `640`, pour que seul BIND puisse la lire. Le secret est masqué dans la capture.

Les droits du fichier (`chown root:bind`, `chmod 640`), puis `cat` : la clé `transfer-key` en `hmac-sha256` (secret masqué).

![Capture 62 (page 24)](images/capture-62.png)

Dans `named.conf.local`, la clé est incluse (`include`) et, dans les deux zones, `allow-transfer` n’autorise plus une adresse IP mais la clé : `allow-transfer { key transfer-key; };`. Nous avons ensuite validé la configuration et redémarré BIND.

Le `sed` remplace l’adresse autorisée par `allow-transfer { key transfer-key; }`. Le `grep` montre l’`include` de la clé (ligne 1) et les deux `allow-transfer` (lignes 23 et 31).

![Capture 63 (page 25)](images/capture-63.png)

`named-checkconf` ne renvoie aucune erreur, BIND redémarre et reste `active (running)`.

![Capture 64 (page 25)](images/capture-64.png)

Un AXFR sans clé est maintenant refusé, même depuis `ns1` lui-même : `Transfer failed`.

`dig @10.31.147.223 groupe10.lab AXFR` sans clé : `Transfer failed.`

![Capture 65 (page 25)](images/capture-65.png)

### Analyser les journaux

Le journal de BIND (`journalctl -u named`) montre ce qui s’est passé. Les lignes « AXFR started: TSIG transfer-key » et « AXFR ended » correspondent à `ns2` (`10.31.147.244`), qui reçoit la zone en signant avec la clé : le transfert est accepté. La ligne « zone transfer … denied » vient de notre propre machine (`10.31.147.223`), qui a essayé sans clé : il est refusé. Une recherche sur le mot « transfer » fait aussi apparaître les anciens transferts de `ns2` avant la clé (autorisés par son adresse IP) et le refus de l’AXFR du client Windows (`192.168.10.100`).

`journalctl -u named` : les zones sont chargées, le transfert vers `10.31.147.244` est accepté avec la clé `transfer-key`, et celui de `10.31.147.223` sans clé est refusé (`denied`).

![Capture 66 (page 26)](images/capture-66.png)

L’historique des transferts. Avant la clé, `ns2` (`.244`) reçoit la zone par son adresse IP et le client `192.168.10.100` est refusé. Après la clé, les transferts de `ns2` sont signés `transfer-key`, et celui sans clé est refusé.

![Capture 67 (page 26)](images/capture-67.png)

## Conclusion

Nous avons mis en place un service DNS interne complet pour `groupe10.lab` : un cache récursif limité au réseau local, une zone directe et une zone inverse, la distribution du DNS et du domaine par Kea, un serveur secondaire qui reprend le service quand le primaire s’arrête, puis la sécurisation (version masquée, port 53 filtré, transfert de zone protégé par une clé TSIG). Les administrateurs peuvent maintenant se connecter par des noms comme `ssh.groupe10.lab` et `novnc.groupe10.lab` au lieu d’adresses IP. Pour relier `ns2` à `ns1` sur deux ordinateurs, nous avons utilisé un réseau ZeroTier, ce qui explique les tests faits avec les adresses `10.31.147.x`.
