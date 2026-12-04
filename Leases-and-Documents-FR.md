[English](Leases-and-Documents) | **Français** | [Español](Leases-and-Documents-ES)

# Baux et documents

Turtle gère les baux et documents téléversés, associés aux propriétés et éventuellement aux locataires.

## Fonctionnalités

- Téléversement de baux/documents
- Auto-titrage et type de document
- Association propriété/locataire
- Consultation/téléchargement selon permissions
- Envoi par courriel avec pièces jointes
- Archivage, restauration, suppression définitive selon permissions

## Permissions

- `leases.access`, `leases.create`, `leases.archive`, `leases.restore`, `leases.delete`
- `documents.download`, `documents.delete`

Les locataires peuvent accéder aux baux/documents assignés lorsqu'ils y sont autorisés.

## Stockage

Les fichiers sont stockés dans le volume `turtle-storage` (Docker). Une sauvegarde complète doit inclure la base de données et le stockage.