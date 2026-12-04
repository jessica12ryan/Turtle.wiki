**English** | [Français](Public-Listings-and-Guest-Chats-FR) | [Español](Public-Listings-and-Guest-Chats-ES)

# Public Listings & Guest Chats

## Public Listings

Anonymous visitors see public property listings at `/` (redirected to `/listings` when not signed in). Only properties marked as listed and not archived appear.

Listing cards can show:

- Main property photo
- Property details
- Manager-authored ad description

### Ad Description Placeholders

The property ad description supports placeholders replaced at render time:

- `{{name}}`
- `{{address}}`
- `{{city}}`
- `{{province}}`
- `{{rent}}`
- `{{heating}}`
- `{{deposit}}`

Long descriptions are clamped to three lines with a **See more** control. Properties with multiple photos can show a photo badge and lightbox/gallery behavior. Photo URLs are authorized server-side for listed properties only.

## Guest Chats

Visitors can message the property team from a listing card. This creates a private two-way conversation.

### Privacy and Access Model

- The browser receives a long-lived cookie and a shareable URL.
- The app stores only SHA-256 hashes of access tokens.
- Only someone with the token URL can read the conversation.
- Guests are identified by email address.
- A guest has **one conversation per property**; messaging the same property again appends to that thread.

### Guest Hub

When a guest first writes, they receive a private link and a hub link at `/listings/conversations/{token}`. The hub lists all of that guest's property conversations and works even if browser data is cleared. The "Return to a conversation" panel on `/listings` can email a fresh hub link to the address used.

Issuing another link does not invalidate earlier links; only hashes are stored.

### Staff Inbox

Staff with `guest_chats.access` (landlords, property managers, admins by default) read and reply from **Guest Chats**. Replies are scoped to properties the staff member manages.

Guest chat permissions include:

- `guest_chats.access`
- `guest_chats.archive`
- `guest_chats.restore`
- `guest_chats.delete`

### Notifications

- Every new visitor message creates an in-app notification and email for the assigned property manager only, or landlord fallback when no manager is assigned. Admins are not notified by that specific property-scoped behavior.
- Every staff reply emails the guest with a fresh direct link to the conversation.