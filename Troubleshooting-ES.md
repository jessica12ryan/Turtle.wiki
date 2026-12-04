[English](Troubleshooting) | [Français](Troubleshooting-FR) | **Español**

# Solución de problemas

## La app no carga

- `docker compose ps`
- `docker compose logs -f app mysql`
- Verificar puerto 80 y salud del contenedor/add-on.

## Problemas de configuración inicial

- Una instalación nueva debe redirigir a `/setup`.
- Revisar migraciones y logs.

## Errores de DB/migraciones

- Verificar salud de MySQL y variables DB.
- Ejecutar `database/migrate.sh` en el entorno adecuado.
- Una migración fallida debe corregirse antes de continuar.

## El correo no se envía

- Revisar SMTP en **Configuración → General**.
- Usar Mailpit en desarrollo.
- Para Gmail OAuth2, verificar redirect URI, credenciales, token/conexión, host/puerto/TLS.

## Mailpit inaccesible

- Bind por defecto `127.0.0.1:8025`.
- Para LAN, definir `MAILPIT_UI_BIND` a IP LAN y recrear contenedor. Nunca `0.0.0.0`.
- Agregar nombre DNS a `MAILPIT_ALLOWED_HOSTS` si aplica.

## 403 / permiso denegado

- Verificar rol/roles efectivos.
- Revisar **Configuración → Permisos**.
- Verificar alcance del recurso (asignación de propiedad, empresa, inquilino, Guest Chats).

## Archivos/uploads faltantes

- Verificar volumen `turtle-storage`.
- Revisar permisos y validación extensión/MIME.
- Las restauraciones deben incluir DB + almacenamiento.

## Alerta de deriva NTP

- Verificar zona horaria y servidor NTP (solo HTTPS público).
- El estado NTP se cachea.

## Pruebas fallando

```bash
./scripts/test.sh
```

Reportar la prueba fallida y primeras líneas de error; no cambiar código de aplicación para pasar pruebas salvo indicación explícita.