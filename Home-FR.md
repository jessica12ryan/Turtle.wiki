[English](Home) | **Français** | [Español](Home-ES)

# Wiki Turtle

Turtle est un portail auto-hébergé de gestion locative pour gérer les propriétés, locataires, baux, tickets de maintenance, paiements de loyer, demandes de location et communications. Il est construit avec PHP 8.2+ et un petit framework personnalisé dans `www/Core/`, et fonctionne via une pile Docker ou un module complémentaire Home Assistant.

## Liens rapides

| Démarrage | Exploitation | Développement |
|---|---|---|
| [Installation](Installation-FR) | [Sauvegarde, restauration et mises à jour](Backup-Restore-and-Updates-FR) | [Développement et tests](Development-and-Testing-FR) |
| [Configuration](Configuration-FR) | [Sécurité](Security-FR) | [Dépannage](Troubleshooting-FR) |
| [Rôles et permissions](User-Roles-and-Permissions-FR) | [Assistant IA](AI-Assistant-FR) | [Dépôt](https://github.com/jessica12ryan/Turtle) |

## Fonctionnalités principales

- **Propriétés** — Détails, photos, type de chauffage, dépôts de garantie, statut d'annonce et description publicitaire.
- **Locataires** — Locataires principal/secondaire, dates de bail, départ planifié et archivage automatique.
- **Baux et documents** — Téléversement, auto-titrage, types de documents, envoi par courriel et archivage/restauration.
- **Tickets de maintenance** — Création, assignation, commentaires, statut, pièces jointes, archivage/restauration avec résolution de conflits.
- **Tableau de bord des loyers** — Suivi par période de paiement, statuts, exonérations et historique conservé entre locations.
- **Demandes de location** — Formulaire public, flux de révision et conversion en locataire.
- **Annonces publiques et discussions visiteurs** — Cartes publiques, conversations privées avec visiteurs et boîte de réception Guest Chats.
- **Messagerie et notifications** — Messages directs, badges non lus, préférences de notifications courriel/in-app et contrôles admin.
- **Calendrier et ressources** — Dates clés et liens de ressources partagées.
- **Assistant IA** — Requêtes en langage naturel activées par l'admin, avec pseudonymisation des identifiants.
- **Sauvegarde et restauration** — Sauvegarde complète au format `.turtle`.
- **Localisation** — Interface en anglais, français et espagnol, fuseau horaire/pays et préférences par utilisateur.

## Architecture en bref

| Composant | Rôle |
|---|---|
| `www/` | Racine Apache : contrôleurs, vues, framework, assets, fichiers de langue |
| `www/Core/` | Framework personnalisé : Router, Auth, Database, View, Access, Mailer, Logger, etc. |
| `database/` | `schema.sql`, `seed.sql`, `migrate.sh` |
| `docker/php/` | Image PHP/Apache, config PHP, script de démarrage |
| `turtle-ha/` | Module complémentaire Home Assistant production |
| `turtle-ha-dev/` | Module complémentaire Home Assistant développement |
| `tests/` | Tests PHPUnit unitaires et d'intégration |
| `e2e/` | Tests fumée Playwright |

## Pile Docker par défaut

- **app** — PHP 8.5 + Apache, sert `www/`
- **mysql** — MySQL 8.0 avec volume `mysql-data`
- **mailpit** — Capture SMTP locale et interface web

Voir [Installation](Installation-FR) et [Configuration](Configuration-FR).