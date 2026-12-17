
# AutoLoc - Fetch and Cascade Strategies

## JPA Associations

| Association | Fetch | Cascade | Justification |
|---|---|---|---|
| Contract - Payment | LAZY | ALL + orphanRemoval | Payments depend on the contract lifecycle. |
| Agency - Vehicle | LAZY | None | Vehicles have an independent lifecycle. |
| Agency - Employee | LAZY | None | Employees should not be automatically deleted. |
| Vehicle - Equipment | LAZY | None | Equipment can be shared by multiple vehicles. |
| Customer - Reservation | LAZY | PERSIST | New reservations can be persisted with the customer. |
| Reservation - Vehicle | LAZY | None | Vehicles exist independently of reservations. |
| Reservation - Contract | LAZY | ALL | The contract depends on the reservation. |
| Vehicle - Maintenance | LAZY | PERSIST | New maintenance records can be persisted with the vehicle. |

## Fetch Strategy

LAZY loading is used to avoid unnecessary database
queries and improve application performance.

EAGER loading retrieves associated entities when
the parent entity is loaded.

## Owning Side

The owning side manages the foreign key or join table.
The inverse side uses mappedBy to reference the owning
side and avoid redundant associations.

## Orphan Removal

Orphan removal deletes a payment when it is removed
from its contract's collection.

## Database Schema

The application contains nine domain entities and
one join table named vehicle_equipment.
