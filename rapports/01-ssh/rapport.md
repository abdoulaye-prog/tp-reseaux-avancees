# Mise en place du protocole SSH

> SSH, OpenSSH, authentification par clés et tunnel SSH.

## **Université Cheikh Anta Diop de Dakar**

## École Supérieure Polytechnique – DGI

## L3 GLSI – Année universitaire 2026-2027

## Services Réseaux Avancés

## **TRAVAUX PRATIQUES**

## **Mise en place du protocole SSH**

## Réalisé par : Abdoulaye

## Enseignant : Dr. GUEYE

## Novembre 2026

# **Introduction**

Le protocole SSH (Secure Shell) permet d’accéder à une machine distante à travers un canal chiffré, en remplacement de protocoles non sécurisés comme Telnet. Ce TP a pour objectif de comprendre comment l’utiliser pour sécuriser l’accès à un serveur : installation du serveur OpenSSH, connexion depuis un client, authentification par clés et création d’un tunnel SSH.

## **Environnement de travail**

## Le TP a été réalisé avec deux machines reliées au même réseau local :

**Le serveur :**une machine virtuelle Ubuntu 24.04 LTS, d’adresse IP 192.168.1.175, avec l’utilisateur**ubuntu**.

**Le client :**une machine Windows depuis laquelle les connexions SSH sont lancées en ligne de commande.

Avant de commencer, la connectivité entre les deux machines a été vérifiée avec la commande ping.

![Illustration](images/figure-01.png)

Figure 1 : Test de connectivité du client vers le serveur (ping 192.168.1.175)

# **1. Installation du serveur SSH**

L’adresse IP du serveur a d’abord été relevée avec la commande**ip addr**: l’interface ens33 porte l’adresse 192.168.1.175/24.

![Illustration](images/figure-02.jpg)

Figure 2 : Adresse IP du serveur (ip addr)

La liste des paquets a ensuite été mise à jour avec**sudo apt update**, puis le serveur OpenSSH a été installé avec**sudo apt install openssh-server**.

![Illustration](images/figure-03.jpg)

Figure 3 : Mise à jour des paquets (apt update)

![Illustration](images/figure-04.jpg)

Figure 4 : Installation du paquet openssh-server

Le service a été activé au démarrage avec**sudo systemctl enable ssh**, puis démarré avec**sudo systemctl start ssh**. Son état est « active (running) » et il écoute sur le port 22.

![Illustration](images/figure-05.jpg)

Figure 5 : Activation du service SSH au démarrage

![Illustration](images/figure-06.jpg)

Figure 6 : Démarrage et état du service SSH

L’ouverture du port 22 a été vérifiée avec**sudo ss -tlnp | grep :22**: le démon sshd est bien en écoute sur toutes les interfaces, en IPv4 et en IPv6.

![Illustration](images/figure-07.jpg)

Figure 7 : Vérification du port 22 (sshd en écoute)

# **2. Connexion SSH depuis le client**

Depuis le client Windows, la connexion au serveur s’effectue avec la commande**ssh ubuntu@192.168.1.175**. À la première connexion, le client affiche l’empreinte de la clé du serveur (ED25519) et demande confirmation ; après acceptation, elle est enregistrée dans le fichier known_hosts. Le mot de passe de l’utilisateur est ensuite demandé (une première saisie erronée a été refusée, la seconde a été acceptée), puis l’invite du serveur apparaît.

![Illustration](images/figure-08.png)

Figure 8 : Première connexion SSH du client Windows vers le serveur

# **3. Configuration des clés SSH**

L’authentification par clés remplace le mot de passe par une paire de clés : la clé privée reste sur la machine qui se connecte, et la clé publique est déposée sur le serveur.

## **3.1 Génération d’une paire de clés**

Une paire de clés a d’abord été générée sur le serveur avec**ssh-keygen -t ed25519**. Les fichiers id_ed25519 et id_ed25519.pub sont créés dans le dossier ~/.ssh.

![Illustration](images/figure-09.png)

Figure 9 : Génération de la paire de clés sur le serveur

Une paire a ensuite été générée de la même façon sur le client Windows. Le nom de fichier saisi à l’invite étant « yes », la paire est enregistrée sous les noms**yes**(clé privée) et**yes.pub**(clé publique) dans le dossier de l’utilisateur.

![Illustration](images/figure-10.png)

Figure 10 : Génération de la paire de clés sur le client Windows

![Illustration](images/figure-11.png)

Figure 11 : Vérification de la présence des fichiers de clés sur le client

## **3.2 Copie de la clé publique et test de connexion**

La clé publique du client a été envoyée au serveur et ajoutée au fichier**~/.ssh/authorized_keys**avec une seule commande, qui crée aussi le dossier ~/.ssh et applique les droits 700 sur le dossier et 600 sur le fichier. Le test de connexion avec**ssh -i**et la clé privée n’a plus demandé de mot de passe : l’authentification par clé fonctionne.

![Illustration](images/figure-12.png)

Figure 12 : Copie de la clé publique sur le serveur et connexion sans mot de passe

# **4. Tunnel SSH en ligne de commande**

Un tunnel SSH permet de faire transiter un autre protocole (HTTP, FTP, MySQL…) à l’intérieur de la connexion SSH chiffrée, à travers un port autorisé. Pour le tester, un serveur web Apache a d’abord été installé sur le serveur Ubuntu.

![Illustration](images/figure-13.jpg)

Figure 13 : Installation du serveur web Apache2

![Illustration](images/figure-14.jpg)

Figure 14 : Démarrage et état du service apache2

Le tunnel a ensuite été créé depuis le client avec la commande**ssh -i "%USERPROFILE%\YES" -L 1024:127.0.0.1:80 ubuntu@192.168.1.175**. L’option**-L**redirige le port local 1024 du client vers le port 80 du serveur, à travers la connexion SSH.

![Illustration](images/figure-15.png)

Figure 15 : Création du tunnel SSH (port local 1024 vers le port 80 du serveur)

Le tunnel étant ouvert, l’adresse**127.0.0.1:1024**a été saisie dans le navigateur du client. La page par défaut d’Apache2 s’affiche : le trafic web passe donc bien par le tunnel SSH.

![Illustration](images/figure-16.png)

Figure 16 : Accès à la page web du serveur via le tunnel (127.0.0.1:1024)

# **Conclusion**

Ce TP a permis de mettre en place un accès sécurisé à une machine distante avec SSH. Le serveur OpenSSH a été installé et vérifié sur le port 22, la connexion a été testée depuis un client Windows, l’authentification par clé a permis de se connecter sans mot de passe, et le tunnel SSH a montré qu’un service comme HTTP peut être atteint à travers une connexion chiffrée.

4
