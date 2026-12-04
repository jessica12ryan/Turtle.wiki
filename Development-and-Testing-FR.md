[English](Development-and-Testing) | **Français** | [Español](Development-and-Testing-ES)

# Développement et tests

## Développement local

```bash
git clone https://github.com/jessica12ryan/Turtle.git
cd Turtle
docker compose up -d --build
open http://localhost
```

## CSS / assets

Tailwind est précompilé. Après modification de classes dans `www/Views/` ou helpers PHP :

```bash
cd tools && npm install && npm run build:css
```

Commiter `www/assets/css/turtle.css`.

## Tests canoniques

```bash
./scripts/test.sh              # PHPUnit + Playwright E2E
./scripts/test.sh phpunit
./scripts/test.sh unit
./scripts/test.sh integration
./scripts/test.sh e2e
```

Les tests utilisent des bases jetables (`turtle_test`, `turtle_migration_test`, `turtle_e2e`) et montent `tests/empty.env`.

## Analyse statique

```bash
composer lint
```

## Conventions

- Suivre les patterns existants.
- Utiliser `__()` et mettre à jour `en.php`, `fr.php`, `es.php`.
- Requêtes SQL paramétrées (`?`).
- Échapper avec `h()` dans les vues.
- `verify_csrf()` dans les handlers POST.
- `redirectBack()` au lieu de referer brut.
- Compatibilité ingress Home Assistant.