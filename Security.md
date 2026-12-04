**English** | [Français](Security-FR) | [Español](Security-ES)

# Security

## Reporting Vulnerabilities

If you discover a security vulnerability, **do not open a public issue**. Email the repository owner directly or use the GitHub Security Advisory tab, as described in `CONTRIBUTING.md`.

## Built-in Security Controls

### Authentication and Sessions

- Session cookies use `HttpOnly`, `SameSite=Lax`, and `Secure` when HTTPS.
- Session idle timeout is enforced (1 hour).
- CSRF protection: POST handlers should call `verify_csrf()`.
- Password reset/onboarding flows are token-based.

### Authorization

- Route middleware enforces auth/guest/role/permission checks.
- Resource-level checks in `App\Core\Access` prevent ID-based unauthorized access.
- Admin-only areas include settings, updates, backups/restores, and impersonation.

### Input/Output Safety

- Views should escape output with `h()`.
- SQL queries use parameterized placeholders (`?`).
- File uploads validate extension and MIME type server-side (`finfo_file()`).
- Filenames in `Content-Disposition` headers should be sanitized.
- `redirectBack()` is used to avoid open redirect issues.

### HTTP and Browser Security

The app sets security headers including:

- `X-Frame-Options: SAMEORIGIN`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: geolocation=(), microphone=(), camera=()`
- `Strict-Transport-Security` when HTTPS
- Content-Security-Policy with per-request nonce, self-hosted assets, and restricted sources

### Network/Outbound Request Safety

Outbound fetches (update checks and NTP) are restricted to public HTTPS endpoints. Plain HTTP, embedded credentials, and private/loopback/link-local addresses are refused, including after redirects.

### Mailpit Exposure

Mailpit UI is loopback-bound by default in Docker. Do not bind to `0.0.0.0`. In HA add-on, Mailpit UI access is restricted to loopback and RFC 1918 private networks.

### Backup/Restore Safety

The unauthenticated setup restore route is only available on a fresh install with no active accounts. After setup, use authenticated Settings → Backup & Restore.

## Operational Recommendations

- Use strong database and admin passwords.
- Keep Docker images and dependencies updated.
- Restrict network exposure of app, database, and Mailpit.
- Use HTTPS in production.
- Review custom permissions and notification settings periodically.
- Back up both database and uploaded storage.