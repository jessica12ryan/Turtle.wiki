[English](Messaging-and-Notifications) | **Français** | [Español](Messaging-and-Notifications-ES)

# Messagerie et notifications

## Messagerie directe

Messagerie in-app avec utilisateurs en ligne, rôles principaux, messages directs, badges non lus, alertes sonores, limitation de débit, activation admin et historique consultable.

La présence est suivie dans `user_presence`. Les chargements de page mettent à jour la présence ; le polling XHR ne doit pas la rafraîchir.

## Notifications

Turtle supporte notifications **in-app** et **courriel**.

Événements : `ticket_assigned`, `ticket_created`, `ticket_comment`, `new_message`, `ticket_status_updated`, `document_uploaded`, `staff_welcome`, `tenant_welcome`, `password_reset`, `onboarding`, `new_application`, `new_guest_chat`, `guest_chat_reply`.

Les admins configurent le mode default/custom et les overrides par événement/rôle dans **Paramètres → Notifications**.

## Outils admin messagerie

Dans **Paramètres → Messagerie**, les admins peuvent supprimer des messages, effacer l'historique ou réinitialiser la présence. Utiliser avec prudence.