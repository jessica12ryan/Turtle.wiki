**English** | [Français](Tickets-FR) | [Español](Tickets-ES)

# Tickets

Maintenance tickets track issues reported for properties and managed by staff/tenants depending on permissions.

## Ticket Capabilities

- Create tickets
- View ticket details
- Assign tickets
- Update status
- Comment on tickets
- Add internal comments (staff permission)
- Upload and download ticket files/photos
- Archive, restore, delete
- Restore conflict resolution

## Permissions

Ticket-related permissions include:

- `tickets.access`
- `tickets.create`
- `tickets.assign`
- `tickets.update_status`
- `tickets.comment`
- `tickets.internal_comment`
- `tickets.upload_photos`
- `tickets.download_photos`
- `tickets.archive`
- `tickets.restore`
- `tickets.delete`

## Comments and Files

Tickets support comments and file attachments. `ticket_comments` includes an `is_system` flag and `is_internal` support; `ticket_files` can be linked to tickets and optionally comments.

Internal comments should only be visible/usable by users with `tickets.internal_comment`.

## Archive / Restore

Tickets can be archived and restored. Restore may involve conflict resolution; the app has routes for restore conflict and restore resolve.

## Notifications

Ticket events can trigger email and/or in-app notifications, depending on notification settings:

- Ticket assigned
- Ticket created
- Ticket comment
- Ticket status updated

See [Messaging & Notifications](Messaging-and-Notifications).