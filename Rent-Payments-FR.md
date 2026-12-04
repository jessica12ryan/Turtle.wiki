[English](Rent-Payments) | **Français** | [Español](Rent-Payments-ES)

# Paiements de loyer

Le tableau de bord des loyers suit les paiements par propriété et par période.

## Périodes

Une période va du **jour d'échéance** de la propriété jusqu'à la veille du prochain jour d'échéance. Les paiements ont un `period_start` pour les associer à la bonne période.

## Statuts

- **Payé**
- **Partiel**
- **Impayé**
- **Exonéré**
- **Vacant**

Les propriétés vacantes n'attendent pas de paiement normal, mais l'historique reste attaché à la propriété.

## Exonérations

Les admins et landlords peuvent marquer des périodes comme exonérées, y compris historiques/vacantes. Les enregistrements sont dans `rent_period_exemptions`.

## Paiements

Les paiements incluent montant, date, période, méthode, référence, notes, indicateur dépôt de garantie, enregistreur et métadonnées d'archivage. L'historique est conçu pour rester attaché à la propriété.

## Permissions

`rents.access`, `rents.payments.create`, `rents.payments.edit`, `rents.payments.archive`, `rents.payments.restore`.