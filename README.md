# PurgeYunohost

**[Français](#français) · [English](#english)**

---

# Français

> Purge et nettoyage d'une instance **YunoHost** (Debian) avec un seul script bash, `yunoclean.sh`, qui demande confirmation avant chaque action destructrice.

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Niveaux de confirmation](#niveaux-de-confirmation)
- [Ce que le script fait de plus que l'outil YunoHost](#ce-que-le-script-fait-de-plus-que-loutil-yunohost)
- [Mise à jour](#mise-à-jour)
- [Désinstallation](#désinstallation)
- [Avertissement](#avertissement)

## Fonctionnalités

| Étape | Action |
|---|---|
| Sauvegardes | Vérifie qu'une sauvegarde de moins de 7 jours existe avant de nettoyer |
| Noyaux | Supprime les anciens noyaux (garde le noyau actif et le plus récent) |
| Paquets orphelins | `apt-get autoremove --purge` après affichage de la liste, puis `apt-get clean` |
| Paquets `rc` | Liste les paquets désinstallés dont la configuration reste ; purge avec `--purge-rc` (filtrable avec `--rc-filter`) |
| Node.js | Supprime les versions de Node.js (gérées par `n` dans `/opt/node_n`) qu'aucune app n'utilise |
| Journaux systemd | Réduit les journaux à 30 jours (réglable) |
| Logs YunoHost | *(optionnel)* supprime les logs d'opérations plus anciens que N jours |
| Anciennes sauvegardes | *(optionnel)* ne garde que les N sauvegardes les plus récentes |
| Fichiers de config | Liste les `*.dpkg-old`, `*.dpkg-dist`, `*.ucf-old`… **sans jamais les supprimer** |
| Analyse du disque | Propose d'ouvrir `ncdu` pour voir ce qui occupe l'espace |
| Bilan | Récapitulatif de tes choix, espace récupéré, redémarrage requis ou non, journal dans `/var/log/yunohost-cleanup.log` |

## Installation

Télécharge le script sur ton serveur :

```bash
sudo curl -fsSL -o /usr/local/sbin/yunoclean \
  https://raw.githubusercontent.com/yolateng0/PurgeYunohost/main/yunoclean.sh
sudo chmod 755 /usr/local/sbin/yunoclean
```

Le script est installé dans `/usr/local/sbin/yunoclean`.

> 💡 Relis le script avant de l'exécuter en root, surtout la première fois.

## Utilisation

Lance toujours une **simulation** en premier, puis le nettoyage réel :

```bash
sudo yunoclean --dry-run   # simulation : rien n'est modifié
sudo yunoclean
```

### Options

| Option | Description |
|---|---|
| `-n`, `--dry-run` | Affiche ce qui serait fait, sans rien modifier |
| `-y`, `--yes` | Répond « oui » à tout, **y compris aux prompts critiques** (pour cron, à utiliser avec précaution) |
| `--journal-days N` | Conserve N jours de journaux systemd (défaut : 30) |
| `--keep-backups N` | Conserve les N sauvegardes YunoHost les plus récentes et supprime les autres |
| `--logs-days N` | Supprime les logs d'opérations YunoHost de plus de N jours |
| `--purge-rc` | Purge les paquets en configuration résiduelle (`rc`) |
| `--rc-filter REGEX` | Limite les paquets `rc` à ceux dont le nom correspond à `REGEX` |
| `--skip-node` | Ne supprime pas les versions inutilisées de Node.js |
| `-h`, `--help` | Affiche l'aide |

Sans terminal et sans `--yes`, tous les prompts reçoivent la réponse « non ».

### Exemples

```bash
# Nettoyage standard, avec confirmations
sudo yunoclean

# Réduire les journaux à 14 jours, supprimer les logs de plus de 90 jours,
# ne garder que les 5 dernières sauvegardes
sudo yunoclean --journal-days 14 --logs-days 90 --keep-backups 5

# Purger uniquement les restes de configuration de nodejs
sudo yunoclean --purge-rc --rc-filter '^nodejs'
```

## Niveaux de confirmation

Chaque action destructrice demande confirmation. **La réponse par défaut est toujours « non ».**

| Niveau | Couleur | Quand | Réponse attendue |
|---|---|---|---|
| Question | 🔵 cyan | action courante | `y` ou `N` |
| Caution | 🟡 jaune | des données ou de la configuration seront supprimées | `y` ou `N` |
| CRITICAL | 🔴 rouge | irréversible | taper `yes` en entier |

Exemples de situations **critiques** : aucune sauvegarde récente, purge de services sensibles (bases de données, nginx, postfix, LDAP, YunoHost…), suppression d'anciennes sauvegardes.

## Ce que le script fait de plus que l'outil YunoHost

YunoHost fournit déjà `sudo yunohost tools basic-space-cleanup` (apt, journaux, logs…). Ce script est **complémentaire** et ajoute :

- La suppression des **anciens noyaux** (l'outil officiel ne semble pas s'en charger : sur le forum, des utilisateurs ont dû passer par `apt autoremove --purge` pour libérer `/boot`).
- La purge des **paquets `rc`**, avec filtre `--rc-filter`.
- La **rétention des sauvegardes** (`--keep-backups`) et la **vérification qu'une sauvegarde récente existe** avant de nettoyer.
- La suppression des **logs d'opérations YunoHost** par âge.
- Le nettoyage des **versions de Node.js inutilisées** : le script lit les versions demandées par les apps dans `/etc/yunohost/apps/*/settings.yml` (clé `nodejs_version`) et dans `/opt/node_n/ynh_app_version`, puis retire les autres avec `n rm`.
- Des **confirmations graduées**, un mode simulation, un journal de ce qui a été fait et un récapitulatif final.

Tu peux utiliser les deux : `yunohost tools basic-space-cleanup`, puis `yunoclean`.

## Mise à jour

Relance simplement la commande d'installation : elle écrase l'ancienne version.

## Désinstallation

Supprimer le script :

```bash
sudo rm -f /usr/local/sbin/yunoclean /usr/local/sbin/yunohost-cleanup
```

Supprimer aussi son journal :

```bash
sudo rm -f /var/log/yunohost-cleanup.log
```

(`yunohost-cleanup` est l'ancien nom du script, à supprimer s'il était installé.)

## Avertissement

Ce script supprime des paquets, des journaux et, si tu le demandes, des sauvegardes. **Crée une sauvegarde avant de l'utiliser** (`sudo yunohost backup create`), lance d'abord `--dry-run`, et lis chaque prompt avant de répondre. Utilisation à tes propres risques.

---

# English

> Purge and clean a **YunoHost** (Debian) instance with a single bash script, `yunoclean.sh`, which asks for confirmation before every destructive action.

## Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Confirmation levels](#confirmation-levels)
- [What it does beyond the built-in YunoHost tool](#what-it-does-beyond-the-built-in-yunohost-tool)
- [Updating](#updating)
- [Uninstalling](#uninstalling)
- [Disclaimer](#disclaimer)

## Features

| Step | Action |
|---|---|
| Backups | Checks that a backup less than 7 days old exists before cleaning |
| Kernels | Removes old kernels (keeps the running one and the latest installed) |
| Orphaned packages | `apt-get autoremove --purge` after showing the list, then `apt-get clean` |
| `rc` packages | Lists removed packages whose configuration remains; purges them with `--purge-rc` (can be narrowed with `--rc-filter`) |
| Node.js | Removes Node.js versions (managed by `n` in `/opt/node_n`) that no app uses |
| systemd journals | Trims journals to 30 days (configurable) |
| YunoHost logs | *(optional)* deletes operation logs older than N days |
| Old backups | *(optional)* keeps only the N most recent backups |
| Config files | Lists `*.dpkg-old`, `*.dpkg-dist`, `*.ucf-old`… **and never deletes them** |
| Disk analysis | Offers to open `ncdu` to see what is using space |
| Summary | Recap of your choices, space reclaimed, reboot required or not, log in `/var/log/yunohost-cleanup.log` |

## Installation

Download the script to your server:

```bash
sudo curl -fsSL -o /usr/local/sbin/yunoclean \
  https://raw.githubusercontent.com/yolateng0/PurgeYunohost/main/yunoclean.sh
sudo chmod 755 /usr/local/sbin/yunoclean
```

The script is installed in `/usr/local/sbin/yunoclean`.

> 💡 Read the script before running it as root, especially the first time.

## Usage

Always run a **simulation** first, then the real cleanup:

```bash
sudo yunoclean --dry-run   # simulation: nothing is changed
sudo yunoclean
```

### Options

| Option | Description |
|---|---|
| `-n`, `--dry-run` | Show what would be done without changing anything |
| `-y`, `--yes` | Answer yes to everything, **critical prompts included** (for cron, use with care) |
| `--journal-days N` | Keep N days of systemd journals (default: 30) |
| `--keep-backups N` | Keep the N most recent YunoHost backups and delete the rest |
| `--logs-days N` | Delete YunoHost operation logs older than N days |
| `--purge-rc` | Purge packages with leftover configuration (`rc`) |
| `--rc-filter REGEX` | Limit `rc` packages to names matching `REGEX` |
| `--skip-node` | Do not remove unused Node.js versions |
| `-h`, `--help` | Show help |

Without a terminal and without `--yes`, every prompt is answered "no".

### Examples

```bash
# Standard cleanup, with confirmations
sudo yunoclean

# Keep 14 days of journals, delete logs older than 90 days,
# keep only the 5 latest backups
sudo yunoclean --journal-days 14 --logs-days 90 --keep-backups 5

# Purge only leftover nodejs configuration
sudo yunoclean --purge-rc --rc-filter '^nodejs'
```

## Confirmation levels

Every destructive action asks for confirmation. **The default answer is always "no".**

| Level | Color | When | Expected answer |
|---|---|---|---|
| Question | 🔵 cyan | routine action | `y` or `N` |
| Caution | 🟡 yellow | data or configuration will be removed | `y` or `N` |
| CRITICAL | 🔴 red | cannot be undone | type `yes` in full |

Examples of **critical** situations: no recent backup, purging sensitive services (databases, nginx, postfix, LDAP, YunoHost…), deleting old backups.

## What it does beyond the built-in YunoHost tool

YunoHost already provides `sudo yunohost tools basic-space-cleanup` (apt, journals, logs…). This script is **complementary** and adds:

- Removal of **old kernels** (the official tool does not appear to handle them: on the forum, users had to run `apt autoremove --purge` to free `/boot`).
- Purging of **`rc` packages**, with an `--rc-filter` option.
- **Backup retention** (`--keep-backups`) and a **check that a recent backup exists** before cleaning.
- Removal of **YunoHost operation logs** by age.
- Cleanup of **unused Node.js versions**: the script reads the versions requested by apps in `/etc/yunohost/apps/*/settings.yml` (`nodejs_version` key) and in `/opt/node_n/ynh_app_version`, then removes the others with `n rm`.
- **Graded confirmations**, a simulation mode, a log of what was done and a final summary.

You can use both: `yunohost tools basic-space-cleanup`, then `yunoclean`.

## Updating

Simply re-run the install command: it overwrites the old version.

## Uninstalling

Remove the script:

```bash
sudo rm -f /usr/local/sbin/yunoclean /usr/local/sbin/yunohost-cleanup
```

Remove its log too:

```bash
sudo rm -f /var/log/yunohost-cleanup.log
```

(`yunohost-cleanup` is the script's old name, remove it if it was installed.)

## Disclaimer

This script removes packages, journals and, if you ask it to, backups. **Create a backup before using it** (`sudo yunohost backup create`), run `--dry-run` first, and read every prompt before answering. Use at your own risk.



