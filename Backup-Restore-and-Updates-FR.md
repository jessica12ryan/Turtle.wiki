[English](Backup-Restore-and-Updates) | **Français** | [Español](Backup-Restore-and-Updates-ES)

# Sauvegarde, restauration et mises à jour

## Sauvegardes

Sauvegarde complète au format `.turtle` via **Paramètres → Sauvegarde et restauration**. Inclure la base MySQL et le stockage téléversé (`mysql-data`, `turtle-storage`).

## Restauration

- **Premier démarrage** : `/setup/restore` uniquement sur installation neuve sans comptes actifs.
- **Après installation** : utiliser **Paramètres → Sauvegarde et restauration** (authentifié).

## Mises à jour

- **Dans l'app (admin)** : Paramètres → Mises à jour → Vérifier/Appliquer.
- **Manuelle** :

```bash
git checkout stable && git pull && docker compose up -d --build
```

- **`update.sh`** : backup temporaire, fetch, pull fast-forward, migrations, rebuild Docker, restauration en cas d'échec.

Vérifications supply-chain optionnelles : `UPDATE_EXPECTED_REMOTE`, `UPDATE_EXPECTED_SHA`, `UPDATE_VERIFY_SIGNATURES=1`.

## Migrations

`database/migrate.sh` est idempotent. Une migration échouée doit interrompre le démarrage/mise à jour. Sauvegarder avant les mises à jour majeures.