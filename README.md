# [FR]  PurgeYunohost
Purge et clean Yunohost

📌 Instructions

Téléchargez le script sur votre serveur :

    sudo curl -fsSL -o /usr/local/sbin/yunohost-cleanup \
    https://github.com/yolateng0/PurgeYunohost/raw/refs/heads/main/script
    sudo chmod 755 /usr/local/sbin/yunohost-cleanup

Lancez le script :

    sudo yunoclean.sh --dry-run   # simulation en premier
    sudo yunoclean.sh

Le script sera installé dans /usr/local/bin/nettoyage-yunohost.

Trois niveaux de prompt, le choix par défaut est toujours « non ».

Niveau	Apparence	Réponse attendue
Question (cyan)	action courante	y ou N
Caution (jaune)	des données ou de la config seront supprimées	y ou N
CRITICAL (rouge)	irréversible	taper yes en entier

# [EN] PurgeYunohost
Purge and clean your Yunohost instance with this ready-to-install .deb file:

📌 Instructions
Download the script to your server:

    wget https://github.com/yolateng0/PurgeYunohost/releases/download/yunohost/nettoyage-yunohost_2.0_all.deb
    chmod +x install-nettoyage-yunohost.sh

Run the script:

    ./install-nettoyage-yunohost.sh

The script will be installed in /usr/local/bin/nettoyage-yunohost.


