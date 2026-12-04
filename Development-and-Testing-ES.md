[English](Development-and-Testing) | [Français](Development-and-Testing-FR) | **Español**

# Desarrollo y pruebas

## Desarrollo local

```bash
git clone https://github.com/jessica12ryan/Turtle.git
cd Turtle
docker compose up -d --build
open http://localhost
```

## CSS / assets

Tailwind se compila previamente. Después de cambiar clases en `www/Views/` o helpers PHP:

```bash
cd tools && npm install && npm run build:css
```

Haga commit de `www/assets/css/turtle.css`.

## Pruebas canónicas

```bash
./scripts/test.sh              # PHPUnit + Playwright E2E
./scripts/test.sh phpunit
./scripts/test.sh unit
./scripts/test.sh integration
./scripts/test.sh e2e
```

Las pruebas usan bases desechables (`turtle_test`, `turtle_migration_test`, `turtle_e2e`) y montan `tests/empty.env`.

## Análisis estático

```bash
composer lint
```

## Convenciones

- Seguir patrones existentes.
- Usar `__()` y actualizar `en.php`, `fr.php`, `es.php`.
- SQL parametrizado (`?`).
- Escapar con `h()` en vistas.
- `verify_csrf()` en handlers POST.
- `redirectBack()` en lugar de referer crudo.
- Compatibilidad con ingress de Home Assistant.