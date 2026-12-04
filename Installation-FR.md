[English](Installation) | **Français** | [Español](Installation-ES)

# Installation

Cette page explique comment installer Turtle avec Docker, l'exécuter comme module complémentaire Home Assistant et compléter l'assistant de premier démarrage.

## Prérequis

- **Docker** et Docker Compose (recommandé)
- Ou **Home Assistant** avec support des modules complémentaires
- Git pour cloner le dépôt
- Pour le développement/tests : Docker est requis pour les suites canoniques

## Installation Docker

Depuis la racine du dépôt :

```bash
git clone --branch stable https://github.com/jessica12ryan/Turtle.git
cd Turtle
docker compose up -d --build
open http://localhost
```

Le `docker-compose.yml` par défaut démarre :

| Service | Rôle | Port/binding par défaut |
|---|---|---|
| `app` | Application web PHP 8.5 + Apache | `80:80` |
| `mysql` | Base de données MySQL 8.0 | `127.0.0.1:3306:3306` |
| `mailpit` | Capture SMTP + interface web | SMTP `127.0.0.1:1025:1025`, UI `${MAILPIT_UI_BIND:-127.0.0.1}:8025` |

### Données persistantes

Volumes Docker :

- `mysql-data` — fichiers MySQL
- `turtle-storage` — fichiers téléversés (baux, photos, tickets, etc.)

## Assistant de premier démarrage

Au premier démarrage, Turtle affiche `/setup`.

1. Ouvrez l'URL de l'application.
2. Choisissez **Nouvelle installation** pour configurer le site et créer le compte admin initial.
3. Ou choisissez **Restaurer une sauvegarde** pour téléverser un fichier `.turtle`.

> La restauration non authentifiée `/setup/restore` n'est disponible que sur une installation neuve sans comptes actifs. Ensuite, utilisez **Paramètres → Sauvegarde et restauration**.

## Module complémentaire Home Assistant

| Module | Canal | Source | Stage |
|---|---|---|---|
| **Turtle** | Stable | `turtle-ha/` | Normal |
| **Turtle (Dev)** | Développement | `turtle-ha-dev/` | Expérimental, build depuis `master` |

Les deux prennent en charge l'**ingress** et l'**accès direct**.

### Ports

- `80/tcp` — interface web Turtle
- `8025/tcp` — interface Mailpit (réseaux privés uniquement)

### Options du module

Options courantes : `db_password`, `app_url`, paramètres SMTP (`mail_*`), options OAuth Gmail (`mail_oauth_*`), `mailpit_port`, `mailpit_ui_port`.

## Mailpit (test des courriels)

- SMTP interne Docker : `mailpit:1025`
- Interface : `http://localhost:8025` par défaut

L'interface est liée à `127.0.0.1` par défaut. Pour un accès LAN, définissez `MAILPIT_UI_BIND` sur l'IP LAN de l'hôte et recréez le conteneur. Ne mettez **jamais** `0.0.0.0`. Si vous utilisez un nom DNS, ajoutez-le à `MAILPIT_ALLOWED_HOSTS`.

Dans Home Assistant, Mailpit n'accepte que loopback et les réseaux privés RFC 1918 (`10/8`, `172.16/12`, `192.168/16`).

## Mise à jour

Voir [Sauvegarde, restauration et mises à jour](Backup-Restore-and-Updates-FR).