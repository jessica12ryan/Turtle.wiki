**English** | [Français](Troubleshooting-FR) | [Español](Troubleshooting-ES)

# Troubleshooting

## App Does Not Load

- Check containers: `docker compose ps`
- Check logs: `docker compose logs -f app mysql`
- Confirm port 80 is not already in use.
- If using Home Assistant ingress, confirm add-on ingress is enabled and app is healthy.

## First Boot / Setup Issues

- Fresh install should route to `/setup`.
- If the database is partially initialized, check migration logs and `storage` markers.
- For E2E/testing, `TURTLE_FORCE_MIGRATIONS=1` forces schema application on fresh DB.

## Database / Migration Errors

- Check MySQL container health.
- Verify DB env vars (`DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).
- Run `database/migrate.sh` in the appropriate environment.
- Migration failures should be treated as fatal; fix the reported SQL/error before continuing.

## Email Not Sending

- Check **Settings → General** SMTP configuration.
- Use Mailpit in development to confirm app-generated mail.
- For Gmail OAuth2, verify redirect URI, client ID/secret, refresh token/connection, and SMTP host/port/TLS settings.
- Check activity/application logs and PHP logs in **Settings → Logging**.

## Mailpit UI Not Reachable

- Default bind is `127.0.0.1:8025`.
- To access from another LAN device, set `MAILPIT_UI_BIND` to the host LAN IP and recreate container.
- Do not set `MAILPIT_UI_BIND` to `0.0.0.0`.
- If using a DNS name, add it to `MAILPIT_ALLOWED_HOSTS`.

## Permission Denied / 403

- Confirm the user's role and effective roles.
- Check **Settings → Permissions** for custom overrides.
- Check resource scoping: property manager assignment, company membership, tenancy relationship, or guest chat property scope may block access.

## Missing Files / Upload Issues

- Confirm `turtle-storage` volume is mounted/persisted.
- Check file permissions in storage.
- Verify upload passed extension and MIME validation.
- Restore backups must include both DB and storage.

## Time / NTP Drift Warning

- Check **Settings → General** timezone and NTP server.
- NTP server must be a public HTTPS endpoint.
- NTP status is cached hourly; check last check/status in settings/dashboard behavior.

## Tests Failing

Use the canonical Docker runner:

```bash
./scripts/test.sh
```

If a specific layer fails:

```bash
./scripts/test.sh unit
./scripts/test.sh integration
./scripts/test.sh e2e
```

Do not change application code to make tests pass unless explicitly asked; report the failure with the failing test and first error lines.