# Plan.md – Structure of the legacy system ImmoVerwalt

> Source of truth: the **first version** of the template, commit `13bb457` (2026-09-28, »ImmoVerwalt: Altsystem für MDSD WiSe 2026/27«).
> Commits `fc01696` and `5e5e173` only touch Docker and the README; everything after that is our own modelling in `model/`.
> Line numbers refer to that state. Full feature list: [`legacy_funcs.md`](legacy_funcs.md).

---

## 1. What the system is

ImmoVerwalt is the internal web application of a mid-sized property management company (Hausverwaltung).
Staff use it to manage the building stock, letting, damage reports and tasks, appointments and a simplified
accounting for tenants and owners. Tenants have **no** access of their own.

| Aspect | Legacy (Ist) |
|---|---|
| Language / framework | PHP 7.4 · Symfony 4.4 (both without vendor support) |
| UI | server-side rendered Twig templates, desktop-oriented, no JavaScript framework |
| Persistence | Doctrine ORM 2.x, PostgreSQL 13, one migration `Version20190301120000.php` (19 tables) |
| Forms | Symfony Forms bound **directly** to Doctrine entities |
| API | none (no REST, no JSON) |
| Security | form login, 3 roles, access control only by URL prefix (`/verwaltung` → admin, rest → any user) |
| Tests | 5 PHPUnit tests, none tests a business rule end-to-end |
| Runtime | Docker Compose: `php` (php-fpm), `web` (nginx, port 8080), `db` (postgres, port 5433) |
| Demo data | `src/DataFixtures/AppFixtures.php`, loaded by `app:seed-if-empty` (`SeedIfEmptyCommand`) |

Users from the fixtures: `admin` (ROLE_ADMIN), `verwalter` (ROLE_PROPERTY_MANAGER), `vermieter` (ROLE_LETTING_MANAGER).
Role hierarchy (`config/packages/security.yaml`): `ROLE_ADMIN ⊃ {ROLE_PROPERTY_MANAGER, ROLE_LETTING_MANAGER} ⊃ ROLE_USER`.

---

## 2. Technical layering (as built)

```mermaid
flowchart TB
    Browser --> Twig["templates/ (Twig)<br/>⚠ contains rules: which button is shown"]
    Twig --> C["src/Controller (14)<br/>⚠ contains rules: terminate(), status(), bulk()"]
    C --> F["src/Form (15)<br/>bound directly to entities"]
    C --> S["src/Service (7)<br/>most business logic"]
    C --> R
    S --> R["src/Repository (17)<br/>⚠ DQL encodes rules: findActiveForUnit, findOverlapping"]
    S --> E
    F --> E["src/Entity (18)<br/>Doctrine-annotated, status as strings, CSS class in entity"]
    R --> E
    E --> DB[(PostgreSQL)]
```

Directories are cut **by technology, not by business area**. One business rule is often spread over
template + controller + service + repository (VL01 »Eine Regel, vier Orte«, REGEL-01).

| Directory | Content | Count |
|---|---|---|
| `src/Controller/` | Accounting, Appointment, Dashboard, Issue, Letting, Owner, Property, RentalUnit, Report, Security, ServiceProvider, Task, Tenancy, Tenant | 14 controllers, **64 routes** |
| `src/Service/` | AccountingService, AppointmentService, IssueService, PropertyService, RentalService, TaskService, TenancyService | 7 |
| `src/Entity/` | Appointment, Booking, Building, Charge, Handover, Issue, IssueStatusChange, Owner, Payment, Property, Prospect, RentalUnit, ServiceProvider, Task, Tenancy, Tenant, User, Viewing | 18 |
| `src/Repository/` | one per entity (except IssueStatusChange) | 17 |
| `src/Form/` | one `*Type` per editable entity | 15 |
| `src/Command/` | `SeedIfEmptyCommand` | 1 |
| `templates/` | 13 sub-folders + `base.html.twig`, `form_page.html.twig`, `_macros.html.twig` | 32 |
| `config/` | `services.yaml` (parameters `app.management_fee_percent: 5`, `app.notice_period_months: 3` – the latter is **never used**) | |
| `tests/` | `SecurityControllerTest` (2), `RentalUnitTest` (2), `AccountingServiceTest` (1) | 5 tests |

---

## 3. Functional areas (menus → bounded contexts)

The UI has six top menus. They are **not** the bounded contexts (see `model/kontexte.md`, E-01).

| Menu (UI) | URL prefix | Controllers | Target context (our model) |
|---|---|---|---|
| Start | `/` | Dashboard | – (read model across contexts) |
| Stammdaten | `/stammdaten/*` | Owner, Property (+ Building), RentalUnit, Tenant, ServiceProvider | **Bestand** (Owner, Property, Building, RentalUnit) · Tenant → **Vermietung** · ServiceProvider → **Meldungen/Aufgaben** |
| Vermietung | `/vermietung/*` (+ `/tenancies/{id}/terminate`) | Letting, Tenancy | **Vermietung** |
| Vorgänge | `/vorgaenge/*` | Issue, Task, Appointment | **Meldungen/Aufgaben** (incl. Termin) |
| Abrechnung | `/abrechnung/*` | Accounting | **Abrechnung** (optional in the course) |
| Berichte / Verwaltung | `/berichte/*`, `/verwaltung/*` | Report | read models; user list (admin) |

Mandatory areas for the course: **Bestand, Vermietung, Meldungen/Aufgaben**. Abrechnung is optional (Leitfaden).

---

## 4. Data model (legacy entities and relations)

```mermaid
classDiagram
    direction LR
    Owner "1" -- "0..*" Property
    Property "1" -- "0..*" Building
    Building "1" -- "0..*" RentalUnit
    RentalUnit "1" -- "0..*" Tenancy
    Tenancy "0..*" -- "0..*" Tenant : tenancy_tenant
    Tenancy "1" -- "0..*" Handover
    Tenancy "1" -- "0..*" Charge
    Tenancy "1" -- "0..*" Payment
    Payment "0..*" -- "0..1" Charge
    Booking "0..*" -- "1" Property
    Booking "0..*" -- "1" Owner
    Booking "0..*" -- "0..1" RentalUnit
    Booking "0..*" -- "0..1" Tenancy
    Prospect "0..*" -- "0..1" RentalUnit
    Viewing "0..*" -- "1" Prospect
    Viewing "0..*" -- "1" RentalUnit
    Viewing "0..*" -- "0..1" User : employee
    Issue "0..*" -- "1" Property
    Issue "0..*" -- "0..1" RentalUnit
    Issue "0..*" -- "0..1" Tenant
    Issue "0..*" -- "0..1" User : assignee
    Issue "1" -- "0..*" IssueStatusChange
    Issue "1" -- "0..*" Task
    Task "0..*" -- "1" Property
    Task "0..*" -- "0..1" RentalUnit
    Task "0..*" -- "0..1" User : responsible
    Task "0..*" -- "0..1" ServiceProvider
    class Appointment {
      refType : ALL|PROPERTY|BUILDING|UNIT|TENANCY|ISSUE|TASK
      refId : int
    }
    class User
```

`Appointment` has **no foreign key**; it points to other records with the pair `refType` + `refId` (polymorphic reference by text and number).

### Status values (all stored as strings)

| Entity | Values (code) | Where set |
|---|---|---|
| RentalUnit | `AVAILABLE`, `RESERVED`, `RENTED`, `NOTICE_GIVEN`, `RENOVATION`, `BLOCKED` | 6 places in Vermietung code **and** freely in the unit form |
| Tenancy | `DRAFT`, `ACTIVE`, `NOTICE_GIVEN`, `TERMINATED`, `ENDED` (+ redundant flag `noticeGiven`) | TenancyService, TenancyController::terminate |
| Prospect | `NEW`, `VIEWING_PLANNED`, `APPLIED`, `ACCEPTED`, `REJECTED` | RentalService + freely in the form |
| Viewing | `PLANNED` (default); `DONE` only in demo data – no action changes it | – |
| Issue | `NEW`, `IN_REVIEW`, `IN_PROGRESS`, `RESOLVED`, `CLOSED`, `REJECTED` | IssueService, IssueController::status/bulk, form |
| Task | `OPEN`, `ASSIGNED`, `IN_PROGRESS`, `WAITING`, `DONE`, `CANCELLED` | TaskService, TaskController, form |
| Charge | `OPEN`, `PARTIAL`, `PAID` | AccountingService::allocatePayments |
| Owner / Property / ServiceProvider | `ACTIVE` / `INACTIVE` | form only |
| Handover.type | `MOVE_IN`, `MOVE_OUT` | form (pre-selected by tenancy status) |
| Booking.type | `INCOME`, `EXPENSE` | AccountingService, form |

Business numbers (all computed as `prefix + (COUNT(*) + offset)`, not by a sequence):
`MV-0xxxx` tenancy (1000+n), `ME-0xxxx` issue (2000+n), `AU-0xxxx` task (3000+n), `OB-0xxx` property (100+n), `EI-0xxx` owner (n), `OB-…-Gn` building.

---

## 5. How a request flows (example: Kündigung)

```mermaid
sequenceDiagram
    actor S as Sachbearbeitung
    participant T as tenancy/show.html.twig
    participant C as TenancyController::terminate
    participant A as AppointmentService
    participant DB as Doctrine / PostgreSQL
    T->>T: shows button only if status == ACTIVE and not noticeGiven
    S->>C: POST /tenancies/{id}/terminate (noticeDate)
    C->>C: status != ACTIVE → flash "Nicht aktiv"
    C->>C: endDate = noticeDate modify('+3 months')  (hard-coded)
    C->>C: tenancy.status = NOTICE_GIVEN
    C->>C: unit.status = NOTICE_GIVEN  (writes into Bestand)
    C->>A: createHandover(tenancy) → Appointment UEBERGABE at endDate 10:00
    C->>DB: flush()
    C-->>S: redirect unit_show
```

This is the pattern the whole course works on: rule in the template, rule in the controller, side effects on other
aggregates, no API, not callable without HTTP.

---

## 6. Typical legacy problems found in the structure

| # | Problem | Example (Fundstelle) |
|---|---|---|
| S-1 | Business logic in controllers | `TenancyController::terminate()` (3-month rule), `IssueController::status()` / `bulk()`, `TaskController::done()` / `reopen()` |
| S-2 | Business rules in templates | `tenancy/show.html.twig` (which actions), `unit/show.html.twig` (`AVAILABLE` only), `issue/show.html.twig` (close button), `letting/prospects.html.twig` |
| S-3 | Entity = form model = persistence model | `RentalUnitType` lets users set `status` freely; `TaskType` exposes `status`; `IssueType` exposes nothing about status but `edit()` saves everything |
| S-4 | Same state maintained in many places | RentalUnit status written by `createTenancy`, `activate`, `terminate`, `terminateImmediately`, `recordHandover`, `acceptProspect` **and** the form |
| S-5 | Roles not enforced on the server | only `/verwaltung/*` is admin-only; »Aufhebung« is only hidden in the template |
| S-6 | No CSRF protection on POST actions (only the login form has a token) | all action forms (`terminate`, `activate`, `issue_status`, `issue_bulk` …) |
| S-7 | UI concerns in the domain | `RentalUnit::cssClass` computed in a Doctrine lifecycle callback; `showInList` flag |
| S-8 | Magic numbers / unused configuration | `+3 months`, deposit `× 3`, due day `-03`, task due `+2/+14 days`, `app.notice_period_months` unused |
| S-9 | Polymorphic references | `Appointment.refType/refId` |
| S-10 | Fragile numbering | `COUNT(*)+1` – duplicates under concurrency, and unique-constraint errors after deletes |
| S-11 | Inconsistent URLs / naming | `/tenancies/{id}/terminate` (English, no prefix) vs `/vermietung/mietverhaeltnisse/{id}/aufheben` |
| S-12 | Dead code | `TenancyService::bookDeposit()` (never called), `IssueRepository::countOpen()` (different »open« definition), `RentalUnitRepository::findAvailable()` |
| S-13 | Few tests, none for the rules | 5 tests total |

---

## 7. Target structure (where each legacy part goes)

Target per lectures VL01/VL06/VL07: **headless Spring Boot backend + REST/OpenAPI**, used by an **Angular admin
client** and a **tenant app (PWA)**. Decisions are recorded in `model/adr/`.

```
backend/                                   (Spring Boot, Maven)
└─ src/main/java/de/thb/immoverwalt/
   ├─ bestand/      kern/ anwendung/ schnittstelle/ ablage/
   ├─ vermietung/   kern/ anwendung/ schnittstelle/ ablage/
   ├─ vorgaenge/    kern/ anwendung/ schnittstelle/ ablage/   (Meldung, Aufgabe, Dienstleister, Termin)
   ├─ abrechnung/   (optional, later)
   └─ gemeinsam/    Geldbetrag, Zeitraum, Personenname, Ereignisse, Sicherheit
generator/          PIM (YAML) → PSM → Java/OpenAPI (based on VL06)
modell/             PIM YAML per aggregate + platform file(s)
frontend-verwaltung/  Angular (sub-project 2)
mieter-app/           PWA (sub-project 2 / new feature)
```

| Legacy | Target layer |
|---|---|
| Twig templates | Angular admin client / tenant PWA – **no rules**, only `erlaubteAktionen` from the API |
| Controller | `schnittstelle/` REST controller – translates HTTP ↔ commands only |
| Service | `anwendung/` application service – load, call aggregate command, save, publish events |
| Entity (with rules from controller/template/repository collected) | `kern/` aggregate + value objects + rules |
| Repository (DQL) | `kern/` port (interface) + `ablage/` JPA adapter |
| Form types | request DTOs (`…Anfrage`) generated from the PSM |
| `services.yaml` parameters | constants in the PIM (`KUENDIGUNGSFRIST_MONATE`) or `application.yml` |
| Fixtures / seed command | Flyway migration + dev seed data |
