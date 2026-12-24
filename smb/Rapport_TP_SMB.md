<div align="center">

**Université Cheikh Anta Diop de Dakar**

<img src="images/logo.png" alt="Logo UCAD" width="150">

**École Supérieure Polytechnique**<br>
**Département Génie Informatique**<br>
**Année universitaire : 2026 – 2027**

**Services Réseaux Avancés**

# Rapport TP : Mise en place du protocole SMB

**Étudiante :** Khadidiatou Samba<br>
**Professeur :** Dr Keba Gueye

</div>

---

## Environnement utilisé

- Machine Windows (nom : KhadijaSamba), @IP 192.168.1.6.
- Machine virtuelle Ubuntu 22.04 (nom : lilounica), @IP 192.168.1.11.
- Les deux machines sont sur le même réseau et se voient entre elles.

Le TP se fait dans les deux sens. D’abord Windows partage un dossier et Linux y accède. Ensuite Linux partage un dossier avec Samba et Windows y accède.

## Notions de base

**SMB** (Server Message Block) est un protocole qui permet de partager des fichiers, des disques et des imprimantes sur un réseau. **CIFS** est le nom de son ancienne version 1. **Samba** est le logiciel libre qui permet à Linux de parler SMB.

- **Port :** SMB utilise aujourd’hui le port 445 (TCP). Les ports 137 à 139 servaient aux anciennes versions (NetBIOS).
- **Versions :** SMB1 est dangereux et ne doit plus être utilisé. On utilise SMB2 ou SMB3.
- **Profil réseau privé :** la machine est visible sur le réseau et le partage est possible.
- **Profil réseau public :** la machine est invisible et la sécurité est renforcée.
- **Profil domaine :** le réseau est géré par un serveur d’entreprise (annuaire).

## Partie 1 : Windows partage, Linux accède

### Étape 1 : Préparer Windows

#### Passer le réseau en profil privé.

Nous vérifions le profil réseau avec `Get-NetConnectionProfile`. Il était **Public**, ce qui bloque le partage. Nous l’avons passé en **Private** avec `Set-NetConnectionProfile`.

![Capture 1](images/capture01.png)

Nous avons ensuite autorisé le partage de fichiers dans le pare-feu, seulement pour le profil privé.

![Capture 13](images/capture13.png)

#### Vérifier le service et le protocole.

Le service `LanmanServer` (service Serveur) est bien démarré (Running) et il écoute sur le port 445.

![Capture 2](images/capture02.png)

Nous avons vérifié que SMB1 est désactivé (`False`) et que SMB2/SMB3 est activé (`True`).

![Capture 3](images/capture03.png)

### Étape 2 : Créer le dossier partagé

Nous avons créé le dossier `C:\Partages\Projets` avec `New-Item`, puis nous l’avons partagé sous le nom **Projets** avec `New-SmbShare`.

![Capture 4](images/capture04.png)

`Get-SmbShare` affiche les partages. On voit Projets, à côté des partages cachés de Windows (`ADMIN`Get-SmbShare` affiche les partages. On voit Projets, à côté des partages cachés de Windows , `C`Get-SmbShare` affiche les partages. On voit Projets, à côté des partages cachés de Windows , `IPC`Get-SmbShare` affiche les partages. On voit Projets, à côté des partages cachés de Windows ).

![Capture 5](images/capture05.png)

Au début, seul notre compte administrateur (`lenovo`) a accès au partage.

![Capture 6](images/capture06.png)

### Étape 3 : Créer le groupe et les utilisateurs

Nous avons créé le groupe `GRP_Etudiants`. Il est plus simple de donner les droits à un groupe qu’à chaque personne.

![Capture 7](images/capture07.png)

Nous avons créé l’utilisateur `kali` avec le mot de passe écrit dans la commande (masqué ici). Cette méthode sert à la démonstration mais elle n’est pas sûre.

![Capture 8](images/capture08.png)

Nous avons créé l’utilisateur `khadija` avec `Read-Host -AsSecureString` : le mot de passe est caché pendant la saisie. C’est la méthode recommandée.

![Capture 9](images/capture09.png)

Nous avons ajouté les deux utilisateurs au groupe avec `Add-LocalGroupMember`.

![Capture 10](images/capture10.png)

La commande `net user kali` confirme que le compte est actif et membre de `GRP_Etudiants`.

![Capture 11](images/capture11.png)

### Étape 4 : Donner les permissions

Il y a deux niveaux de droits : les droits de **partage** (accès par le réseau) et les droits **NTFS** (sur le disque). C’est le droit le plus restrictif qui s’applique.

Nous avons donné au groupe le droit de partage **Change** (modifier) avec `Grant-SmbShareAccess`.

![Capture 12](images/capture12.png)

Puis nous avons ajouté le droit NTFS **Modify** avec `icacls`. `(OI)(CI)` veut dire que les fichiers et sous-dossiers héritent de ce droit.

![Capture 22](images/capture22.png)

`Get-Acl` confirme le droit du groupe. On remarque que les « Utilisateurs authentifiés » avaient déjà le droit de modifier, hérité du dossier parent.

![Capture 23](images/capture23.png)

### Étape 5 : Accéder au partage depuis Linux

#### Préparer le client.

Sur Ubuntu, `ip a` donne l’adresse de la machine : 192.168.1.11.

![Capture 14](images/capture14.png)

Nous avons installé les outils clients : `cifs-utils`, `smbclient`, `netcat-openbsd` et `nmap`.

![Capture 15](images/capture15.png)

Le `ping` vers Windows répond sans perte : le réseau fonctionne.

![Capture 16](images/capture16.png)

Avec `nc -zv 192.168.1.6 445`, nous vérifions que le port 445 de Windows est ouvert.

![Capture 17](images/capture17.png)

#### Se connecter avec smbclient.

`smbclient -L` affiche la liste des partages de Windows. On retrouve Projets.

![Capture 18](images/capture18.png)

Nous nous connectons au partage en SMB3 avec l’utilisateur `kali`. Le dossier est vide.

![Capture 19](images/capture19.png)

Nous créons le fichier `glsi.txt` et nous l’envoyons avec `put`.

![Capture 20](images/capture20.png)

Sur Windows, le fichier est bien arrivé et `Get-Content` affiche son contenu.

![Capture 21](images/capture21.png)

### Étape 6 : Monter le partage sur Linux

Monter un partage permet de l’utiliser comme un dossier normal. Nous créons le point de montage `/mnt/partage_win` et un fichier d’identifiants que seul root peut lire (`chmod 600`).

![Capture 25](images/capture25.png)

Ce fichier contient le nom d’utilisateur, le mot de passe et le nom de la machine Windows. Le mot de passe n’apparaît ainsi pas dans la commande.

![Capture 24](images/capture24.png)

Nous montons le partage avec `mount -t cifs` en version 3.1.1. Les commandes `mount`, `df` et `ls` confirment le montage.

![Capture 26](images/capture26.png)

Nous copions `rapport.txt` dans le dossier monté, puis nous y ajoutons une ligne.

![Capture 27](images/capture27.png)

Sur Windows, `Get-SmbSession` montre la connexion de Linux (192.168.1.11, utilisateur `kali`, SMB 3.1.1). Le fichier contient bien les deux lignes.

![Capture 28](images/capture28.png)

## Partie 2 : Linux partage avec Samba, Windows accède

### Étape 7 : Installer Samba

Nous installons Samba avec `sudo apt install samba`. Il était déjà à la dernière version disponible.

![Capture 29](images/capture29.png)

`smbd -V` donne la version : 4.15.13.

![Capture 30](images/capture30.png)

Le service `smbd` est actif (running).

![Capture 31](images/capture31.png)

`ss -tlnp` montre que Samba écoute sur les ports 445 et 139.

![Capture 32](images/capture32.png)

### Étape 8 : Créer l’utilisateur et le dossier

Nous créons le groupe `glsi` et l’utilisateur `khadijal`, sans dossier personnel ni accès au terminal. Le nom `khadija` existait déjà sur la machine.

![Capture 33](images/capture33.png)

Samba a sa propre base de mots de passe : `smbpasswd -a` y ajoute l’utilisateur.

![Capture 34](images/capture34.png)

Nous créons le dossier `/srv/samba/partage` avec les droits `2770`. Le propriétaire et le groupe ont tous les droits, les autres aucun. Le `2` fait que les nouveaux fichiers prennent le groupe `glsi`.

![Capture 35](images/capture35.png)

### Étape 9 : Configurer Samba

La configuration se trouve dans `/etc/samba/smb.conf`. La partie `[global]` règle le serveur : pas d’invité et SMB 2.10 au minimum. La partie `[partage]` réserve le dossier au groupe `glsi`.

![Capture 36](images/capture36.png)

Nous gardons une copie de l’ancien fichier, puis `testparm` vérifie que la nouvelle configuration est correcte (`Loaded services file OK`).

![Capture 37](images/capture37.png)

### Étape 10 : Tester le partage

#### Depuis Linux.

`smbclient -L //localhost` affiche bien le partage.

![Capture 38](images/capture38.png)

Nous déposons le fichier `test-linux.txt` dans le partage.

![Capture 39](images/capture39.png)

#### Depuis Windows.

Nous connectons le partage comme lecteur `S:` avec `net use`, puis nous créons `depuis-windows.txt`. La connexion utilise SMB 3.1.1, sans signature ni chiffrement d’après Windows.

![Capture 40](images/capture40.png)

`smbstatus` montre sur le serveur la connexion de Windows (192.168.1.6, SMB3_11).

![Capture 41](images/capture41.png)

Enfin, les deux fichiers appartiennent à l’utilisateur `khadijal` et au groupe `glsi`.

![Capture 42](images/capture42.png)

## Réponses aux questions du TP

#### Q1. Pourquoi un même poste peut-il être client et serveur SMB ?

Les deux rôles sont assurés par des programmes différents. Sous Windows : le service Serveur (`LanmanServer`) partage et le service Station de travail (`LanmanWorkstation`) accède. Sous Linux : `smbd` partage, `smbclient` et `mount.cifs` accèdent.

#### Q2. Que montre Get-SmbShareAccess ? À quoi sert AccessBased ?

La commande montre qui a accès au partage et avec quel droit. Avec `AccessBased`, chaque utilisateur ne voit que les fichiers et dossiers auxquels il a accès.

#### Q3. L’écriture est refusée malgré le droit « Modifier » sur le partage. Pourquoi ?

Le second niveau, la permission NTFS, ne donne pas le droit d’écrire.

#### Q4. Pourquoi depuis-windows.txt appartient-il au groupe glsi ?

À cause de `force group = glsi` et du bit setgid. Sans eux, le fichier prendrait le groupe principal de l’utilisateur, et un autre membre de `glsi` ne pourrait pas le modifier.

## Conclusion

Ce TP nous a permis de partager des fichiers entre Windows et Linux dans les deux sens. Nous avons sécurisé les accès : SMB1 désactivé côté Windows, droits donnés à des groupes et identifiants protégés. La signature obligatoire et le chiffrement restent des améliorations possibles.
