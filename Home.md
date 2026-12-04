**English** | [Français](Home-FR) | [Español](Home-ES)

# Turtle Wiki

Turtle is a self-hosted tenant management portal for managing rental properties, tenants, leases, maintenance tickets, rent payments, tenancy applications, and communications. It is built with PHP 8.2+ and a small custom framework in `www/Core/`, and runs as a Docker stack or a Home Assistant add-on.

## Quick Links

| Getting started | Operations | Development |
|---|---|---|
| [Installation](Installation) | [Backup, Restore & Updates](Backup-Restore-and-Updates) | [Development & Testing](Development-and-Testing) |
| [Configuration](Configuration) | [Security](Security) | [Troubleshooting](Troubleshooting) |
| [User Roles & Permissions](User-Roles-and-Permissions) | [AI Assistant](AI-Assistant) | [Repository](https://github.com/jessica12ryan/Turtle) |

## Core Features

- **Properties** — Manage property details, photos, heating type, security deposits, listing status, and ad descriptions.
- **Tenants** — Main/secondary tenants, lease dates, scheduled move-out, and auto-archive behavior.
- **Leases & Documents** — Upload documents with auto-titling, document types, email with attachments, and archive/restore.
- **Maintenance Tickets** — Create, assign, comment, track status, attach files, and archive/restore with conflict resolution.
- **Rent Dashboard** — Track payments by defined pay period, status badges, exemptions, and preserved history across tenancies.
- **Tenancy Applications** — Public submission form, review workflow, and conversion to tenant.
- **Public Listings & Guest Chats** — Public property cards for visitors, private guest conversations, and staff Guest Chats inbox.
- **Messaging & Notifications** — Direct messages, unread badges, in-app/email notification preferences, and admin controls.
- **Calendar & Resources** — Move-in/lease/move-out dates and shared resource links.
- **AI Assistant** — Admin-enabled natural language queries with provider selection and pseudonymized identifiers.
- **Backup & Restore** — Full system backup in `.turtle` format and restore workflows.
- **Localization** — English, French, and Spanish UI, timezone/country settings, and per-user overrides.

## Architecture at a Glance

| Component | Purpose |
|---|---|
| `www/` | Apache document root: controllers, views, core framework, assets, language files |
| `www/Core/` | Custom framework: Router, Auth, Database, View, Access, Mailer, Logger, etc. |
| `database/` | `schema.sql`, `seed.sql`, and `migrate.sh` |
| `docker/php/` | PHP/Apache Docker image, PHP config, startup script |
| `turtle-ha/` | Home Assistant production add-on |
| `turtle-ha-dev/` | Home Assistant development add-on |
| `tests/` | PHPUnit unit and integration tests |
| `e2e/` | Playwright end-to-end smoke tests |

## Default Stack

The Docker development stack includes:

- **app** — PHP 8.5 + Apache, serving `www/`
- **mysql** — MySQL 8.0 with persistent `mysql-data` volume
- **mailpit** — Local SMTP capture and web UI for email testing

See [Installation](Installation) for startup commands and [Configuration](Configuration) for environment and settings details.
