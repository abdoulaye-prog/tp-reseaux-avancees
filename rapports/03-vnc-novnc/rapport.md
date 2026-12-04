# Configuration et utilisation de VNC et noVNC

> TigerVNC, tunnel SSH, Websockify et accès depuis un navigateur.

## **TP : Configuration et Utilisation de VNC et NoVNC**

# Pré-requis

- Machine serveur : une VM Debian (adresse IP 192.168.1.124) avec un environnement de bureau (GNOME) et un accès administrateur (sudo).
- Machine cliente : un PC Windows, sur le même réseau que la VM (VM en mode « accès par pont » dans VirtualBox).
- Un client VNC sur la machine cliente (TigerVNC Viewer) et un navigateur web pour noVNC.

## Adresse IP de la VM, relevée avec la commande suivante (ligneinetde l’interfaceenp0s3) :

`ip a`

![Illustration](images/figure-01.png)

# Partie 1 : Installation et Configuration du Serveur VNC

## 1. Mise à jour de la machine

`sudo apt update && sudo apt upgrade -y`

Cette commande met à jour la liste des paquets et installe les mises à jour disponibles.

![Illustration](images/figure-02.png)

## 2. Installation du serveur VNC

`sudo apt install tigervnc-standalone-server -y`

Cette commande installe TigerVNC, le serveur VNC utilisé dans ce TP.

![Illustration](images/figure-03.png)

## 3. Configuration de l’environnement de bureau

La VM dispose déjà d’un environnement de bureau (GNOME). L’installation de XFCE n’est donc pas nécessaire.

## 4. Initialisation du serveur VNC

`vncserver :2`

Cette commande crée la configuration initiale et demande de définir le mot de passe VNC (la commandevncpasswdpermet de le définir ou de le changer). L’écran :1 étant déjà utilisé par la session graphique de la VM, on utilise l’écran :2. Le port correspondant est 5900 + 2 = 5902.

## 5. Arrêt du serveur pour la configuration avancée

`vncserver -kill :2`

Cette commande arrête le serveur afin de configurer son fichier de démarrage.

## 6. Personnalisation du fichier de configuration

`nano ~/.config/tigervnc/xstartup`

Le fichierxstartupindique quel environnement de bureau lancer dans la session VNC. Avec cette version de TigerVNC, il se trouve dans~/.config/tigervnc/et non dans~/.vnc/. Il lance ici GNOME, déjà installé. Contenu du fichier :

![Illustration](images/figure-04.png)

Rendre le script exécutable :

`chmod +x ~/.config/tigervnc/xstartup`

## 7. Relance du serveur VNC

Avant la relance, il faut fermer la session graphique de l’utilisateur sur la VM : GNOME refuse d’ouvrir une deuxième session pour le même utilisateur.

`vncserver -localhost no :2`

`vncserver -list`

`ss -tlnp | grep 5902`

La première commande relance le serveur. L’option-localhost nol’ouvre au réseau : par défaut, TigerVNC sur Debian n’accepte que les connexions locales à la VM. La deuxième commande montre que la session :2 est active, et la troisième que le port 5902 est en écoute sur toutes les interfaces (0.0.0.0).

![Illustration](images/figure-05.png)

# Partie 2 : Connexion depuis une Machine Cliente

## 1. Installation du client VNC sur la machine cliente

Le client utilisé est TigerVNC Viewer pour Windows : un simple exécutable, sans installation ni compte. RealVNC Viewer demande la création d’un compte, ce qui n’est pas nécessaire ici.

## 2. Connexion au serveur VNC

Dans le champ « Serveur VNC », on saisit l’adresse IP de la VM suivie du numéro d’écran, puis le mot de passe VNC défini à l’étape 4 de la Partie 1 :

`192.168.1.124:2`

![Illustration](images/figure-06.png)

## 3. Test de la connexion

Le bureau Debian de la VM s’affiche sur l’écran de Windows : la connexion fonctionne.

![Illustration](images/figure-07.png)

# Partie 3 : Sécurisation de la Connexion VNC avec un Tunnel SSH

Le trafic VNC n’est pas chiffré. Un tunnel SSH permet de le chiffrer. Il nécessite un serveur SSH sur la VM :

`sudo apt install openssh-server -y`

`sudo systemctl enable --now ssh`

## 1. Configuration du tunnel SSH

Sur la VM, le serveur VNC est relancé pour n’accepter que les connexions locales :

`vncserver -kill :2`

`vncserver -localhost yes :2`

`vncserver -list`

`ss -tlnp | grep 5902`

Le port 5902 écoute maintenant uniquement sur 127.0.0.1 : seul le tunnel peut atteindre le serveur VNC.

![Illustration](images/figure-08.png)

## Sans le tunnel, la connexion directe à192.168.1.124:2est maintenant refusée :

![Illustration](images/figure-09.png)

Sur Windows, dans PowerShell, on ouvre le tunnel :

`ssh -L 5902:localhost:5902 birane@192.168.1.124`

Cette commande relie le port 5902 de Windows au port 5902 de la VM à travers SSH. La fenêtre doit rester ouverte pendant toute la connexion.

![Illustration](images/figure-10.png)

Vérification que le tunnel écoute sur Windows :

`netstat -an | findstr 5902`

![Illustration](images/figure-11.png)

## 2. Connexion au serveur VNC via le tunnel

## Dans TigerVNC Viewer, on se connecte àlocalhost:5902au lieu de l’adresse IP de la VM :

![Illustration](images/figure-12.png)

Après la saisie du mot de passe VNC, le bureau de la VM s’affiche. L’avertissement « connexion non sécurisée » de TigerVNC est normal : le chiffrement est assuré par le tunnel SSH.

![Illustration](images/figure-13.png)

## 3. Vérification du chiffrement

`sudo journalctl -u ssh -n 20 --no-pager`

Les lignes « Accepted password for birane » montrent que la connexion est bien passée par SSH. On utilisejournalctlcar le fichier/var/log/auth.log, cité dans le TP, n’existe pas par défaut sur Debian.

![Illustration](images/figure-14.png)

# TP noVNC : Mise en Place d’un Accès noVNC pour le Contrôle à Distance via un Navigateur Web

## Étape 1 : Installation du Serveur VNC et de noVNC

### 1. Mise à jour du système

## Déjà effectuée dans la Partie 1 (sudo apt update && sudo apt upgrade -y).

### 2. Installation du serveur VNC

TigerVNC est déjà installé (voir Partie 1).

### 3. Installation de noVNC

`sudo apt install git websockify -y`

Cette commande installe git, nécessaire pour télécharger noVNC, ainsi que websockify (voir l’étape 4).

![Illustration](images/figure-15.png)

`cd /opt && sudo git clone https://github.com/novnc/noVNC.git`

## Cette commande télécharge noVNC dans le répertoire/opt.

![Illustration](images/figure-16.png)

`cd /opt/noVNC && ls`

## Le dossier contient bienvnc.htmlet le dossierutils.

![Illustration](images/figure-17.png)

### 4. Installation de Websockify

Websockify est requis pour servir noVNC. Il a été installé à l’étape précédente avecapt. Le TP proposepip3, mais sur Debian récentpip3refuse d’installer des paquets dans l’environnement système (environnement « externally-managed »), d’où l’usage deapt.

## Étape 2 : Configuration du Serveur VNC

`vncserver -localhost yes :2`

Le serveur VNC est lancé sur l’écran :2 (port 5902), avec le mot de passe VNC et le fichierxstartupconfigurés dans la Partie 1. Le TP utilise l’écran :1, remplacé ici par :2.

## Étape 3 : Lancer noVNC et Configurer le Service Web

### 1. Lancer Websockify pour le tunneling

`cd /opt/noVNC`

`./utils/novnc_proxy --vnc localhost:5902`

Le proxy relie le port 6080 (navigateur) au serveur VNC (localhost:5902). Le port est 5902 et non 5901 comme dans le TP, car le serveur est sur l’écran :2. L’avertissement « could not find self.pem » est normal : il n’y a pas de certificat, donc pas de HTTPS. La fenêtre doit rester ouverte.

![Illustration](images/figure-18.png)

### 2. Accéder à noVNC via le navigateur

`http://192.168.1.124:6080/vnc.html`

La page noVNC s’ouvre dans le navigateur. Elle signale que lancer sans HTTPS n’est pas recommandé.

![Illustration](images/figure-19.png)

## Étape 5 : Sécuriser la Connexion avec un Tunnel SSH

### 1. Sur la machine cliente

`ssh -L 6080:localhost:6080 birane@192.168.1.124`

Ce tunnel relie le port 6080 de Windows au port 6080 de la VM à travers SSH. La fenêtre doit rester ouverte. Vérification sur Windows :

`netstat -an | findstr 6080`

## La ligneLISTENINGsur127.0.0.1:6080confirme que le tunnel est ouvert.

![Illustration](images/figure-20.png)

### 2. Accéder à noVNC via le tunnel

`http://localhost:6080/vnc.html`

![Illustration](images/figure-21.png)

## Étape 6 : Tests et Vérification

### 1. Connexion VNC

Après un clic sur « Connecter » et la saisie du mot de passe VNC, le bureau de la VM s’affiche dans le navigateur :

![Illustration](images/figure-22.png)

Test d’une interaction : ouverture d’un terminal dans le bureau.

![Illustration](images/figure-23.png)

### 2. Stabilité du service

Le serveur VNC et le proxy noVNC sont lancés manuellement : ils ne redémarrent pas automatiquement au redémarrage de la machine. Pour qu’ils démarrent seuls, il faudrait en faire des services (systemd).

### 3. Questions de réflexion

## **Quelle est l’utilité de Websockify dans l’architecture de noVNC ?**

Un navigateur ne sait pas ouvrir une connexion TCP directe vers un serveur VNC (protocole RFB) : il ne gère que HTTP et WebSocket. Websockify sert de passerelle : il reçoit les connexions WebSocket du navigateur (port 6080) et les transmet en TCP au serveur VNC (port 5902), dans les deux sens. Dans ce TP, il sert aussi la page web de noVNC (répertoire/opt/noVNC).

## **Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

noVNC est un client VNC écrit en HTML et JavaScript : il s’exécute dans le navigateur et ne s’installe pas. Il a besoin de Websockify pour joindre le serveur VNC. Les clients standards (TigerVNC Viewer, RealVNC Viewer) sont des applications installées sur la machine cliente, qui se connectent directement au serveur VNC.

**Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?**

Avantages :

- aucun logiciel à installer côté client ;
- fonctionne sur tout appareil doté d’un navigateur ;
- simple à utiliser et à partager.

Inconvénients :

- un proxy (Websockify) est nécessaire en plus du serveur VNC ;
- performances et fonctionnalités généralement moindres qu’avec un client natif ;
- sans HTTPS ni tunnel SSH, le trafic n’est pas chiffré.
