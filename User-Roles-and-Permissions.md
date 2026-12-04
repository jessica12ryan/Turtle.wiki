**English** | [Français](User-Roles-and-Permissions-FR) | [Español](User-Roles-and-Permissions-ES)

# User Roles & Permissions

Turtle uses role-based access control with route middleware and granular, configurable permissions.

## Roles

| Role | Typical scope |
|---|---|
| **Admin** | Unrestricted access across the system; can manage settings and view as other users |
| **Landlord** | Full management of properties, tenants, staff, leases, tickets, rent, applications, and guest chats in scope |
| **Property Manager** | Assigned properties, tenants, tickets, rent, applications, and guest chats in scope |
| **Maintenance** | Ticket-focused access (view, create, assign, update status, comment, upload/download ticket photos) |
| **Tenant** | Own tickets, assigned leases/documents, rent status, resources, and properties in scope |

Users can also have secondary roles; effective permissions are evaluated across effective roles. Admin role grants access.

## Permission Model

- **Route middleware** checks whether a role can access a feature.
- **Resource checks** (`App\Core\Access`) verify that a user can touch a specific record.
- **Permissions mode** can be **default** or **custom** in **Settings → Permissions**.

In custom mode, role permissions are stored in `role_permissions`. If custom mode is enabled, Turtle checks custom role-permission rows and also falls back to defaults as implemented in `user_can()`.

## Default Permission Areas

Default permissions cover areas including:

- Home
- Properties, photos
- Tenants
- Leases/documents
- Tickets (including internal comments, photos, assignment, status)
- Staff
- Resources
- Calendar
- AI Assistant
- Rent and rent payments
- Applications
- Guest chats

Example defaults (high level):

- **Landlord**: broad management access, including archive/restore and most rent/application/guest chat operations.
- **Property Manager**: scoped management for assigned properties; can create rent payments but has fewer archive/restore/delete powers by default.
- **Maintenance**: property/tenant/staff visibility as needed and ticket operations.
- **Tenant**: own tickets, resources, leases/documents access, rent access, and property visibility in scope.

Use **Settings → Permissions** as the authoritative UI for current defaults/overrides in your installation.

## Resource Scoping

Access is not only role-based. Examples:

- **Property access** is scoped by admin/company/property manager assignment and tenant tenancy links.
- **Tenant access** allows admins, self, and staff with access to related properties (with tenant-only restrictions).
- **Staff property mutation** requires staff authority; residency alone is not enough for staff mutations.
- **Guest chats** are scoped to properties the staff member manages.
- **Applications and rent** operations are scoped and permission-gated.

## Impersonation (View As)

Admins can use the View As feature (`/view-as`) to view the app as another user. The router protects impersonation sessions: if the real admin account becomes invalid, or the viewed account becomes unavailable, Turtle safely restores or terminates the session as appropriate.

## Security Notes

- Always assign the least privilege needed.
- Review custom permissions after upgrades, as new permissions/features may be added.
- Tenant accounts should not be given staff roles unless intentionally required.