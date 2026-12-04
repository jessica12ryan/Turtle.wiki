[English](Security) | [Français](Security-FR) | **Español**

# Seguridad

## Reportar vulnerabilidades

No abra un issue público. Contacte al mantenedor o use la pestaña GitHub Security Advisory.

## Controles integrados

- Cookies de sesión `HttpOnly`, `SameSite=Lax`, `Secure` en HTTPS; timeout 1h.
- CSRF con `verify_csrf()`.
- Middleware auth/rol/permiso + controles de recurso `App\Core\Access`.
- SQL parametrizado, escape `h()`, validación extensión+MIME de uploads.
- Cabeceras de seguridad: X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, HSTS en HTTPS, CSP con nonce.
- Fetch salientes (NTP/actualizaciones) limitados a endpoints HTTPS públicos; se rechazan HTTP, credenciales embebidas y direcciones privadas/loopback/link-local.
- Mailpit enlazado a loopback por defecto; nunca exponer en `0.0.0.0`.
- Restauración setup no autenticada solo en instalación nueva sin cuentas activas.

## Recomendaciones

Usar HTTPS, contraseñas fuertes, restringir exposición de red, actualizar imágenes/dependencias, respaldar DB + almacenamiento.