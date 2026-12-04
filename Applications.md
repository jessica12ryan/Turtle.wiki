**English** | [Français](Applications-FR) | [Español](Applications-ES)

# Applications

Turtle supports public tenancy applications and a staff review workflow.

## Public Submission

When enabled/configured, anonymous users can access the public application form:

- `GET /applications/create`
- `POST /applications`
- `GET /applications/thank-you`

The public application flow allows prospects to submit tenancy applications without being logged in.

## Staff Review

Authorized staff can review applications in the authenticated applications area. Routes support:

- Listing and viewing applications
- Updating notes
- Updating status
- Converting application to tenant
- Archiving/restoring/deleting applications
- Serving application photos securely

## Permissions

Application permissions include:

- `applications.view`
- `applications.edit`
- `applications.archive`
- `applications.restore`
- `applications.delete`

## Conversion to Tenant

Staff with edit permission can convert an application to a tenant. The conversion flow can offer vacant properties in scope, including properties not currently listed.

## Notifications

New application events can trigger email/in-app notifications according to notification settings. The default notification map includes `new_application` for property managers/admins as configured.

## Settings

Application-related behavior is managed in **Settings → Applications** and **Settings → Notifications**. The `applications_enabled` setting controls public availability.