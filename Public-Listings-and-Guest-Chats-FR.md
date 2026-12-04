[English](Public-Listings-and-Guest-Chats) | **Français** | [Español](Public-Listings-and-Guest-Chats-ES)

# Annonces publiques et discussions visiteurs

## Annonces publiques

Les visiteurs anonymes voient `/listings`. Seules les propriétés listées et non archivées apparaissent. Les cartes affichent photo principale, détails et description publicitaire.

Placeholders `ad_description` : `{{name}}`, `{{address}}`, `{{city}}`, `{{province}}`, `{{rent}}`, `{{heating}}`, `{{deposit}}`.

Les descriptions longues sont limitées à trois lignes avec **See more**. Les photos sont servies uniquement pour les propriétés listées autorisées.

## Discussions visiteurs (Guest Chats)

Un visiteur peut contacter l'équipe depuis une carte. Le navigateur reçoit un cookie durable et une URL partageable ; l'app ne stocke que des hashs SHA-256 des jetons.

- Un visiteur est identifié par son email.
- **Une conversation par propriété** ; un nouveau message sur la même propriété s'ajoute au fil.
- Un lien hub `/listings/conversations/{token}` liste toutes les conversations du visiteur.
- L'émission d'un nouveau lien n'invalide pas les anciens.

## Boîte de réception staff

Les utilisateurs avec `guest_chats.access` (landlords, property managers, admins par défaut) répondent depuis **Guest Chats**, avec portée limitée aux propriétés gérées.

Permissions : `guest_chats.access`, `guest_chats.archive`, `guest_chats.restore`, `guest_chats.delete`.

## Notifications

Chaque nouveau message visiteur notifie le gestionnaire assigné, ou le landlord en fallback. Les réponses staff envoient un courriel au visiteur avec un lien direct frais.