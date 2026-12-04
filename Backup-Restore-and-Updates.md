**English** | [Français](Backup-Restore-and-Updates-FR) | [Español](Backup-Restore-and-Updates-ES)

# Backup, Restore & Updates

## Backups

Turtle supports full system backups in `.turtle` format from **Settings → Backup & Restore**.

A complete backup should cover:

- MySQL database data
- Uploaded files in persistent storage (`turtle-storage` in Docker)

In Docker, persistent data lives in:

- `mysql-data` — database
- `turtle-storage` — leases, photos, tickets, and other uploads

## Restore

### First-boot restore

On a fresh install with no active accounts, the setup wizard allows restoring a `.turtle` backup at `/setup/restore`.

### Authenticated restore

After installation, restores should be performed through **Settings → Backup & Restore**. The unauthenticated setup restore route is intentionally limited to fresh installs.

## Updates

### In-App Update (Admin)

Admins can use **Settings → Updates**:

- Check for updates (dashboard may check automatically at most every six hours; Settings can trigger an immediate check)
- Apply update (runs `git pull` + migrations)

### Manual Update

```bash
git checkout stable && git pull && docker compose up -d --build
```

### update.sh

From a git checkout, `update.sh` can update the app. It:

- Backs up current files to a temporary tarball (excluding `.git`, `.env`, storage uploads, logo uploads)
- Fetches origin
- Fast-forward pulls the current branch
- Runs `database/migrate.sh`
- Rebuilds/restarts Docker services
- Removes backup on success; restores backup on failure

Optional supply-chain checks:

| Variable | Effect |
|---|---|
| `UPDATE_EXPECTED_REMOTE` | Require `origin` to match this URL before fetching |
| `UPDATE_EXPECTED_SHA` | Require fetched branch tip to begin with this commit SHA |
| `UPDATE_VERIFY_SIGNATURES=1` | Require updated HEAD commit to have a verifiable Git signature |

These checks are opt-in.

### Home Assistant Add-on

Rebuild the add-on or use the in-app updater inside the container, depending on your deployment workflow.

## Migrations

Database migrations live in `database/migrate.sh` and are designed to be idempotent/safe to re-run. A failed migration should abort startup/update rather than being silently treated as success. Always back up before major updates.