[English](Public-Listings-and-Guest-Chats) | [Français](Public-Listings-and-Guest-Chats-FR) | **Español**

# Listados públicos y chats de visitantes

## Listados públicos

Los visitantes anónimos ven `/listings`. Solo aparecen propiedades listadas y no archivadas. Las tarjetas muestran foto principal, detalles y descripción publicitaria.

Placeholders de `ad_description`: `{{name}}`, `{{address}}`, `{{city}}`, `{{province}}`, `{{rent}}`, `{{heating}}`, `{{deposit}}`.

Las descripciones largas se limitan a tres líneas con **See more**. Las fotos se sirven solo para propiedades listadas autorizadas.

## Chats de visitantes

Un visitante puede contactar al equipo desde una tarjeta. El navegador recibe una cookie duradera y una URL compartible; la app solo guarda hashes SHA-256 de tokens.

- El visitante se identifica por email.
- **Una conversación por propiedad**; mensajes adicionales se agregan al mismo hilo.
- El enlace hub `/listings/conversations/{token}` lista todas sus conversaciones.
- Emitir un nuevo enlace no invalida los anteriores.

## Bandeja del personal

Usuarios con `guest_chats.access` (landlords, property managers, admins por defecto) responden desde **Guest Chats**, con alcance a propiedades gestionadas.

Permisos: `guest_chats.access`, `guest_chats.archive`, `guest_chats.restore`, `guest_chats.delete`.

## Notificaciones

Cada mensaje nuevo notifica al gestor asignado o al landlord como respaldo. Cada respuesta del staff envía al visitante un correo con un enlace directo fresco.