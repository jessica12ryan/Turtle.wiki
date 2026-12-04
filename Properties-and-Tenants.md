**English** | [Français](Properties-and-Tenants-FR) | [Español](Properties-and-Tenants-ES)

# Properties & Tenants

## Properties

Properties are the central records in Turtle. A property can include:

- Name, address, apt/suite, city, province/state, postal/ZIP code, country
- Landlord and optional property manager
- Rent amount and rent due day
- Heating type
- Security deposit
- Listing status (`listed`)
- Ad description for public listings
- Photos (including main photo and sort order)
- Archive status

### Property Access

- Admins can access all properties.
- Landlords and maintenance are scoped by company/staff access rules.
- Property managers are scoped by assigned properties.
- Tenants can view their own tenancy-related property information.

### Property Photos

Property photos are stored as property photo records and files. Photo access and management are controlled by permissions such as `photos.create`, `photos.edit`, `photos.download`, and `photos.delete`.

Public listing photos are only served for listed properties through the listings photo endpoint.

### Listing Fields

For public listings, a property can be marked listed and given an `ad_description`. Placeholders supported in listing descriptions include:

- `{{name}}`
- `{{address}}`
- `{{city}}`
- `{{province}}`
- `{{rent}}`
- `{{heating}}`
- `{{deposit}}`

See [Public Listings & Guest Chats](Public-Listings-and-Guest-Chats).

## Tenants

Tenants are users with tenant role/tenancy associations. Tenancy records (`property_tenant`) track:

- Property and tenant relationship
- Main tenant flag
- Assigned/moved out timestamps
- Lease start/end dates
- Move-out date (scheduled)
- Lease type
- Emergency contact name/phone
- Archive batch metadata

### Scheduled Move-Out

Turtle processes scheduled move-outs periodically (hourly check). When a move-out date is due, the system updates tenancy state accordingly. It also self-heals cases where an archived tenant account still has an active tenancy link.

### Tenant-Only vs Staff+Tenant

A tenant-only user has tenant role and no staff/admin role. Some permissions and UI behavior differ for tenant-only accounts. For example, tenancy residency does not grant staff mutation authority.

### Archiving and Deletion

Tenant/property/ticket/document related records use archive patterns in many areas. Rent history is preserved and attached to the property; historical paid/unpaid records can remain even after tenant deletion, and admins/landlords can exempt periods including historical/vacant ones.