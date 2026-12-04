[English](Messaging-and-Notifications) | [Français](Messaging-and-Notifications-FR) | **Español**

# Mensajería y notificaciones

## Mensajería directa

Mensajería in-app con usuarios en línea, roles principales, mensajes directos, insignias de no leídos, alertas sonoras, límite de frecuencia, activación admin e historial con búsqueda.

La presencia se rastrea en `user_presence`. Las cargas de página actualizan presencia; el polling XHR no debe hacerlo.

## Notificaciones

Turtle soporta notificaciones **in-app** y por **correo**.

Eventos: `ticket_assigned`, `ticket_created`, `ticket_comment`, `new_message`, `ticket_status_updated`, `document_uploaded`, `staff_welcome`, `tenant_welcome`, `password_reset`, `onboarding`, `new_application`, `new_guest_chat`, `guest_chat_reply`.

Los admins configuran modo default/custom y overrides por evento/rol en **Configuración → Notificaciones**.

## Herramientas admin

En **Configuración → Mensajería** se pueden eliminar mensajes, limpiar historial o reiniciar presencia con precaución.