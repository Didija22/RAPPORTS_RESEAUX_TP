**Université Cheikh Anta Diop de Dakar**

![](images/image1.png)

**École Supérieure Polytechnique**

**Département Génie Informatique**

**Année universitaire : 2026 – 2027**

**Services Réseaux Avances**

# Rapport TP : Configuration et Utilisation de Remote Desktop Protocol (RDP)

**Étudiantes : Khadidiatou Samba**

**Professeur : Dr Keba Gueye**

# Environnement et principe de fonctionnement

## Matériel et logiciels utilisés

- **PC hôte Windows 11 Pro (KhadijaSamba) :** serveur RDP, adresse IP 192.168.1.9, Bureau à distance et VirtualBox.

- **VM Ubuntu :** client RDP (Parties 1 et 3), avec Remmina et remmina-plugin-rdp.

- **VM Ubuntu sous VirtualBox :** serveur VRDP (Partie 4), accessible via l’hôte sur le port 3390.

- **Windows (hôte) :** client RDP (Partie 4), avec Connexion Bureau à distance (mstsc).

## Principe

Une connexion RDP met en jeu un client (le poste de l’utilisateur) et un serveur (la machine distante), reliés par le réseau local ou un VPN. Le client ouvre une connexion TCP vers le port 3389 du serveur, les deux s’authentifient et chiffrent l’échange, puis le bureau complet du serveur s’affiche dans une fenêtre sur le client.

**Prérequis :** une édition Windows Pro, Enterprise ou Education pour le serveur (l’édition Famille ne peut pas héberger de serveur RDP), un client Windows ou Linux, et un accès administrateur sur le serveur.

# Partie 1 : Activation du Bureau à distance sur le serveur Windows

## Vérification de l’édition de Windows

J’ai d’abord vérifié l’édition installée dans Paramètres \> Système \> Informations système : il s’agit de Windows 11 Pro, qui supporte le rôle de serveur RDP.

![](images/image2.png)

## Activation du Bureau à distance

Dans Paramètres \> Système \> Bureau à distance, j’ai basculé l’option Bureau à distance sur « On ». Windows démarre alors l’écoute sur le port 3389 et ajoute les règles correspondantes au pare-feu. La page affiche aussi le nom de la machine, KhadijaSamba, utilisable pour se connecter.

![Activation du Bureau à distance (Settings \> System \> Remote Desktop)](images/image3.png "Activation du Bureau à distance (Settings > System > Remote Desktop)")

## Relevé de l’adresse IP

Avec la commande ipconfig dans l’invite de commandes, j’ai relevé l’adresse IPv4 du serveur : **192.168.1.9**. Elle sert d’adresse cible pour les clients.

## Configuration de l’accès des utilisateurs

Par défaut, seuls les administrateurs peuvent se connecter en RDP. Lors de mes premiers essais avec mon compte Microsoft, l’authentification a été bloquée à cause de Windows Hello (code PIN), qui n’est pas utilisable comme mot de passe en RDP. J’ai donc créé un compte local dédié, tp_rdp, depuis une invite de commandes lancée en administrateur, puis je l’ai ajouté au groupe « Utilisateurs du Bureau à distance » :

![Création du compte local tp_rdp](images/image4.png "Création du compte local tp_rdp")![Ajout de tp_rdp au groupe Utilisateurs du Bureau à distance](images/image5.png "Ajout de tp_rdp au groupe Utilisateurs du Bureau à distance")

## Vérification du pare-feu

L’activation du Bureau à distance a automatiquement ouvert les règles du pare-feu Windows Defender pour le port 3389 en TCP et UDP. Sans ces règles, le client n’aurait pas pu atteindre le serveur.

# Partie 2 : Connexion depuis un client Windows

Le client Windows s’utilise avec l’outil « Connexion Bureau à distance », lancé par Win + R puis la commande mstsc. On saisit l’adresse IP ou le nom de la machine dans le champ Ordinateur, puis on clique sur Connexion et on fournit les identifiants d’un compte autorisé. Le bouton « Afficher les options » donne accès à l’affichage (résolution, profondeur de couleur), aux ressources locales (son, presse-papiers, lecteurs) et à l’expérience (qualité selon la bande passante).

Dans mon montage, le serveur Windows étant ma propre machine, j’ai réalisé le test avec mstsc sur la cible VirtualBox : le client Windows s’y connecte et affiche le bureau distant.

# Partie 3 : Connexion depuis un client Linux (Remmina)

## Installation du client

Sous Ubuntu, j’ai installé Remmina, client graphique multi-protocoles, avec son extension RDP :

*sudo apt update*

*sudo apt install remmina remmina-plugin-rdp -y*

## Configuration de la connexion

Dans Remmina, j’ai choisi le protocole RDP dans le menu en haut à gauche, puis saisi l’adresse du serveur Windows, 192.168.1.9, dans la barre de connexion.

![Remmina : protocole RDP et adresse du serveur 192.168.1.9](images/image6.png "Remmina : protocole RDP et adresse du serveur 192.168.1.9")

## Authentification et chiffrement

Remmina m’a présenté le certificat auto-signé du serveur (sujet CN = KhadijaSamba) avec son empreinte numérique, et m’a demandé de l’accepter. Cette étape fait partie du chiffrement TLS de la session : l’empreinte permet de vérifier qu’on parle bien au bon serveur. Après acceptation, j’ai saisi les identifiants du compte tp_rdp.

![Demande d’acceptation du certificat TLS](images/image7.png "Demande d’acceptation du certificat TLS")

## Ouverture de la session

Windows m’a ensuite prévenue qu’un autre utilisateur était déjà connecté sur la machine physique et que, si je continuais, il serait déconnecté. En validant, la session locale de Windows s’est verrouillée et mon bureau Windows 11 Pro s’est affiché dans la fenêtre Remmina. Cela illustre qu’en RDP une machine Windows poste de travail n’autorise qu’une seule session interactive à la fois. J’ai pu le contrôler à la souris et au clavier.

![Avertissement : un autre utilisateur est connecté](images/image8.png "Avertissement : un autre utilisateur est connecté")

![Bureau Windows 11 affiché dans Remmina sous Ubuntu](images/image9.png "Bureau Windows 11 affiché dans Remmina sous Ubuntu")

# Partie 4 : Activation du serveur RDP dans VirtualBox (VRDP)

## Configuration de la machine virtuelle

VirtualBox embarque un serveur RDP, le VRDP, qui diffuse l’écran d’une machine virtuelle sans rien installer dans le système invité. Après avoir éteint la VM Ubuntu (réglage impossible à chaud), j’ai ouvert Configuration \> Affichage \> Bureau à distance et coché « Activer le serveur » avec les paramètres suivants :

- **Port du serveur : 3390.** Le port standard 3389 est déjà occupé par le Bureau à distance de Windows ; deux services ne peuvent pas écouter sur le même port.

- **Méthode de sécurité : TLS** pour chiffrer la connexion.

- **Méthode d’authentification : Aucune** (valeur Null), acceptable pour un test en réseau local mais à proscrire ailleurs (voir section 7).

![Paramètres du serveur VRDP dans VirtualBox](images/image10.png "Paramètres du serveur VRDP dans VirtualBox")

## Test avec le client Windows (mstsc)

Après avoir démarré la VM, j’ai lancé mstsc et saisi **192.168.1.9:3390** dans le champ Ordinateur. Le suffixe :3390 indique à Windows de contacter VirtualBox et non son propre service RDP.

![Connexion mstsc vers 192.168.1.9:3390](images/image11.png "Connexion mstsc vers 192.168.1.9:3390")

Le bureau complet d’Ubuntu s’est immédiatement affiché dans la fenêtre Windows, ce qui confirme que l’hyperviseur diffuse bien l’affichage de la VM à distance.

![Bureau Ubuntu affiché dans la Connexion Bureau à distance de Windows](images/image12.png "Bureau Ubuntu affiché dans la Connexion Bureau à distance de Windows")

# Conclusion

Ce TP m’a permis de mettre en place RDP dans les deux sens : ouvrir Windows depuis Ubuntu avec Remmina, puis ouvrir une VM Ubuntu depuis Windows avec mstsc grâce au VRDP de VirtualBox. J’en retiens qu’une connexion à distance repose toujours sur un serveur et un client, que le port (3389 par défaut) doit être libre et autorisé par le pare-feu, et que l’authentification et le chiffrement conditionnent la sécurité de l’accès. L’ensemble a fonctionné après résolution des difficultés liées au compte utilisateur et au conflit de port.
