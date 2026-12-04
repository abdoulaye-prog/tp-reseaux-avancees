# Connexion Bureau à distance avec RDP

> RDP, xrdp, Debian et client Windows.

CONNEXION BUREAU A DISTANCE ( RDP )

Sur le PC distant (serveur) :

1. **Activer le Bureau à distance**: Paramètres > Système > Bureau à distance > activer. C'est ce qui ouvre le service RDP (port 3389).
2. **Relever l'adresse IP**: ouvre cmd et tape ipconfig. Note l'adresse IPv4. Le client en aura besoin pour te connecter.
3. **Vérifier le compte**: l'utilisateur doit avoir un mot de passe, et être admin ou ajouté dans « Utilisateurs autorisés » du même menu. Sans mot de passe, la connexion est refusée.

Sur le PC client :

1. **Lancer le client**: Win + R, tape mstsc, puis Entrée.
2. **Saisir la cible**: l'IP ou le nom du PC distant, puis « Afficher les options » pour renseigner le nom d'utilisateur.
3. **Se connecter**: clique sur Connexion, entre le mot de passe et accepte l'avertissement de certificat (normal au premier accès).

## **RDP vers une VM Debian**

RDP (Remote Desktop Protocol) est un protocole qui permet de contrôler à distance l'interface graphique d'une autre machine, via le réseau (port 3389). Il fonctionne en client/serveur : le serveur est la machine contrôlée, le client est celle depuis laquelle on se connecte. Ici, le client est Windows (mstsc) et le serveur est une VM Debian sur laquelle on installe xrdp.

## **Sur la VM Debian**

1. **Bridge**: VM éteinte, VirtualBox > Configuration > Réseau > Mode d'accès :**Accès par pont**.

![Illustration](images/figure-01.png)

1. **Installer xrdp**:

`sudo apt update && sudo apt install xrdp -yinstalle le serveur RDP sur Debian.`

![Illustration](images/figure-02.png)

1. **Démarrer le service**:

`sudo systemctl enable --now xrdpdémarre le service maintenant et à chaque démarrage.`

![Illustration](images/figure-03.png)

1. **Éviter l'écran noir**:

`sudo adduser xrdp ssl-cert`

`sudo systemctl restart xrdp`

donne à xrdp l'accès aux certificats, ce qui évite l'écran noir.

1. **Relever l'IP**:

## *ip*aaffiche l'IP de la VM, à saisir côté client.

![Illustration](images/figure-04.png)

## Note l'adresse inet (ex. 192.168.x.x)192.168.1.74/24

## **Sur Windows**

![Illustration](images/figure-05.png)

1. Win + R → écris mstsc → Entrée.

![Illustration](images/figure-06.png)

1. Entre l'IP de la VM.

![Illustration](images/figure-07.png)

1. Accepte l'avertissement de certificat.

1. Utilisateur birane + mot de passe.

![Illustration](images/figure-08.png)

1. Résultat

![Illustration](images/figure-09.png)
