**English** | [Français](Development-and-Testing-FR) | [Español](Development-and-Testing-ES)

# Development & Testing

## Local Development

### Docker (recommended)

```bash
git clone https://github.com/jessica12ryan/Turtle.git
cd Turtle
docker compose up -d --build
open http://localhost
```

The first boot presents the setup wizard.

### Mailpit

- UI: `http://localhost:8025`
- SMTP inside Docker network: `mailpit:1025`

Bind Mailpit UI to loopback by default. Only expose it deliberately on a LAN IP if needed, and never bind to `0.0.0.0`.

## Project Structure

```text
www/                  Apache document root — controllers, views, core framework
database/             Schema (schema.sql), seed data (seed.sql), migrations (migrate.sh)
docker/php/           Dockerfile + startup + PHP config
turtle-ha/            Home Assistant production add-on
turtle-ha-dev/        Home Assistant development add-on
docker-compose.yml    Local development environment
tests/                PHPUnit unit/integration tests
e2e/                  Playwright smoke tests
scripts/test.sh       Canonical Docker test runner
```

## CSS & Assets

Tailwind is built ahead of time. The app ships `www/assets/css/turtle.css` and does not download styles/scripts from a CDN at runtime.

After changing classes in `www/Views/` or PHP helpers:

```bash
cd tools && npm install && npm run build:css
```

Commit the regenerated `www/assets/css/turtle.css`. Vendored JavaScript lives in `www/assets/vendor/`.

## Canonical Testing

All automated tests run in Docker for consistency:

```bash
./scripts/test.sh              # PHPUnit (unit + integration) + Playwright E2E
./scripts/test.sh phpunit      # PHPUnit unit + integration
./scripts/test.sh unit         # PHPUnit Unit suite only
./scripts/test.sh integration  # PHPUnit Integration suite only
./scripts/test.sh e2e          # Playwright smoke tests only
```

Equivalent direct commands:

```bash
docker compose -f docker-compose.test.yml run --rm test
docker compose -f docker-compose.e2e.yml run --rm playwright
```

### Test Layers

- **Unit** (`tests/Unit/`) — pure logic; no database.
- **Integration** (`tests/Integration/`) — MySQL-backed; tests are transaction-wrapped/rolled back.
- **E2E** (`e2e/tests/`) — Playwright smoke test covering setup, login, navigation, ticket creation, email/Mailpit, logout/login.

### Test Safety

- Test compose files mount `tests/empty.env` over `.env`.
- Throwaway databases: `turtle_test`, `turtle_migration_test`, `turtle_e2e`.
- Never point tests at the developer's live stack or real `turtle` database.

## Static Analysis

```bash
composer lint
```

This runs PHPStan and PHPCS as configured in `composer.json`.

## Coding Conventions

- Follow existing codebase patterns.
- Use `__()` for user-facing strings and update `en.php`, `fr.php`, `es.php`.
- Use parameterized SQL queries (`?` placeholders).
- Escape output with `h()` in views.
- Call `verify_csrf()` in POST handlers.
- Use `redirectBack()` instead of trusting raw referer redirects.
- Keep Home Assistant ingress compatibility: use `asset()`, `base_url()`, and ingress-aware paths.

## Pull Requests

Before opening a PR:

1. Run relevant tests (`./scripts/test.sh` or targeted suites).
2. Run `php -l` on modified PHP files if appropriate.
3. Update translations for UI strings.
4. Update docs for behavior/config/UI changes.
5. Do not commit secrets or `.env` files.