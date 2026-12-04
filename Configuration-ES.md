[English](Configuration) | [Français](Configuration-FR) | **Español**

# Configuración

## Variables de entorno / Docker

| Variable | Por defecto | Propósito |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | `root` | Contraseña root MySQL |
| `MYSQL_DATABASE` | `turtle` | Nombre de base de datos |
| `MYSQL_USER` | `turtle` | Usuario DB |
| `MYSQL_PASSWORD` | `turtle` | Contraseña DB |
| `DB_HOST` | `mysql` | Host DB para la app |
| `DB_PORT` | `3306` | Puerto DB |
| `DB_DATABASE` | `turtle` | DB de la app |
| `DB_USERNAME` | `turtle` | Usuario app |
| `DB_PASSWORD` | `turtle` | Contraseña app |

Mailpit: `MAILPIT_UI_BIND` (`127.0.0.1`), `MAILPIT_ALLOWED_HOSTS` (`mailpit`).

## Configuración en la app

Pestañas de Configuración: **General**, **Actualizaciones**, **Permisos**, **Copia de seguridad**, **Registro**, **Restablecer**, **Solicitudes**, **Notificaciones**, **Mensajería**, **Chats de visitantes**, **Asistente IA**.

## Correo / SMTP

Configurar en **Configuración → General** y **Configuración → Notificaciones**. Soporta Mailpit, SMTP personalizado y Gmail OAuth2 (XOAUTH2).

### Gmail OAuth2

1. Cree un OAuth client ID (Web application) en Google Cloud Console.
2. Agregue scope `https://mail.google.com/`.
3. Copie la Redirect URI exacta mostrada en Turtle.
4. Guarde Client ID/Secret.
5. Seleccione **OAuth2 (Google)** y conecte.
6. Host `smtp.gmail.com`, puerto `587` (STARTTLS) o `465` (TLS implícito), contraseña vacía.

## Localización y hora

- Idiomas: inglés, francés, español.
- Zona horaria: global + override por usuario.
- País: Canadá o Estados Unidos.
- NTP: servidor configurable, caché por hora, alerta de desviación.

Las solicitudes salientes NTP/actualizaciones se limitan a endpoints HTTPS públicos; se rechazan HTTP, credenciales embebidas y direcciones privadas/loopback/link-local, incluso tras redirecciones.

## Registro

Configurar nivel de log, retención de logs de actividad y ver logs PHP/Apache/MySQL/MariaDB/actividad.