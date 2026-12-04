[English](Configuration) | **Français** | [Español](Configuration-ES)

# Configuration

Turtle se configure via des variables d'environnement (Docker/HA) et via les **Paramètres** dans l'application.

## Variables Docker/environnement

| Variable | Défaut | Rôle |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | `root` | Mot de passe root MySQL |
| `MYSQL_DATABASE` | `turtle` | Nom de la base |
| `MYSQL_USER` | `turtle` | Utilisateur DB |
| `MYSQL_PASSWORD` | `turtle` | Mot de passe DB |
| `DB_HOST` | `mysql` | Hôte DB pour l'app |
| `DB_PORT` | `3306` | Port DB |
| `DB_DATABASE` | `turtle` | Base utilisée par l'app |
| `DB_USERNAME` | `turtle` | Utilisateur app |
| `DB_PASSWORD` | `turtle` | Mot de passe app |

Variables Mailpit :

| Variable | Défaut | Rôle |
|---|---|---|
| `MAILPIT_UI_BIND` | `127.0.0.1` | Adresse de liaison UI Mailpit |
| `MAILPIT_ALLOWED_HOSTS` | `mailpit` | Noms DNS autorisés pour l'UI Mailpit |

## Paramètres dans l'application

Les admins disposent des onglets : **Général**, **Mises à jour**, **Autorisations**, **Sauvegarde**, **Journalisation**, **Réinitialisation**, **Demandes**, **Notifications**, **Messagerie**, **Discussions visiteurs**, **Assistant IA**.

## Courriel / SMTP

Configurer dans **Paramètres → Général** et **Paramètres → Notifications**.

Modes pris en charge :

- **Mailpit** intégré en développement
- **SMTP personnalisé**
- **Gmail OAuth2 (XOAUTH2)**

### Gmail OAuth2

1. Créer un client OAuth Web dans Google Cloud Console.
2. Ajouter le scope `https://mail.google.com/`.
3. Copier l'URI de redirection exacte affichée dans Turtle.
4. Enregistrer Client ID/Secret dans Turtle.
5. Choisir **OAuth2 (Google)** et cliquer sur **Connect with Google**.
6. Hôte `smtp.gmail.com`, port `587` (STARTTLS) ou `465` (TLS implicite), mot de passe vide.

Les jetons OAuth sont stockés dans la table `settings`.

## Localisation et heure

- **Langues** : anglais, français, espagnol (global + par utilisateur).
- **Fuseau horaire** : défaut global + override utilisateur.
- **Pays** : Canada ou États-Unis.
- **NTP** : serveur configurable, cache horaire, alerte de dérive.

Les requêtes NTP/mises à jour sortantes sont limitées aux endpoints HTTPS publics ; HTTP, identifiants intégrés et adresses privées/loopback/link-local sont refusés, même après redirection.

## Journalisation

**Paramètres → Journalisation** permet de gérer le niveau de log, la rétention des logs d'activité, et consulter les logs PHP/Apache/MySQL/MariaDB et activité.

## Messagerie et notifications

- La messagerie peut être activée/désactivée par l'admin.
- Les notifications courriel et in-app ont un mode par défaut ou personnalisé par événement/rôle.

Voir [Messagerie et notifications](Messaging-and-Notifications-FR).