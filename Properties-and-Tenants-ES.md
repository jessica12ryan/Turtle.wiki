[English](Properties-and-Tenants) | [Français](Properties-and-Tenants-FR) | **Español**

# Propiedades e inquilinos

## Propiedades

Incluyen nombre, dirección, apt/suite, ciudad, provincia/estado, código postal/ZIP, país, propietario, gestor opcional, renta, día de vencimiento, calefacción, depósito, estado de listado, descripción publicitaria, fotos y archivado.

### Acceso

- Admin: todas.
- Landlord/maintenance: según empresa/alcance.
- Property manager: propiedades asignadas.
- Inquilino: información relacionada con su alquiler.

### Fotos

Permisos: `photos.create`, `photos.edit`, `photos.download`, `photos.delete`. Las fotos públicas solo se sirven para propiedades listadas.

### Placeholders de anuncio

`ad_description` soporta `{{name}}`, `{{address}}`, `{{city}}`, `{{province}}`, `{{rent}}`, `{{heating}}`, `{{deposit}}`.

## Inquilinos

`property_tenant` registra inquilino principal, fechas de asignación/salida, inicio/fin de contrato, mudanza programada, tipo de contrato, contacto de emergencia y lote de archivado.

Turtle procesa mudanzas programadas periódicamente y corrige enlaces de inquilinos archivados con tenencia activa. El historial de renta permanece asociado a la propiedad.