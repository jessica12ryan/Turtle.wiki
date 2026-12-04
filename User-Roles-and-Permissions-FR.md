[English](User-Roles-and-Permissions) | **Français** | [Español](User-Roles-and-Permissions-ES)

# Rôles et permissions

Turtle utilise un contrôle d'accès basé sur les rôles, avec middleware de routes et permissions granulaires configurables.

## Rôles

| Rôle | Portée typique |
|---|---|
| **Admin** | Accès complet ; gestion des paramètres et fonction "View As" |
| **Landlord** | Gestion complète des propriétés, locataires, personnel, baux, tickets, loyers, demandes, discussions visiteurs |
| **Property Manager** | Propriétés assignées, locataires, tickets, loyers, demandes, discussions visiteurs |
| **Maintenance** | Accès centré sur les tickets (voir, créer, assigner, statut, commenter, pièces jointes) |
| **Tenant** | Ses tickets, baux/documents assignés, statut de loyer, ressources |

Les utilisateurs peuvent avoir des rôles secondaires ; les permissions effectives sont évaluées sur les rôles effectifs. Le rôle admin accorde l'accès.

## Modèle de permissions

- Le **middleware de route** vérifie l'accès à une fonctionnalité.
- Les contrôles de ressource (`App\Core\Access`) vérifient l'accès à un enregistrement précis.
- Le mode de permissions peut être **default** ou **custom** dans **Paramètres → Autorisations**.

## Domaines de permissions

Permissions par défaut couvrent : accueil, propriétés/photos, locataires, baux/documents, tickets (dont commentaires internes), personnel, ressources, calendrier, assistant IA, loyers/paiements, demandes, discussions visiteurs.

Exemples :
- **Landlord** : gestion large, y compris archivage/restauration.
- **Property Manager** : gestion des propriétés assignées ; peut créer des paiements de loyer mais moins d'actions de suppression/restauration par défaut.
- **Maintenance** : opérations sur tickets.
- **Tenant** : accès à ses tickets, ressources, baux/documents, loyer.

## Portée des ressources

L'accès dépend aussi de la portée : assignation de propriété, appartenance à l'entreprise, lien de location, ou portée des Guest Chats. La résidence seule ne donne pas d'autorité de mutation staff sur une propriété.

## Impersonation (View As)

Les admins peuvent utiliser `/view-as` pour voir l'application comme un autre utilisateur. Le routeur sécurise la session si le compte admin réel ou le compte consulté devient invalide.