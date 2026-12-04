**English** | [Français](Configuration-FR) | [Español](Configuration-ES)

# Configuration

Turtle is configured through environment variables (Docker/HA) and through the in-app **Settings** area for admin-managed runtime settings.

## Environment / Docker Configuration

The default Docker setup uses these database-related values:

| Variable | Default | Purpose |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | `root` | MySQL root password |
| `MYSQL_DATABASE` | `turtle` | Database name |
| `MYSQL_USER` | `turtle` | Database user |
| `MYSQL_PASSWORD` | `turtle` | Database password |
| `DB_HOST` | `mysql` (app context) | Database host |
| `DB_PORT` | `3306` | Database port |
| `DB_DATABASE` | `turtle` | App database name |
| `DB_USERNAME` | `turtle` | App database user |
| `DB_PASSWORD` | `turtle` | App database password |

Mailpit-related Docker variables:

| Variable | Default | Purpose |
|---|---|---|
| `MAILPIT_UI_BIND` | `127.0.0.1` | Host bind address for Mailpit UI |
| `MAILPIT_ALLOWED_HOSTS` | `mailpit` | Allowed DNS hostnames for Mailpit UI |

Test/E2E compose files also use `TURTLE_FORCE_MIGRATIONS=1` to ensure schema is applied on fresh test databases.

## In-App Settings

Admins can configure most runtime behavior in **Settings**. The Settings area includes tabs for:

- **General** — site name, logo, site URL, default country/language, timezone, NTP server, SMTP/mail settings
- **Updates** — version, update channel, check/apply updates, telemetry settings
- **Permissions** — default/custom role permissions
- **Backup** — export/restore backups
- **Logging** — log level, activity log retention, PHP/Apache/MySQL/activity logs
- **Reset** — administrative reset options
- **Applications** — tenancy application settings
- **Notifications** — email and in-app notification preferences
- **Messenger** — messaging enable/disable and message history/admin tools
- **Guest Chats** — guest chat settings/admin tools
- **AI Assistant** — provider, model, API keys, and assistant enablement

## Email / SMTP

Configure SMTP in **Settings → General** and per-role notification preferences in **Settings → Notifications**.

Supported setups:

- **Bundled Mailpit** for development
- **Custom SMTP** server
- **Gmail OAuth2 (XOAUTH2)**

### Gmail OAuth2

1. In Google Cloud Console, create an **OAuth client ID** (Web application).
2. Add the Gmail API scope `https://mail.google.com/`.
3. Copy the exact **Redirect URI** shown in **Settings → General → Email (SMTP)** into the OAuth client's Authorized redirect URIs.
4. Save Client ID and Client Secret in Turtle.
5. Choose **OAuth2 (Google)** as the authentication method and click **Connect with Google**.
6. Set SMTP host to `smtp.gmail.com`, port `587` (STARTTLS) or `465` (implicit TLS), and leave password blank.

Alternatively, paste a refresh token generated outside Turtle. OAuth tokens are stored in the settings table so they persist in Docker and the Home Assistant add-on.

## Localization & Time

- **Languages**: English, French, Spanish — configurable globally and per user.
- **Timezone**: global default with per-user override.
- **Country**: Canada or United States (affects provinces/states and postal/ZIP formats).
- **NTP sync**: configurable server, cached hourly, drift alert on dashboard.

NTP/time fetches are restricted to public HTTPS endpoints; plain HTTP, embedded credentials, and private/loopback/link-local addresses are refused, including after redirects.

## Logging

Settings → Logging provides:

- Application log level
- Activity log retention (days)
- Activity log viewer with filters/pagination
- PHP log, Apache logs, and MySQL/MariaDB log views/downloads

MySQL/MariaDB error logs are configured to be readable by the web group (`0640`) so the logging page can access them without making them world-readable.

## Messenger & Notifications

- **Messaging** can be enabled/disabled by admins.
- **Email notifications** and **in-app notifications** have default modes and can be customized per event/role.
- Notification events include tickets, messages, documents, onboarding/password/welcome flows, applications, and guest chat events.

See [Messaging & Notifications](Messaging-and-Notifications).
