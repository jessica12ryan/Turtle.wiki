[English](User-Roles-and-Permissions) | [Français](User-Roles-and-Permissions-FR) | **Español**

# Roles y permisos

Turtle usa control de acceso basado en roles con middleware de rutas y permisos granulares configurables.

## Roles

| Rol | Alcance típico |
|---|---|
| **Admin** | Acceso completo; configuración y "View As" |
| **Landlord** | Gestión completa de propiedades, inquilinos, personal, contratos, tickets, renta, solicitudes, chats de visitantes |
| **Property Manager** | Propiedades asignadas, inquilinos, tickets, renta, solicitudes, chats de visitantes |
| **Maintenance** | Acceso centrado en tickets |
| **Tenant** | Sus tickets, contratos/documentos asignados, estado de renta, recursos |

Los usuarios pueden tener roles secundarios; los permisos efectivos se evalúan sobre roles efectivos.

## Modelo de permisos

- Middleware de ruta verifica acceso a la función.
- `App\Core\Access` verifica acceso al registro específico.
- Modo de permisos: **default** o **custom** en **Configuración → Permisos**.

## Permisos por defecto

Cubren inicio, propiedades/fotos, inquilinos, contratos/documentos, tickets, personal, recursos, calendario, asistente IA, renta/pagos, solicitudes y chats de visitantes.

## Alcance de recursos

El acceso depende también de asignación de propiedad, empresa, relación de inquilino o alcance de Guest Chats. La residencia por sí sola no otorga autoridad de mutación de staff.

## Impersonación

Los admins pueden usar `/view-as`. El router protege la sesión si el admin real o la cuenta vista se vuelve inválida.