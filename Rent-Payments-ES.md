[English](Rent-Payments) | [Français](Rent-Payments-FR) | **Español**

# Pagos de renta

El panel de renta rastrea pagos por propiedad y período.

## Períodos

Un período va desde el **día de vencimiento** de la propiedad hasta el día anterior al siguiente vencimiento. Los pagos usan `period_start`.

## Estados

**Pagado**, **Parcial**, **No pagado**, **Exento**, **Vacante**.

Las propiedades vacantes no esperan pago normal; el historial permanece asociado a la propiedad.

## Exenciones

Admins y landlords pueden eximir períodos, incluidos históricos/vacantes. Se almacenan en `rent_period_exemptions`.

## Permisos

`rents.access`, `rents.payments.create`, `rents.payments.edit`, `rents.payments.archive`, `rents.payments.restore`.