**English** | [Français](Leases-and-Documents-FR) | [Español](Leases-and-Documents-ES)

# Leases & Documents

Turtle manages leases and general documents as uploaded records associated with properties and optionally tenants.

## Features

- Upload lease/document files
- Auto-titling/document metadata
- Document type support
- Associate documents with property and tenant where applicable
- Download/view documents based on permissions
- Email documents with attachments
- Archive, restore, and hard delete (permission-dependent)

## Permissions

Relevant permissions include:

- `leases.access`
- `leases.create`
- `leases.archive`
- `leases.restore`
- `leases.delete` (hard delete route is guarded by `perm:leases.delete`)
- `documents.download`
- `documents.delete`

Tenants can access their assigned leases/documents and download documents when permitted.

## Document Lifecycle

Typical lifecycle:

1. Staff member with permission uploads a document/lease.
2. Document is available to authorized users.
3. Document can be archived/restored depending on permissions.
4. Hard delete permanently removes it when allowed.

## Emailing Documents

Turtle includes a lightweight SMTP client. Documents can be emailed with attachments through the app's mail workflows, subject to configured SMTP and user permissions.

## Storage

Uploaded files are stored in persistent storage (`turtle-storage` volume in Docker). Ensure backups include storage and database for a complete restore.

See [Backup, Restore & Updates](Backup-Restore-and-Updates).