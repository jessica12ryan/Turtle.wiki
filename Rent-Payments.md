**English** | [Français](Rent-Payments-FR) | [Español](Rent-Payments-ES)

# Rent Payments

The Rent Dashboard tracks rent by property and pay period.

## How Rent Periods Work

Rent is tracked by a defined pay period: from the property's **rent due day** through the day before the next due day. Payments have a `period_start` to associate them with the correct period.

The migration/backfill logic assigns historical payments to periods based on payment date and property rent due day, preserving past period status.

## Statuses

Rent periods/status displays include:

- **Paid**
- **Partial**
- **Unpaid**
- **Exempt**
- **Vacant**

Vacant properties are not listed as expecting payment in the normal way; their history remains attached to the property.

## Exemptions

Admins and landlords can mark periods as exempt. Exemptions can be used for periods including historical and vacant ones, to record that no payment is expected.

Exemption records are stored in `rent_period_exemptions` with period start, reason, and marker.

## Payments

Payment records include amount, payment date, period start, method, reference, notes, security deposit flag, recorder, and archive metadata. Payments are linked to property/tenancy context and keep property history durable.

Rent history is designed to remain attached to the property, not just a tenancy that may later be deleted. Payment records can retain property and tenant name snapshot information.

## Permissions

Rent permissions include:

- `rents.access`
- `rents.payments.create`
- `rents.payments.edit`
- `rents.payments.archive`
- `rents.payments.restore`

By default, landlords have broad rent payment management; property managers can access rent and create payments. Tenants have rent access for their own visibility. Use Settings → Permissions for exact configured behavior.