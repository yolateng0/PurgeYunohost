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

RQ: Ce que ce script fait de plus que l'outil de nettoyage implanté à Yunohost de base :
. Suppression des anciens noyaux (l'outil officiel ne semble pas s'en charger : sur le forum, des utilisateurs ont dû passer par apt autoremove --purge pour libérer /boot).
. Purge des paquets rc, avec le filtre --rc-filter.
. Rétention des sauvegardes (--keep-backups) et vérification qu'une sauvegarde récente existe avant de nettoyer.
. Suppression des logs d'opérations YunoHost par âge.
. Confirmations graduées, mode simulation, journal de ce qui a été fait, récapitulatif final.

Suppression du script:

    sudo rm -f /usr/local/sbin/yunoclean /usr/local/sbin/yunohost-cleanup

Pour effacer aussi son journal:
    
    sudo rm -f /var/log/yunohost-cleanup.log.

# [EN] PurgeYunohost
Purge and clean your Yunohost instance with this ready-to-install .deb file:

📌 Instructions
Download the script to your server:

    sudo curl -fsSL -o /usr/local/sbin/yunohost-cleanup \
    https://github.com/yolateng0/PurgeYunohost/raw/refs/heads/main/script
    sudo chmod 755 /usr/local/sbin/yunohost-cleanup


Run the script:

    .sudo yunoclean.sh --dry-run   # simulation en premier
    sudo yunoclean.sh

The script will be installed in /usr/local/bin/

Remove script:

    sudo rm -f /usr/local/sbin/yunoclean /usr/local/sbin/yunohost-cleanup

Remove logs script:
    
    sudo rm -f /var/log/yunohost-cleanup.log.




