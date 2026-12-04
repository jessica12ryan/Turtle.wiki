[English](Installation) | [Français](Installation-FR) | **Español**

# Instalación

## Requisitos

- **Docker** y Docker Compose (recomendado)
- O **Home Assistant** con soporte de complementos
- Git
- Para desarrollo/pruebas: Docker es requerido para las suites canónicas

## Instalación con Docker

```bash
git clone --branch stable https://github.com/jessica12ryan/Turtle.git
cd Turtle
docker compose up -d --build
open http://localhost
```

Servicios por defecto:

| Servicio | Propósito | Puerto/binding por defecto |
|---|---|---|
| `app` | App web PHP 8.5 + Apache | `80:80` |
| `mysql` | Base de datos MySQL 8.0 | `127.0.0.1:3306:3306` |
| `mailpit` | Captura SMTP + UI web | SMTP `127.0.0.1:1025:1025`, UI `${MAILPIT_UI_BIND:-127.0.0.1}:8025` |

### Datos persistentes

- `mysql-data` — datos MySQL
- `turtle-storage` — archivos subidos

## Asistente de primer inicio

En el primer arranque, Turtle muestra `/setup`.

1. Abra la URL de la app.
2. Elija **Nueva instalación** para configurar el sitio y crear el admin inicial.
3. O elija **Restaurar copia de seguridad** para cargar un `.turtle`.

> La restauración no autenticada `/setup/restore` solo está disponible en una instalación nueva sin cuentas activas. Después, use **Configuración → Copia de seguridad y restauración**.

## Complemento Home Assistant

| Complemento | Canal | Fuente | Stage |
|---|---|---|---|
| **Turtle** | Estable | `turtle-ha/` | Normal |
| **Turtle (Dev)** | Desarrollo | `turtle-ha-dev/` | Experimental, build desde `master` |

Soportan **ingress** y **acceso directo**.

Puertos: `80/tcp` (UI Turtle), `8025/tcp` (UI Mailpit, solo redes privadas).

## Mailpit

- SMTP interno: `mailpit:1025`
- UI: `http://localhost:8025` por defecto

La UI se enlaza a `127.0.0.1` por defecto. Para acceso LAN, configure `MAILPIT_UI_BIND` con la IP LAN del host y recree el contenedor. Nunca use `0.0.0.0`. Si usa un nombre DNS, agréguelo a `MAILPIT_ALLOWED_HOSTS`.

En Home Assistant, Mailpit solo acepta loopback y redes privadas RFC 1918.