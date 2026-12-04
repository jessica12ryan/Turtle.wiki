[English](Troubleshooting) | **Français** | [Español](Troubleshooting-ES)

# Dépannage

## L'application ne se charge pas

- `docker compose ps`
- `docker compose logs -f app mysql`
- Vérifier le port 80 et la santé du conteneur/add-on.

## Problèmes de configuration initiale

- Une installation neuve doit rediriger vers `/setup`.
- Vérifier les migrations et logs.

## Erreurs DB/migrations

- Vérifier la santé MySQL et les variables DB.
- Exécuter `database/migrate.sh` dans l'environnement approprié.
- Une migration échouée doit être corrigée avant de continuer.

## Courriel non envoyé

- Vérifier SMTP dans **Paramètres → Général**.
- Utiliser Mailpit en dev.
- Pour Gmail OAuth2, vérifier URI de redirection, identifiants, jeton/connexion, hôte/port/TLS.

## Mailpit inaccessible

- Bind par défaut `127.0.0.1:8025`.
- Pour LAN, définir `MAILPIT_UI_BIND` sur IP LAN et recréer le conteneur. Jamais `0.0.0.0`.
- Ajouter le nom DNS à `MAILPIT_ALLOWED_HOSTS` si nécessaire.

## 403 / permission refusée

- Vérifier rôle/rôles effectifs.
- Vérifier **Paramètres → Autorisations**.
- Vérifier la portée ressource (assignation propriété, entreprise, location, Guest Chats).

## Fichiers/uploads manquants

- Vérifier volume `turtle-storage`.
- Vérifier permissions fichiers et validation extension/MIME.
- Les restaurations doivent inclure DB + stockage.

## Alerte dérive NTP

- Vérifier fuseau horaire et serveur NTP (HTTPS public uniquement).
- Le statut NTP est mis en cache.

## Tests en échec

```bash
./scripts/test.sh
```

Signaler le test en échec et les premières lignes d'erreur ; ne pas modifier le code applicatif pour faire passer les tests sauf demande explicite.