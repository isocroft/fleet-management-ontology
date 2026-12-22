# Fleet Management Ontology

An ontology map showing the properties and relationships between companies, tricycles, riders, fleet owners and fleet managers in a fleet management system.

It is a set of YAML and MERMAID files. Each YAML file describing one entity or one enum, and together they define the shape of the domain.

## What is an ontology?

An ontology is a written-down description of **what exists in a domain and how those things relate to each other**. It answers questions like _what is a rider?_, _can the same person be both an owner and a rider?_, and _how does a tricycle end up with a rider?_ It does this in a form precise enough for a machine to read, and plain enough for a person to read too.

It is not a database schema. A schema is about storage: tables, columns, indexes. An ontology is about **meaning**: it describes the domain itself, independent of where the data eventually lives. From these files you could build a Postgres database, a REST API, or a set of TypeScript types, and all three would agree with each other because they came from the same description.

That is the point of writing one: the rules of the business live in a single place that everyone (engineers, product, and future you) can read, instead of being scattered across code, migrations and people's heads.

### The building blocks

| Term             | What it means                                        | Example here                                                     |
| ---------------- | ---------------------------------------------------- | -----------------------------------------------------------------|
| **Entity**       | A kind of thing that exists in the domain            | `Rider`, `Tricycle`, `Company`                                   |
| **Property**     | A fact stored on the entity itself                   | `Tricycle.license_plate_number` is a _string_                    |
| **Relationship** | A link from one entity to another                    | `Tricycle.property_of` points at a `Company`                     |
| **Cardinality**  | How many things are allowed at the far end of a link | `one`, `zero..one`, `many`                                       |
| **Enum**         | A fixed list of allowed values for a property        | `TricycleCondition`: _operable_, _needs_repair_, _fully_damaged_ |

### Reading cardinality

Cardinality is worth reading closely, because most of the model's rules live there:

- **`one`**: exactly one, and it is required. `Tricycle.property_of → Company (one)` means every tricycle belongs to a company. There is no such thing as an unowned tricycle here.
- **`zero..one`**: at most one, and it is optional. `Rider.works_for → Company (zero..one)` means a rider may currently be between jobs.
- **`many`**: any number, including none. `Company.owns → Tricycle (many)`.

### Relationships are written from both sides

Most links appear twice, once on each entity. `Company.owns → Tricycle (many)` and `Tricycle.property_of → Company (one)` are the same link seen from opposite ends. Reading both gives you the full rule: **a company has many tricycles, and each tricycle belongs to exactly one company.**

The sections below list each entity's properties and the relationships that start from it.

## Layout

```
ontology.yml                the root manifest: lists every entity and enum
blueprint.apib              the root blueprint: depicts the shape of every public-facing API
context_map.mermaid         the map of every bounded context (or vertical slice)
relationship_map.mermaid    the map of the relationship between all entities
entities/                   one file per entity
enum/                       one file per enum
```

## The core idea behind this ontology

A **Person** is just a human being and their contact details. Being a _rider_, a _fleet owner_, or a _fleet manager_ is a separate thing a person can be.

A person could be any of those, several of them, or none. So `Rider`, `FleetOwner` and `FleetManager` are their own entities, each pointing back at the person they are (`is`), and each carrying its own status. This is why one person can own a company and also ride for another, without either role interfering with the other.

The **Company** is what ties the operation together. A fleet owner does not own tricycles directly. They own companies, and the company holds the fleet and the riders. A fleet manager runs the company day to day and is the one who assigns tricycles to riders.

```
FleetOwner ──owns──▶ Company ──owns────▶ Tricycle
                        |   \──employer_of──▶ Rider
                        │
                   employer_of
                        │
                        ▲ 
                   FleetManager ──assigns──▶ Assignment
```

## Entities

### Person

A person's information. A person could be a rider and/or fleet owner and/or fleet manager.

| Property     | Type   |        |
| ------------ | ------ | ------ |
| id           | uuid   | unique |
| first_name   | string |        |
| last_name    | string |        |
| email        | string | unique |
| phone_number | string | unique |
| address      | string |        |

- `can_be_basic_employee` → **Rider** (zero..one) `in_service_of` → **Company** (zero..one)
- `can_be_owner` → **FleetOwner** (zero..one) `in_service_of` → **Company** (many)
- `can_be_manager_employee` → **FleetManager** (zero..one) `in_service_of` → **Company** (zero..one)

### FleetOwner

The owner of one or more fleet companies.

| Property | Type             |        |
| -------- | ---------------- | ------ |
| id       | uuid             | unique |
| status   | FleetOwnerStatus |        |

- `is` → **Person** (one)
- `owns` → **Company** (many)

A fleet owner reaches tricycles and riders only through the companies they own.

### FleetManager

Manages the fleet and riders of a company on behalf of the fleet owner.

| Property | Type               |        |
| -------- | ------------------ | ------ |
| id       | uuid               | unique |
| status   | FleetManagerStatus |        |

- `is` → **Person** (one)
- `works_for` → **Company** (zero..one)
- `assigns` → **Assignment** (many) `in_service_of` → **Company** (one)
- `manages` → **Tricycle** (many) `in_service_of` → **Company** (one)
- `manages` → **Rider** (many) `in_service_of` → **Company** (one)

### Company

A business that manages tricycle fleets, owned by the fleet owner and managed by a fleet manager on behalf of the fleet owner.

| Property | Type          |        |
| -------- | ------------- | ------ |
| id       | uuid          | unique |
| name     | string        |        |
| status   | CompanyStatus |        |

- `property_of` → **FleetOwner** (one)
- `employer_of` → **FleetManager** (zero..one) `in_service_of` → #self
- `owns` → **Tricycle** (many)
- `employer_of` → **Rider** (many) 
- `utilizes_process` → **Assignment** (many) `in_service_of` → #self

### Rider

A rider is a person that is employed by a fleet company. A rider can be employed by just one company and is assigned to a tricycle for a period.

| Property | Type        |        |
| -------- | ----------- | ------ |
| id       | uuid        | unique |
| state    | RiderState  |        |

- `is` → **Person** (one)
- `operates` → **Tricycle** (one) `in_service_of` → **Assignment** (one)
- `works_for` → **Company** (zero..one)
- `utilized_for` → **Assignment** (many) `in_service_of` → **Company** (one)
- `managed_by` → **FleetManager** (one) `in_service_of` → **Company** (one)

### Tricycle

A tricycle belongs to a company's fleet and is assigned to riders over time.

| Property                        | Type                |                                         |
| ------------------------------- | ------------------- | --------------------------------------- |
| id                              | uuid                | unique                                  |
| license_plate_number            | string              | unique                                  |
| vehicle_identificationn_number  | string              | unique                                  |
| capacity_kg                     | double              | what is the load capacity               |
| state                           | TricycleState       | what is the service state               |
| condition                       | TricycleCondition   | what is the mechanical health           |
| fuel_type                       | TricycleEnergySource| what energy source does it use for power|

The **status** and **condition** are separate on purpose, because a tricycle can be in concurrent states. 
For example, a tricycle can be `in_service` and `needs_repair` at the same time. A tricycle can also
be in `impounded` and `fully_damaged` OR `idle` and `operable` at the same time. Yet, a tricycle cannot be `in_service` and `fully_damaged`.

A combination of the **status** and the **condition** (as concurrent states) determine the availability of a tricycle (vehicle)

- `property_of` → **Company** (one)
- `operated_by` → **Rider** (one) `in_service_of` → **Assignment** (one)
- `utilized_for` → **Assignment** (many) `in_service_of` → **Company** (one)
- `managed_by` → **FleetManager** (one) `in_service_of` → **Company** (one)

### Assignment

Assignment links a company's tricycle to one of its riders at a point in time. A rider can only be assigned to one tricycle at a time. An assignment is `assinged_by` the fleet manager of the fleet owner. It is meant to serve as audit data in the future.

| Property   | Type            |                                             |
| ---------- | --------------- | ------------------------------------------- |
| id         | uuid            | unique                                      |
| starts_at  | datetime        | `not null`                                  |
| ends_at    | datetime        | `null` means the assignment is still valid  |
| phase      | AssignmentPhase |                                             |

- `utilizes` → **Rider** (one) `in_service_of` → **Company** (one)
- `property_of` → **Company** (one)
- `utilizes` → **Tricycle** (one) `in_service_of` → **Company** (one)
- `assigned_by` → **FleetManager** (one) `in_service_of` → **Company** (one)

Because a rider and a tricycle each have **many** assignments, this entity is what gives the model history: you can see who rode which tricycle, when, and who assigned it.

## Enums

| Enum                 | Values                                        |
| -------------------- | --------------------------------------------- |
| RiderNotice          | active, inactive, suspended                   |
| RiderState           | booked, busy, idle                            |
| FleetOwnerStatus     | active, inactive, suspended                   |
| FleetManagerStatus   | active, inactive, suspended                   |
| CompanyStatus        | active, shutdown                              |
| TricycleState        | in_service, idle, impounded, retired          |
| TricycleCondition    | operable, needs_repair, fully_damaged         |
| TricycleEnergySource | petrol, diesel, electric                      |
| AssignmentPhase      | on_trip, queued, stalled                      |
| AssignmentState      | expired, valid, indeterminate.                |
| TripStatus           | scheduled, in_progress, cancelled, completed  |
| ConsignmentType      | liquid, solid, gaseous                        |

## The Relationship Map

```mermaid
erDiagram
    Person         ||--o| Rider       : can_be_basic_employee
    Person         ||--o| FleetOwner  : can_be_owner
    Person         ||--o| FleetManager: can_be_manager_employee
    Person         ||--o| Customer    : can_be_customer_user
    FleetOwner     ||--o{ Company     : owns
    FleetManager   ||--o| Company     : employed_by
    Company        ||--o{ Tricycle    : owns
    Company        |o--o{ Rider       : employer_of
    Rider          ||--o{ Assignment  : utilized_for
    Tricycle       ||--o{ Assignment  : utilized_for
    FleetManager   ||--o{ Assignment  : assigns
    FleetManager   ||--o{ Trip : schedules
    Customer       ||--o{ DispatchRequest : creates
    DispatchRequest||--o{ Trip : utilized_for
    Assignment     ||--o{ Trip : utilized_for 
```

## The Context Map

```mermaid
graph TD
    subgraph fleet [Fleet Operation Context]
        D[Rider Entity]
        V[Vehicle / Tricycle Entity]
        A[Assignment Aggregate]
    end 

    subgraph telematics [Telematics Aggregation Context]
        GT[GPS Tracking Stream Entity]
        RT[Route Telemetry Log Aggregate]
    end

    subgraph maintenance [Fleet Maintenance Context]
        ISR[Inspection Service Request Entity]
        WO[Work Order Log Aggregate]
    end

    subgraph dispatch [Dispatch Fulfillment Context]
        DR[Dispatch Request Entity]
        RP[Route Plan Entity]
        TR[Trip Aggregate]
    end

    %% Clean connection syntax using short IDs
    dispatch -->|Creates And Updates Assignments On-Demand & Updates Rider Availability| fleet
    telematics -->|Tracks Telemetry Data For All Valid Assignments| fleet
    telematics -->|Update Trip Status Using Incoming Telemetry Data| dispatch
    maintenance -->|Updates Vehicle Availability| fleet
```

## Context Mapping & Strategic Bounded Contexts

>The domain model is broken up into distinct modules (or vertical slices) based on:

1. **Data**: Data schema (or database table) definitions tied directly to specific workflows/use cases.

2. **Interaction**: API endpoint boundaries aligned with actors and allowed (i.e. access-controlled) operations.

3. **Context**: Isolation of related entity concepts operating under distinct business rules for different actors.

- Ask "if rule X fails in action Z, must preceeding action Y roll back immediately?"
- Ask "What pieces of data must be immediately consistent together?"

>Creating the right boundaries and models starts exclusively from the data layer based on:

- **Actions**: Every and all tasks that users can legitimately/securely perform.
- **Workflows**: A set of actions in a specific order by a specific actor.
- **Actors**: All users acting within specific access-controlled roles.
- **Use Cases**: An action within a workflow performed durably in a specific access-controlled role.

## Core Building Blocks: Actors

>Primary Domain Actors (for RBAC, ABAC, ReBAC)

- Fleet Manager (`ACTOR_MANAGER`): Manages trip schedules, routes, vehicle assignments, and real-time trip monitoring.

- Fleet Rider (`ACTOR_RIDER`): Executes assigned trips, submits vehicle inspection logs, and updates live location/status.

- Maintenance Technician (`ACTOR_TECH`): Conducts inspections, executes work orders, logs maintenance costs, and manages vehicle service status.

- Fleet Super (`ACTOR_ADMIN`): Oversees fleet registration, user role access control, driver registration/licensing records, and overall fleet system configurations.

- Fleet Client (`ACTOR_CUSTOMER`): Creates dispatch requests and uses a `tracking_id` to ensure service completion.

## Core Building Blocks: Actions

>Primary Domain Actions (Grouped By Boundary)

#### Fleet Operations: Module/Boundary 1 (`/api/v1/fleet`)

>Register Vehicle
- HTTP Method & Path: `POST /api/v1/fleet/vehicles`
- Actor: `ACTOR_ADMIN`, `ACTOR_MANAGER`
- Request Structure: `{
  "vehicle_identification_number": "1HGCR2F83HA000000",
  "license_plate": "ABC-123RT",
  "year": 2023,
  "capacity_kg": 25000.00,
  "fuel_type": "diesel",
  "build_type": "tricycle"
}`
- Response Structure: `{
  "id": "1bef-987a6b5c-4d3e-2f1a",
  "make": "Volvo", // Extracted from VIN
  "model": "FH16", // Extracted from VIN
  "status": "AVAILABLE", // i.e. state="idle" + condition="operable"
  "created_at": "2026-09-10T19:00:00Z"
}`

>Assign Driver to Vehicle
- HTTP Method & Path: `POST /api/v1/fleet/assignments`
- Actor: `ACTOR_ADMIN`, `ACTOR_MANAGER`
- Request Structure: `{
  "vehicle_id": "1bef-987a6b5c-4d3e-2f1a",
  "driver_id": "2ac6-123f4e5d-6c7b-8a90",
  "assigned_at": "2026-09-10T19:00:00Z"
}`
- Response Structure: `{
  "id": "af4e-550e8400-e29b-41d4",
  "status": "ACTIVE"
}`

#### Dispatch Fulfillment: Module/Boundary 2 (`/api/v1/dispatch`)

>Create Trip
- HTTP Method & Path: `POST /api/v1/dispatch/trips`
- Actor: `ACTOR_ADMIN`, `ACTOR_MANAGER`
- Request Structure: `{
  "assignment_id": "af4e-550e8400-e29b-41d4",
  "odometer_end": 0.00,
  "pickup_location": { "lat": 6.5244, "lng": 3.3792, "landmark": "Hub A" },
  "dropoff_location": { "lat": 9.0765, "lng": 7.3986, "landmark": "Hub B" },
  "consignment_type": "solid",
  "scheduled_start": "2026-09-11T08:00:00Z"
}`
- Response Structure: `{
  "id": "3bca-673e5409-7dec-87c2",
  "status": "SCHEDULED"
}`

>Update Trip Status
- HTTP Method & Path: `PATCH /api/v1/dispatch/trips/{tripId}/status`
- Actor: `ACTOR_RIDER`
- Request Structure: `{
  "status": "COMPLETED",
  "odometer_end": 45210.50,
  "timestamp": "2026-09-11T08:05:00Z"
}`
- Response Structure: `{
  "id": "3bca-673e5409-7dec-87c2",
  "status": "COMPLETED",
  "updated_at": "2026-09-11T08:05:01Z"
}`

#### Telemantics Aggregation: Module/Boundary 3 (`api/v1/telemantics`)

>Ingest Telemetry Batch
- HTTP Method & Path: `POST /api/v1/telematics/positions`
- Actor: `ACTOR_RIDER`, `ACTOR_TECH`
- Request Structure: `{
  "trip_id": "3bca-673e5409-7dec-87c2",
  "datapoints": [
    {
      "lat": 6.5300,
      "lng": 3.3850,
      "speed_kmh": 65.4,
      "fuel_level_pct": 88.5,
      "recorded_at": "2026-09-11T08:15:00Z"
    }
  ]
}`
- Response Structure: `{
  "processed_count": 1,
  "status": "ACCEPTED"
}`

#### Fleet Maintenance: Module/Boundary 4 (`api/v1/maintenance`)

>Create Maintenance Work Order
- HTTP Method & Path: `POST /api/v1/maintenance/work-orders`
- Actor: `ACTOR_TECH`
- Request Structure: `{
  "vehicle_id": "1bef-987a6b5c-4d3e-2f1a",
  "service_type": "BRAKE_PAD_REPLACEMENT",
  "description": "Front brake pads worn down past tolerance during routine inspection.",
  "estimated_cost": 250.00,
  "priority": "HIGH"
}`
- Response Structure: `{
  "work_order_id": "wo-99887766-5544",
  "status": "OPEN",
  "created_at": "2026-09-10T19:02:00Z"
}`

>Close Work Order + Restore Vehicle Availability
- HTTP Method & Path: `POST /api/v1/maintenance/work-orders/{workOrderId}/complete`
- Actor: `ACTOR_TECH`
- Request Structure: `{
  "actual_cost": 240.50,
  "notes": "Replaced front brake pads and tested fluid levels.",
  "completed_at": "2026-09-10T19:03:00Z"
}`
- Response Structure: `{
  "work_order_id": "wo-99887766-5544",
  "status": "COMPLETED",
  "vehicle_status": "AVAILABLE"
}`

## Core Building Blocks: Workflows

- Assignment Reallocation
- Rider Suspension
- Vehicle (Tricycle) Retirement
- Work Order Approval
- Vehicle Registration
- Rider Registration
- Assignment Allocation
- Trip Cancellation

>All technical debt originates from a badly designed data/persistence layer that tightly couples entity data that are not managed together within the same workflows/use cases when in fact these entity data are managed apart across multiple workflows/use cases. This bad design at the persistence layer always spreads like a virus to other layers (e.g. application layer, presentation layer) above. Beware!

## Laravel Project Folder Structure (By Feature a.k.a Business Domains)

```
 laravel-project/
  ├── app/
  |   ├── Core/   
  |   |   ├── Shared/   # Shared or global code common across features
  |   │   |   ├── Http/
  |   |   |   |   ├── Controllers/
  |   |   |   |   |   └── AuthController.php
  |   │   │   |   ├── Middleware/ # Custom middlewares + any Laravel v11+ default middlewares
  |   |   |   |   |   └── BotDetection.php
  |   │   │   |   └── Kernel.php
  |   │   |   ├── Providers/  # Custom Shared Providers
  |   |   |   |   └── BusinessDomainServiceProvider.php
  |   |   |   ├── Extensions/ # Extensions for wrapping third-party deps (Dependency Inversion)
  |   │   |   ├── Models/   # Shared Models
  |   |   |   |   └── User.php 
  |   |   |   └── Notification/
  |   |   |       ├── Jobs/
  |   |   |       |   ├── ProcessAsEmail.php
  |   |   |       |   └── ProcessAsSMS.php
  |   |   |       └── .gitkeep
  |   |   ├── database/
  |   |   |   ├── seeders/
  |   |   |   ├── migrations/
  |   |   |   ├── factories/
  |   |   |   └── .gitkeep
  |   |   ├── config/
  |   |   |   ├── app.php
  |   |   |   ├── session.php
  |   |   |   ├── database.php
  |   |   |   └── queue.php
  |   |   ├── resources/
  |   |   |   ├── views/
  |   |   |   ├── css/
  |   |   |   ├── js/
  |   |   |   └── .gitkeep
  |   |   └── helpers.php
  |   |
  |   ├── Features/     # All Business Domains
  |   │   ├── FleetOperation/        # FEATURE: FleetOperation
  |   │   │   ├── Controllers/
  |   │   │   │   └── FleetOperationController.php
  |   │   │   ├── Models/
  |   |   |   |   ├── Assignment.php
  |   |   |   |   ├── Manager.php
  |   |   |   |   ├── Rider.php
  |   |   |   |   ├── Vehicle.php
  |   |   |   |   └── paths-config/
  |   │   │   │       └── model_class_settings.php
  |   │   │   ├── Requests/
  |   |   |   |   ├── CreateRiderProfileRequest.php
  |   │   │   │   └── UpdateRiderProfileRequest.php
  |   │   │   ├── Services/
  |   |   |   |   ├── RiderRegistrationService.php
  |   |   |   |   ├── AssignmentAllocationService.php
  |   │   │   │   └── VehicleRegistrationService.php
  |   │   │   ├── Listeners/
  |   |   |   |   ├── BroadcastRiderRegistered.php
  |   │   │   │   └── BroadcastVehicleRegistered.php
  |   │   │   ├── Actions/
  |   |   |   |   ├── RiderSuspension.php
  |   |   |   |   ├── VehicleRetirement.php
  |   │   │   │   └── AssignmentReallocation.php
  |   |   |   ├── views/   # Optional: feature-specific views
  |   │   │   └── routes/
  |   |   |       └── api.php  # Feature-specific routes starting with '/api/v1/fleet'
  |   │   │
  |   │   ├── DispatchFulfillment/       # FEATURE: DispatchFulfillment
  |   │   │   ├── Controllers/
  |   │   │   │   └── DispatchFulfillmentController.php
  |   │   │   ├── Models/
  |   |   |   |   ├── DispatchRequest.php
  |   |   |   |   ├── Customer.php
  |   │   │   │   └── Trip.php
  |   │   │   ├── Requests/
  |   |   |   |   ├── DispatchSubmissionRequest.php
  |   |   |   |   ├── TripCancelRequest.php
  |   │   │   │   └── TripScheduleRequest.php
  |   |   |   ├── Services/
  |   |   |   |   ├── 
  |   |   |   |   └── 
  |   │   │   ├── Listeners/
  |   |   |   |   ├── BroadcastDispatchRequestSubmitted.php
  |   │   │   │   └── BroadcastTripScheduled.php
  |   │   │   ├── Actions/
  |   │   │   │   └── TripCancellation.php    # `TripCancellation` action triggers the `AssignmentReallocation` action in an event-driven manner as a side-effect
  |   |   |   ├── views/    # Optional: feature-specific views
  |   │   │   └── routes/
  |   |   |       └── api.php   # Feature-specific routes starting with '/api/v1/dispatch'
  |   │   │
  |   │   ├── FleetMaintenance/       # FEATURE: FleetMaintenance
  |   │   |   ├── Controllers/
  |   |   |   |   └── FleetMaintenanceController.php
  |   │   |   ├── Models/
  |   |   |   |   ├── WorkOrderLog.php
  |   |   |   |   └── InspectionServiceRequest.php
  |   │   |   ├── Actions/
  |   |   |   |   ├── WorkOrderApproval.php
  |   │   |   │   └── WorkOrderRejection.php
  |   |   |   ├── views/ # Optional: feature-specific views
  |   │   |   └── routes/
  |   |   |       └── api.php    # Feature-specific routes starting with '/api/v1/maintenance'    
  |   │   |
  |   |   ├── TelemanticsAggregation/  # FEATURE: TelemanticsAggregation
  |   |   |   ├── Controllers/
  |   |   |   |   └── TelemanticsAggregationController.php
  |   |   |   ├── Models/
  |   |   |   |   └── DisptachRouteTelemetry.php
  |   |   |   ├── Actions/
  |   |   |
  |   |   └── .gitkeep
  |   └── Providers/      # Laravel v11+ default service providers
  |       └── AppServiceProvider.php
  |
  ├── routes/
  |   ├── web.php
  |   ├── api.php
  |   └── console.php
  |
  ├── bootstrap/
  |   └── app.php # Laravel v11+ initialization point 
  |
  ├── public/ 
  |   └── index.php  # Laravel v11+ entry point  (OPENTELEMETRY: https://github.com/open-telemetry/opentelemetry-php/blob/main/docs/laravel-quickstart.md)
  |
  └── .gitkeep
```
>All Models in `FleetOperation` domain
```php
namespace Features\FleetOperation\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Rider extends Model
{
  protected $table = 'riders';

  protected $fillable = [
    'first_name',
    'last_name',
    'address',
  ];

  /**
   * Get all assignments associated with the driver.
   */
  public function assignments(): HasMany
  {
    return $this->hasMany(Assignment::class, 'rider_id');
  }

  /**
   * Get all vehicles assigned to this driver.
   */
  public function vehicles(): BelongsToMany
  {
    return $this->belongsToMany(Vehicle::class, 'assignments')
              ->using(Assignment::class)
              ->withPivot('starts_at', 'ends_at')
              ->withTimestamps();
  }
}
```

```php
namespace Features\FleetOperation\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Vehicle extends Model
{
  protected $table = 'vehicles';

  protected $fillable = [
    'build_type', // 'tricycle', 'van', 'motorcycle'
    'fuel_type', // 'petrol', 'diesel', 'electric'
    'state', // 'idle', 'impounded', 'in_service', 'retired'
    'condition', // 'operable', 'needs_repair', 'fully_damaged'
    'capacity_kg',
    'vehicle_identification_number',
    'license_plate_number',
  ];

  /**
   * Get all assignments associated with the vehicle.
   */
  public function assignments(): HasMany
  {
    return $this->hasMany(Assignment::class, 'vehicle_id');
  }

  /**
   * Get all drivers assigned to this vehicle.
   */
  public function riders(): BelongsToMany
  {
    return $this->belongsToMany(Rider::class, 'assignments')
              ->using(Assignment::class)
              ->withPivot('starts_at', 'ends_at')
              ->withTimestamps();
  }
}
```

```php
namespace Features\FleetOperation\Models;

use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\Pivot;

class Assignment extends Pivot
{
  // @HINT: Extending Pivot instead of Model since it represents an intermediate table
  protected $table = 'assignments';

  protected $fillable = [
    'manager_id',
    'rider_id',
    'vehicle_id',
    'starts_at',
    'ends_at',
    'odometer_start_km',
    'odometer_end_km',
    'fuelguage_start_litres',
    'fuelguage_end_litres'
  ];

  protected $casts = [
    'starts_at' => 'datetime',
    'ends_at' => 'datetime',
  ];

  /**
   * Get the driver associated with the assignment.
   */
  public function rider(): BelongsTo
  {
    return $this->belongsTo(Rider::class, 'rider_id');
  }

  /**
   * Get the manager who is responsible for the assignment
   */
  public function manager(): BelongsTo
  {
    return $this->belongsTo(Manager::class, 'manager_id');
  }

  /**
   * Get the vehicle associated with the assignment.
   */
  public function vehicle(): BelongsTo
  {
    return $this->belongsTo(Vehicle::class, 'vehicle_id');
  }
}
```

>Reset paths for `database`, `config` and `resources` folders
```php
namespace App\Providers;

use App\Models\User;
use Features\FleetOperation\Models\Assignment;

use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\View;
use Illuminate\Support\ServiceProvider;

// app/Providers/AppServiceProvider.php

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
      // @HINT: Modify `database_path()`
      $this->app->useDatabasePath(app_path('Core/database'));

      // @HINT: Modify `config_path()`
      $this->app->instance('path.config', app_path('Core/config'));

      // @HINT: Modify resources_path()
      $this->app->instance('path.resources', app_path('Core/resources'));

      // @HINT: Path to your custom configuration file, and the key name to access it
      $this->mergeConfigFrom(
        app_path('Features/FleetOperation/Models/paths-config/model_class_settings.php'),
        'fleet_model_class_names'
      );
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
      Gate::define('view-assignment', function (User $user, Assignment $assignment) {
        return $user->id === $assignment->rider_id || $user->isRider();
      });
      Gate::define('update-assignment', function (User $user, Assignment $assignment) {
        return $user->id === $assignment->manager_id || $user->isSuper();
      });

      View::share('year', date('Y'));
    }
}
```

>Reset default autoloading configurations and run `$ composer dump-autoload`
```json
"autoload": {
  "psr-4": {
    "App\\": "app/",
    "App\\Models": "app/Core/Shared/Models",
    "App\\Http\\Middleware": "app/Core/Shared/Http/Middleware",
    "App\\Http\\Controllers": "app/Core/Shared/Http/Controllers",
    "App\\View\\Composers": "app/Core/Shared/Views/Composers",
    "Features\\": "app/Features/",
    "Database\\Factories\\": "app/Core/database/factories/",
    "Database\\Seeders\\": "app/Core/database/seeders/"
  }
}
```

>Proper loading of `app/Features` files.
```php
namespace App\Core\Shared\Providers;

use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Str;

// app/Core/Shared/Providers/BusinessDomainServiceProvider.php

public function boot()
{
  $modules = array_map('basename', File::directories(app_path('Features')));
  $map = [
    'fleetoperation' => 'fleet',
    'fleetmaintenance' => 'maintenance',
    'dispatchfulfillment' => 'dispatch',
    'telemanticsaggregation' => 'telemantics'
  ];

  foreach ($modules as $module) {
    $slug = Str::kebab($module);
    
    // @HINT: Load Routes (API)
    if (File::exists(app_path("Features/{$module}/routes/api.php"))) {
      Route::middleware('api')
        ->prefix('api/v1/' . $map[Str::lower($module)])
        ->group(app_path("Features/{$module}/routes/api.php"));
    }

    // @HINT: Load Routes (Web)
    if (File::exists(app_path("Features/{$module}/routes/web.php"))) {
      Route::middleware('web')
        ->prefix('page')
        ->name("{$slug}")
        ->group(app_path("Features/{$module}/routes/web.php"));
    }

    // @HINT: Load Views 
    if (File::isDirectory(app_path("Features/{$module}/views"))) {
      $this->loadViewsFrom(app_path("Features/{$module}/views"), $slug);
    }
  }
}
```
  
## Interaction Sequences

>How a **Trip** is managed
```mermaid
sequenceDiagram
    autonumber
    actor Manager as "Fleet Manager"
    participant API as "Gateway / HTTP API"
    participant FleetMod as "Fleet Operations Context"
    participant TripMod as "Dispatch Fulfillment Context"
    actor Rider as "Fleet Rider"

    Manager->>API: POST /api/v1/dispatch/trips?dispatch_request_id=xxx (Can assign Tricycle to a Rider on-demand or use existing queued assignments)
    API->>FleetMod: GET /api/v1/fleet/assignments?status=ready (Query Assignments By Status: Is Ready?)
    FleetMod->>API: 200 OK (List of Assignments That Are Ready: No Assignments Ready)
    API->>FleetMod: GET /api/v1/fleet/vehicles?status=available (Query Vehicles By Status: Is Available?)
    FleetMod->>API: 200 OK (List of Vehicles That Are Available: One Vehicle is Available)
    API->>FleetMod: GET /api/v1/fleet/riders?status=available (Query Riders By Status: Is Available?)
    FleetMod->>API: 200 OK (List of Riders That Are Available: Two Riders are Available)
    API->>FleetMod: POST /api/v1/fleet/assignments
    FleetMod->>API: 201 Created (Assignment Phase is QUEUED)
    API->>TripMod: Save/Create Trip Record  (Status: SCHEDULED)
    TripMod-->>API: Trip ID Created
    API-->>Manager: 201 Created (Trip Scheduled)

    Rider->>API: PATCH /api/v1/dispatch/trips/{tripId}/status (Status is currently SCHEDULED)
    API->>TripMod: Update Trip Status to IN_PROGRESS
    API->>FleetMod: Update Assignment Phase to ON_TRIP
    TripMod-->>API: Trip Updated
    API-->>Rider: 200 OK (Trip In Progress)
```

>How a **Dispatch Request** is created by a **Customer**
```mermaid
sequenceDiagram
    autonumber
    actor Customer as "Fleet Client"
    participant API as "Gateway / HTTP API"
    participant TripMod as "Dispatch Context"


    Customer->>API: POST /api/v1/dispatch/requests (Saved Request info will be used to create a Trip subsequently)
    API->>TripMod: Save/Create Request Record (Status: PENDING)
    TripMod-->>API: 201 Created (Request Saved)
```

>How a **Dispatch Request** is cancelled by a **Customer**
```mermaid
sequenceDiagram
    autonumber
    actor Customer as "Fleet Client"
    participant API as "Gateway / HTTP API"
    participant TripMod as "Dispatch Fulfillment Context"


    Customer->>API: PATCH /api/v1/dispatch/requests/{requestId}/status (Status is currently PENDING)
    API->>TripMod: Update Dispatch Request Record (Status: CANCELLED)
    TripMod-->>API: 200 OK (Request Updated)
```

>How an **Inspection Service Request** is created by a **Rider** and handled by a **Maintenance Technician**
```mermaid
sequenceDiagram
    autonumber
    actor Tech as "Maintenance Technician"
    participant API as "Gateway / HTTP API"
    participant OrderMod as "Fleet Maintenance Context"
    participant FleetMod as "Fleet Operations Context"
    actor Rider as "Fleet Rider"

    Rider->>API: POST /api/v1/maintenance/requests/{vehicleId} (Multiple inspection Requests can be made for the same vehicle at the same time)
    API->>FleetMod: Check Vehicle State (Must not be IMPOUNDED) And Update Vehicle Condition (NEEDS_REPAIR)
    API->>OrderMod: Save/Create Inspection Service Request Record (Status: PENDING)
    OrderMod-->>API: 201 Created (Request Updated)

    Tech->>API: GET /api/v1/maintenance/requests (Fetch All)
    API->>OrderMod: Fetch All
    OrderMod-->>API: 200 OK (List of Requests)

    Note over Tech: 🧺 PAUSE FOR OFFLINE CHORES 🧺
    Note over Tech: • Go Through Each Inspection Request And Perform Inspection
    Note over Tech: • Recreate Defect And Validate Against Inspection Request 
    Note over Tech: • Flag Maintenance Defect And Prepare Work Order Details
    
    Tech->>API: POST /api/v1/maintenance/work-orders (Submit Work Order Record)
    API->>OrderMod: Save/Create Work Order Record And Await Approval (Status: PENDING)
    OrderMod-->>API: 201 Created (Record Logged)
```

## Processing Ontology files

Ontology files will be processed in such a way that ensures that duplicate keys that define relationships are never overwritten but are properly detected and preserved.

```
YAML
 │
 ▼
Raw Ontology
 │
 ▼
Duplicate-key Preservation
 │
 ▼
Relationship Reconciliation
 │
 ├── Rider -- works_for --> Company
 │       ↕
 │   Company -- employer_of --> Rider
 │
 ├── FleetOwner -- owns --> Company
 │       ↕
 │   Company -- property_of --> FleetOwner
 │
 └── Assignment -- utilizes --> Rider
 |       +
 |  Assignment -- utilizes --> Tricycle
 │
 ▼
Canonical Relationship Graph with Context Map & Sequences (Mermaid) + Activities (UML)
 │
 ├──────────────┬───────────────┐
 ▼              ▼               ▼
OpenAPI     JSON Model      SQLite / MySQL / PostgreSQL schemas
 │
 ▼
TypeScript Types
```

Therefore, the duplicate key for the `Assignment` and `Rider` relationship in the ontology now becomes:

>openapi.yaml
```yaml
properties:
  utilizes_rider:
    $ref: '#/components/schemas/Rider'

  utilizes_tricycle:
    $ref: '#/components/schemas/Tricycle'
```

And the duplicate key for the `Company` and `FleetManager` relationship in the ontology now becomes:

>openapi.yaml
```yaml
properties:
  employer_of_fleet_manager:
    $ref: '#/components/schemas/FleetManager'

  employer_of_rider:
    type: array
    items:
      $ref: '#/components/schemas/Rider'
```
