**Université Cheikh Anta Diop de Dakar**

![](images/image1.png)

**École Supérieure Polytechnique**

**Département Génie Informatique**

**Année universitaire : 2026 – 2027**

**Services Réseaux Avances**

# Rapport TP Mise en place du protocole SSH

**Étudiantes : Khadidiatou Samba et Khadidjatou Thiam**

**Professeur : Dr Keba Gueye**

## Environnement utilisé

- Serveur : machine virtuelle Ubuntu 22.04. @IP 192.168.1.13.

- Client : ordinateur sous Windows. @IP 192.168.1.6

- Les deux machines sont sur le même réseau et se voient entre elles.

## Étape 1 : Installation du serveur SSH

**Installer et démarrer le serveur SSH sur la machine Linux.**

Sur le serveur Ubuntu, nous avons installé le paquet *openssh-server* avec les commandes *sudo apt update && sudo apt install openssh-server*. Ensuite, nous l’avons activé au démarrage avec *sudo systemctl enable ssh* et lancé avec *sudo systemctl start ssh*. Nous avons vérifié qu’il fonctionne avec *systemctl status ssh* : le service est bien actif (running).

![](images/image2.jpeg)

**Vérifier que le port 22 est ouvert.**

SSH écoute sur le port 22. Nous avons vérifié avec *netstat -anp \| grep -w 22* apres avoir installe le paquet : on voit la ligne LISTEN, ce qui veut dire que le serveur attend les connexions.

![](images/image3.jpeg)

## Étape 2 : Connexion SSH depuis le client

**Se connecter au serveur depuis Windows.**

Avant de nous connecter, nous avons fait un ping du client vers le serveur avec la commande *ping* et du serveur vers le client. Les deux répondent, donc le réseau fonctionne entre les deux machines.

![](images/image4.png) ![](images/image5.png)

Nous nous sommes ensuite connectées avec la commande *ssh <nicababe@192.168.1.13>*. La première fois, SSH demande de confirmer le serveur : nous avons répondu yes. Puis nous avons tapé le mot de passe. Quand le message de bienvenue d’Ubuntu s’affiche, nous sommes connectées au serveur.

![](images/image6.png)

## Étape 3 : Configuration des clés SSH

Une paire de clés est composée de deux fichiers. La clé privée reste secrète sur la machine du client. La clé publique est donnée au serveur. Au moment de la connexion, le serveur vérifie que le client possède la clé privée qui correspond, ce qui remplace le mot de passe.

**Vérifier la présence des clés sur le serveur.**

Sur le serveur, dans le dossier *~/.ssh*, la commande *ls* affiche les fichiers *id_rsa* (clé privée) et *id_rsa.pub* (clé publique), ainsi que *authorized_keys* et *known_hosts*. Avec *cat id_rsa.*pub, nous avons affiché le contenu de la clé publique.

![](images/image7.png) ![](images/image8.png)

**Générer la paire de clés du client.**

Sur Windows, nous avons créé notre paire de clés avec *ssh-keygen -t rsa*. Nous avons ensuite affiché la clé publique avec *type C:\Users\lenovo\\ssh\id_rsa.pub.*

![](images/image9.png)

![](images/image10.png)

**Envoyer la clé publique au serveur.**

Nous avons utilisé la commande *type C:\Users\lenovo\\ssh\id_rsa.pub \| ssh nicababe@192.168.1.13 "cat \>\> ~/.ssh/authorized_keys"*. Elle lit la clé publique et l’ajoute à la fin du fichier authorized_keys du serveur, qui est la liste des clés autorisées à se connecter. Le mot de passe est demandé une dernière fois pour cette opération.

![](images/image11.jpeg)

**Tester la connexion sans mot de passe.**

Nous avons relancé ssh nicababe@192.168.1.13. Cette fois, aucun mot de passe n’est demandé et nous arrivons directement sur le serveur. La configuration des clés fonctionne.

![](images/image12.jpeg)

## Étape 4 : Tunnel SSH en ligne de commande

Un tunnel SSH permet de faire passer un autre service (web, base de données…) à l’intérieur d’une connexion SSH. Les données sont ainsi chiffrées, et seul le port 22 de SSH est utilisé. Dans la commande -L port_local:adresse:port_distant, un port de Windows est relié au port du service sur le serveur.

**Tunnel vers le serveur web.**

Sur Ubuntu, nous avons installé Apache avec sudo apt install apache2. Il démarre sur le port 80. Sur Windows, nous avons ouvert le tunnel avec ssh -L 1024:127.0.0.1:80 nicababe@192.168.1.13 et laissé cette fenêtre ouverte. Dans le navigateur de Windows, nous avons ouvert http://127.0.0.1:1024 : la page « Apache2 Default Page – It works! » s’affiche. Elle vient bien du serveur Ubuntu : le port 1024 de Windows est relié au port 80 du serveur à travers SSH.

![](images/image13.png)

![](images/image14.jpeg)

**Tunnel vers la base de données.**

Sur Ubuntu, nous avons installé MariaDB avec sudo apt install mariadb-server. Nous l’avons ouvert avec sudo mysql, puis nous avons créé une base et un utilisateur :

- CREATE DATABASE tp_ssh;

- CREATE USER 'Khadija'@'localhost' IDENTIFIED BY '\*\*\*\*\*\*\*\*';

- GRANT ALL PRIVILEGES ON tp_ssh.\* TO 'Khadija'@'localhost';

- FLUSH PRIVILEGES;

![](images/image15.png)

![](images/image16.png)

Sur Windows, nous avons ouvert un deuxième tunnel avec ssh -L 3307:127.0.0.1:3306 nicababe@192.168.1.13. Le port local 3307 a été choisi pour ne pas utiliser le 3306, où le MySQL de Windows peut déjà tourner. Dans une nouvelle fenêtre, nous nous sommes connectées avec "C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -h 127.0.0.1 -P 3307 -u Khadija -p. La ligne Server version indique MariaDB sur Ubuntu 22.04 : nous parlons bien à la base du serveur, à travers le tunnel.

![](images/image17.png)Nous avons ensuite tapé SHOW DATABASES; : la base tp_ssh apparaît dans la liste.

![](images/image18.png)

Pour finir, nous avons créé une petite table et vérifié son contenu : USE tp_ssh;, CREATE TABLE etudiants (id INT, nom VARCHAR(50));, INSERT INTO etudiants VALUES (1, 'Khadija'); puis SELECT \* FROM etudiants;. La ligne ajoutée est bien enregistrée dans la base du serveur.

![](images/image19.png)

## Conclusion

Ce TP nous a permis de mettre en place SSH de bout en bout : installation du serveur, connexion depuis un client, authentification par clés sans mot de passe, et utilisation de tunnels pour faire passer un site web et une base de données dans une connexion chiffrée.
