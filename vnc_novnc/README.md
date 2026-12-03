**Université Cheikh Anta Diop de Dakar**

![](images/image1.png)

**École Supérieure Polytechnique**

**Département Génie Informatique**

**Année universitaire : 2026 – 2027**

**Services Réseaux Avances**

# Rapport TP Mise en place du protocole VNC et noVNC

**Étudiantes : Khadidiatou Samba**

**Professeur : Dr Keba Gueye**

# Environnement et principe de fonctionnement

## Machines et logiciels

- **VM Ubuntu :** première cible VNC (tightvncserver et XFCE), puis client Remmina et passerelle noVNC/websockify.

- **PC hôte Windows 11 Pro (192.168.1.9) :** serveur TightVNC final, écoute sur le port TCP 5900.

- **Clients :** Remmina (protocole VNC) et navigateur Firefox avec noVNC.

## Le protocole VNC et le protocole RFB

VNC repose sur le protocole RFB (Remote Frame Buffer). Contrairement à RDP, qui envoie des ordres graphiques, VNC capture l’image de l’écran du serveur (le framebuffer) sous forme de rectangles de pixels et l’envoie au client, qui renvoie en retour les clics et les frappes clavier.

**Règle des ports :** port TCP = 5900 + numéro d’écran. L’écran :0 correspond au port 5900, :1 au port 5901 et :2 au port 5902.

## Architecture de noVNC

Un navigateur ne sait pas dialoguer en TCP brut avec un serveur VNC : il ne parle que HTTP et WebSocket. noVNC combine donc deux composants. noVNC lui-même est un client VNC écrit en HTML5 et JavaScript, qui dessine l’écran distant dans un élément canvas. websockify est une passerelle qui écoute sur le port 6080, sert les pages de noVNC et traduit en temps réel les paquets WebSocket du navigateur en trafic TCP/RFB vers le serveur VNC.

# Partie 1 : Installation et configuration du serveur VNC

## Installation sous Ubuntu

J’ai installé le serveur VNC et l’environnement léger XFCE. Le bureau par défaut d’Ubuntu (GNOME) est lourd et entre souvent en conflit avec VNC ; XFCE est rapide et compatible.

![Installation de tightvncserver, xfce4 et xfce4-goodies](images/image2.png "Installation de tightvncserver, xfce4 et xfce4-goodies")

## Initialisation du serveur

Le premier lancement de la commande vncserver demande de définir le mot de passe d’accès (avec une proposition de mot de passe en lecture seule, refusée ici), puis crée le dossier caché ~/.vnc contenant le mot de passe chiffré et le script de démarrage xstartup. L’écran :1 étant déjà occupé par la session locale (fichier verrou /tmp/.X1-lock), le serveur a démarré sur l’écran :2, soit le port TCP 5902.

![Initialisation de vncserver : mot de passe et bureau virtuel :2](images/image3.png "Initialisation de vncserver : mot de passe et bureau virtuel :2")

## Configuration du fichier xstartup

J’ai sauvegardé l’ancien xstartup sous le nom xstartup.bak avec la commande mv, puis créé un nouveau fichier avec nano. Il contient trois lignes : l’interpréteur Bash, le chargement des paramètres graphiques de base avec xrdb, et le lancement de XFCE en arrière-plan avec startxfce4.

![Sauvegarde de l’ancien xstartup et ouverture de nano](images/image4.png "Sauvegarde de l’ancien xstartup et ouverture de nano")

![Contenu du fichier xstartup](images/image5.png "Contenu du fichier xstartup")

Le script doit aussi être rendu exécutable avec chmod +x ~/.vnc/xstartup.

## Difficulté rencontrée et changement de serveur

Sur cette version récente d’Ubuntu, tightvncserver a produit un affichage gris et vide malgré une connexion réseau réussie, à cause de conflits avec le gestionnaire de session (D-Bus, SESSION_MANAGER). Pour obtenir un partage d’écran complet et fluide, j’ai déployé TightVNC Server sur ma machine hôte Windows 11 Pro (192.168.1.9).

## Installation de TightVNC Server sous Windows

À l’installation, j’ai enregistré TightVNC comme service système Windows, pour qu’il écoute en permanence sur le port TCP 5900, avec ouverture automatique des règles du pare-feu Windows Defender. J’ai activé les mots de passe compatibles VNC classiques (Legacy VNC Compatible Passwords), limités à 8 caractères, afin que les clients standards comme Remmina et noVNC puissent s’authentifier. Les mots de passe sécurisés, plus robustes, ne sont pas pris en charge par tous les clients.

![Configuration des mots de passe TightVNC (sécurisés et compatibles VNC)](images/image6.png "Configuration des mots de passe TightVNC (sécurisés et compatibles VNC)")

# Partie 2 : Connexion depuis une machine cliente

Depuis Ubuntu, j’ai ouvert Remmina en choisissant le protocole VNC et saisi l’adresse du serveur avec son port, 192.168.1.9:5900.

![Remmina : protocole VNC et adresse 192.168.1.9:5900](images/image7.png "Remmina : protocole VNC et adresse 192.168.1.9:5900")

*Figure 6 : Remmina : protocole VNC et adresse 192.168.1.9:5900*

Remmina a ensuite demandé le mot de passe VNC.

![Saisie du mot de passe VNC dans Remmina](images/image8.png "Saisie du mot de passe VNC dans Remmina")

Le bureau complet de Windows s’est affiché en temps réel dans Remmina. On voit la fenêtre VirtualBox de la VM Ubuntu se répéter à l’infini, car le client était lui-même visible sur le bureau partagé. Contrairement à RDP, qui verrouille la session locale, VNC réalise un partage d’écran simultané : l’écran physique et le client montrent le même bureau en même temps.

![Bureau Windows partagé et affiché dans Remmina (effet miroir)](images/image9.png "Bureau Windows partagé et affiché dans Remmina (effet miroir)")

# Partie 3 : Sécurisation de la connexion VNC

Le trafic VNC de base n’est pas chiffré : seule l’authentification est protégée, les données échangées ensuite peuvent être interceptées. Le TP recommande d’encapsuler VNC dans un tunnel SSH, avec une commande de la forme suivante, exécutée sur le client : *ssh -L 5901:localhost:5901 user@ip_du_serveur*

Cette commande redirige le port local 5901 vers le serveur à travers SSH, qui chiffre le trafic. Le client VNC se connecte alors à localhost:5901 au lieu de l’adresse du serveur. Pour noVNC, le tunnel redirige le port 6080 (ssh -L 6080:localhost:6080) et on ouvre http://localhost:6080/vnc.html. Dans ma manipulation, je n’ai pas mis en place ce tunnel : j’ai travaillé en réseau local de test, et je mesure donc la limite de cette configuration, détaillée en section 8.

# noVNC : accès depuis un navigateur web

## Installation

Sur Ubuntu, j’ai installé le client noVNC et la passerelle websockify :

![Installation de novnc et websockify](images/image10.png "Installation de novnc et websockify")

## Lancement de la passerelle

J’ai démarré websockify avec la commande suivante :

![Commande websockify](images/image11.png "Commande websockify")

Le terminal reste occupé et affiche les paramètres du serveur WebSocket : écoute sur le port 6080, racine web /usr/share/novnc, et redirection du port 6080 vers 192.168.1.9:5900. Ce terminal doit rester ouvert tant que la passerelle est utilisée. On remarque aussi la mention « No SSL/TLS support », qui indique que la connexion n’est pas chiffrée.

![Paramètres du serveur WebSocket (6080 vers 192.168.1.9:5900)](images/image12.png "Paramètres du serveur WebSocket (6080 vers 192.168.1.9:5900)")

## Test dans le navigateur

Dans Firefox sur Ubuntu, j’ai ouvert http://127.0.0.1:6080/vnc.html, cliqué sur Connect et saisi le mot de passe VNC. J’ai pris le contrôle graphique complet de la machine distante depuis un simple onglet, sans aucun logiciel client dédié.

![noVNC dans Firefox : bureau distant affiché dans le navigateur](images/image13.png "noVNC dans Firefox : bureau distant affiché dans le navigateur")

# Conclusion

Ce TP m’a permis de comprendre l’architecture de VNC (protocole RFB, ports 5900 + N) et de mettre en place un accès distant complet, d’abord avec un client lourd, puis depuis un navigateur grâce à noVNC et websockify (port 6080). Je retiens que VNC partage l’écran en temps réel alors que RDP verrouille la session locale, et que le trafic VNC et noVNC de base n’est pas chiffré : en production, il faut l’encapsuler dans un tunnel SSH ou configurer des certificats SSL/TLS.
