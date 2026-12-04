**English** | [Français](Installation-FR) | [Español](Installation-ES)

# Installation

This page covers installing Turtle with Docker, running it as a Home Assistant add-on, and completing the first-boot setup.

## Requirements

- **Docker** and Docker Compose (recommended path)
- Or **Home Assistant** with add-on support
- Git for source checkout
- For development/testing: Docker is required for the canonical test suites

## Docker Installation

From the repository root:

```bash
git clone --branch stable https://github.com/jessica12ryan/Turtle.git
cd Turtle
docker compose up -d --build
open http://localhost
```

The default `docker-compose.yml` starts:

| Service | Purpose | Default port/binding |
|---|---|---|
| `app` | PHP 8.5 + Apache web app | `80:80` |
| `mysql` | MySQL 8.0 database | `127.0.0.1:3306:3306` |
| `mailpit` | SMTP capture + web UI | SMTP `127.0.0.1:1025:1025`, UI `${MAILPIT_UI_BIND:-127.0.0.1}:8025` |

### Persistent Data

Docker volumes preserve data across container recreation:

- `mysql-data` — MySQL database files
- `turtle-storage` — uploaded files (leases, photos, tickets, etc.)

The app also mounts the repository into `/var/www/html` in the dev compose file, and mounts `mysql-data` read-only into the app so Settings → Logging can read MySQL logs.

## First Boot Setup

On first boot, Turtle presents a setup wizard at `/setup`.

1. Open the app URL.
2. Choose **New Installation** to configure site information and create the initial admin account.
3. Or choose **Restore Backup** to upload a `.turtle` backup file.

> The unauthenticated restore wizard at `/setup/restore` is only available on a fresh install with no active accounts. After installation, use **Settings → Backup & Restore**.

## Home Assistant Add-on

Turtle is available as a Home Assistant add-on in two variants:

| Add-on | Channel | Source | Stage |
|---|---|---|---|
| **Turtle** | Stable | `turtle-ha/` | Normal |
| **Turtle (Dev)** | Development | `turtle-ha-dev/` | Experimental, builds from `master` |

Both variants support:

- **Ingress** — embedded in the Home Assistant UI
- **Direct access** — exposed port access

### Home Assistant Ports

The add-on configuration exposes:

- `80/tcp` — Turtle web UI
- `8025/tcp` — Mailpit web UI (private networks only)

### Home Assistant Add-on Options

Common options from `config.yaml`:

| Option | Purpose |
|---|---|
| `db_password` | Database password |
| `app_url` | Public/base app URL override |
| `mail_host`, `mail_port`, `mail_username`, `mail_password` | SMTP settings |
| `mail_from_address` | From email address |
| `mail_auth_mode` | Mail auth mode, including OAuth2 |
| `mail_oauth_client_id` / `mail_oauth_client_secret` / `mail_oauth_refresh_token` / `mail_oauth_email` | Gmail OAuth2 settings |
| `mailpit_port` | Mailpit SMTP port |
| `mailpit_ui_port` | Mailpit UI port |

## Mailpit (Email Testing)

For local Docker development, Mailpit is bundled:

- SMTP: `mailpit:1025` from inside Docker network
- UI: `http://localhost:8025` by default

The UI is bound to `127.0.0.1` by default. To open it from another device on the same LAN, set `MAILPIT_UI_BIND` to the host's LAN IP in `.env` and recreate the container. Do **not** set it to `0.0.0.0`.

If you access Mailpit through a DNS name, add that name to `MAILPIT_ALLOWED_HOSTS` to preserve DNS-rebinding protection.

In the Home Assistant add-on, Mailpit is bundled in-container. The UI only accepts connections from loopback and RFC 1918 private networks (`10/8`, `172.16/12`, `192.168/16`); other source addresses receive HTTP 403.

## Updating After Installation

See [Backup, Restore & Updates](Backup-Restore-and-Updates) for in-app, manual, and Home Assistant update procedures.
