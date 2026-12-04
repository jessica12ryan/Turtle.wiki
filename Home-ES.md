[English](Home) | [Français](Home-FR) | **Español**

# Wiki de Turtle

Turtle es un portal autoalojado de gestión de inquilinos para administrar propiedades de alquiler, inquilinos, contratos, tickets de mantenimiento, pagos de renta, solicitudes de alquiler y comunicaciones. Está construido con PHP 8.2+ y un pequeño framework personalizado en `www/Core/`, y se ejecuta como stack Docker o complemento de Home Assistant.

## Enlaces rápidos

| Inicio | Operación | Desarrollo |
|---|---|---|
| [Instalación](Installation-ES) | [Copia de seguridad, restauración y actualizaciones](Backup-Restore-and-Updates-ES) | [Desarrollo y pruebas](Development-and-Testing-ES) |
| [Configuración](Configuration-ES) | [Seguridad](Security-ES) | [Solución de problemas](Troubleshooting-ES) |
| [Roles y permisos](User-Roles-and-Permissions-ES) | [Asistente de IA](AI-Assistant-ES) | [Repositorio](https://github.com/jessica12ryan/Turtle) |

## Funcionalidades principales

- **Propiedades** — Detalles, fotos, calefacción, depósitos, estado de listado y descripción publicitaria.
- **Inquilinos** — Inquilino principal/secundario, fechas de contrato, mudanza programada y archivado automático.
- **Contratos y documentos** — Carga, auto-título, tipos de documento, envío por correo y archivado/restauración.
- **Tickets de mantenimiento** — Crear, asignar, comentar, estado, adjuntos, archivado/restauración con resolución de conflictos.
- **Panel de renta** — Seguimiento por período de pago, estados, exenciones e historial conservado.
- **Solicitudes de alquiler** — Formulario público, revisión y conversión a inquilino.
- **Listados públicos y chats de visitantes** — Tarjetas públicas, conversaciones privadas y bandeja Guest Chats.
- **Mensajería y notificaciones** — Mensajes directos, insignias, preferencias de notificación email/in-app y controles admin.
- **Calendario y recursos** — Fechas clave y enlaces compartidos.
- **Asistente de IA** — Consultas en lenguaje natural habilitadas por admin, con pseudonimización de identificadores.
- **Copia de seguridad y restauración** — Respaldo completo en formato `.turtle`.
- **Localización** — Inglés, francés y español; zona horaria/país y preferencias por usuario.

## Arquitectura

| Componente | Propósito |
|---|---|
| `www/` | Raíz Apache: controladores, vistas, framework, assets, idiomas |
| `www/Core/` | Framework personalizado: Router, Auth, Database, View, Access, Mailer, Logger, etc. |
| `database/` | `schema.sql`, `seed.sql`, `migrate.sh` |
| `docker/php/` | Imagen PHP/Apache, config PHP, script de inicio |
| `turtle-ha/` | Complemento Home Assistant producción |
| `turtle-ha-dev/` | Complemento Home Assistant desarrollo |
| `tests/` | Pruebas PHPUnit unitarias e integración |
| `e2e/` | Pruebas smoke Playwright |

## Stack Docker por defecto

- **app** — PHP 8.5 + Apache
- **mysql** — MySQL 8.0 con volumen `mysql-data`
- **mailpit** — Captura SMTP local e interfaz web

Ver [Instalación](Installation-ES) y [Configuración](Configuration-ES).