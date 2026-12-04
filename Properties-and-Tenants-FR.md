[English](Properties-and-Tenants) | **Français** | [Español](Properties-and-Tenants-ES)

# Propriétés et locataires

## Propriétés

Les propriétés contiennent : nom, adresse, apt/suite, ville, province/état, code postal/ZIP, pays, propriétaire, gestionnaire optionnel, montant du loyer, jour d'échéance, type de chauffage, dépôt de garantie, statut d'annonce, description publicitaire, photos et archivage.

### Accès

- Admins : toutes les propriétés.
- Landlords/maintenance : selon règles d'entreprise/portée staff.
- Property managers : propriétés assignées.
- Locataires : informations liées à leur location.

### Photos

Les photos de propriété ont des permissions dédiées : `photos.create`, `photos.edit`, `photos.download`, `photos.delete`. Les photos des annonces publiques ne sont servies que pour les propriétés listées.

### Champs d'annonce

`ad_description` supporte les placeholders : `{{name}}`, `{{address}}`, `{{city}}`, `{{province}}`, `{{rent}}`, `{{heating}}`, `{{deposit}}`.

## Locataires

Les liens `property_tenant` suivent : locataire principal, dates d'assignation/départ, début/fin de bail, date de départ planifiée, type de bail, contact d'urgence et lot d'archivage.

### Départ planifié

Turtle traite les départs planifiés périodiquement (contrôle horaire) et corrige les liens de location actifs pour les comptes locataires archivés.

### Archivage

L'historique de loyer reste attaché à la propriété. Les paiements/exonérations historiques peuvent être conservés même après suppression d'un locataire, selon les règles métier.