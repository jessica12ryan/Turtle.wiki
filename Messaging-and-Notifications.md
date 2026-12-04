**English** | [Français](Messaging-and-Notifications-FR) | [Español](Messaging-and-Notifications-ES)

# Messaging & Notifications

## Direct Messaging

Turtle includes an in-app messenger overlay for authenticated users.

Features include:

- Online users and primary roles
- Direct messages between users
- Unread badges
- Sound alerts
- Rate limiting
- Admin toggle to enable/disable messaging
- Searchable conversation history in Settings
- Presence heartbeat and online status tracking

Messaging routes include users, thread, unread, send, and heartbeat endpoints.

## Presence

User presence is tracked in `user_presence`. Regular page loads update presence; XHR polling should not refresh presence so "online" expires after inactivity. When impersonating, the real admin's presence is kept fresh.

## Notifications

Turtle supports both **in-app notifications** and **email notifications**.

### Notification Events

Common events include:

- `ticket_assigned`
- `ticket_created`
- `ticket_comment`
- `new_message`
- `ticket_status_updated`
- `document_uploaded`
- `staff_welcome`
- `tenant_welcome`
- `password_reset`
- `onboarding`
- `new_application`
- `new_guest_chat`
- `guest_chat_reply`

### Defaults and Customization

Admins can configure notification behavior in **Settings → Notifications**:

- Email notification mode: default/custom
- In-app notification mode: default/custom
- Per-event/per-role overrides stored in `notification_events` and `inapp_notification_events`

Property-scoped events like new application/new guest chat/guest chat reply have special recipient logic; for example, guest chat notifications go to the assigned property manager or landlord fallback as described in the app behavior.

## Messenger Admin Tools

In **Settings → Messenger**, admins can manage messaging availability and history. The settings controller includes tools for deleting messenger messages, clearing history, and resetting presence. Use these carefully as they affect communication records/visibility.