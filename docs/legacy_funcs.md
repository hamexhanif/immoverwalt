# legacy_funcs.md – All functionalities of the legacy system

> Basis: first version of the template, commit `13bb457`. 64 routes, 1 console command, plus logic that runs
> without a route (lifecycle callbacks, side effects). Line numbers = that commit.
> Structure: see [`Plan.md`](Plan.md). Domain terms: [`glossar.md`](glossar.md).

## How to read this file

- **LF-xx** = legacy function (our ID in this file). One LF = one thing a user can do, or one thing the system does on its own.
- **AF** = use case in `model/anwendungsfaelle.md`. AF-01…AF-10 exist (Vermietung). AF-11 ff. for Bestand and
  Meldungen/Aufgaben are **proposals** in this file – take them over into `model/anwendungsfaelle.md` when the group agrees.
- **REGEL** = entry in `model/regelkatalog.md`. **B-xx** = finding (Befund) in `model/log.md`. **N-xx** = new finding from this analysis (not yet in `model/`).
- **Migrate?** = what we plan for the target: ✅ migrate · 🔁 migrate changed · ➖ read model only · ⏸ later/optional · ❌ drop.

Totals: Bestand 14 · Vermietung 17 · Meldungen/Aufgaben/Termine 17 · Abrechnung 8 · Querschnitt 8 = **64 LF**.

---

## 1. Bestand (Stammdaten: Eigentümer, Objekt, Gebäude, Mieteinheit)

| LF | Function | Route(s) | Fundstelle | What happens (normal case) | Checks / side effects / findings | AF (proposal) | Migrate? |
|---|---|---|---|---|---|---|---|
| LF-01 | List owners | `owner_index` GET `/stammdaten/eigentuemer/` | `OwnerController::index` | sorted by name | – | view of AF-11 | ➖ |
| LF-02 | Create owner | `owner_new` GET/POST `…/neu` | `OwnerController::new` | number `EI-%04d` = count+1, then form | **N-01** number from `COUNT(*)` | AF-11 Eigentümer pflegen | 🔁 |
| LF-03 | Show owner | `owner_show` GET `…/{id}` | `OwnerController::show` | owner with its properties | – | view | ➖ |
| LF-04 | Edit owner | `owner_edit` GET/POST `…/{id}/bearbeiten` | `OwnerController::edit` | form incl. status ACTIVE/INACTIVE | inactive owner has no effect anywhere (**N-02**) | AF-11 | 🔁 |
| LF-05 | List properties | `property_index` GET `/stammdaten/objekte/` | `PropertyController::index` | sorted by name | – | view | ➖ |
| LF-06 | Create property | `property_new` | `PropertyController::new`, `PropertyService::nextPropertyNumber` | number `OB-%04d` = count+101 | **N-01** | AF-12 Objekt anlegen/pflegen | 🔁 |
| LF-07 | Show property with statistics | `property_show` | `PropertyController::show`, `PropertyService::getStatistics` (26) | buildings, units, appointments; units / rented / free / other, area, rent sum, vacancy % | »rented« = RENTED or NOTICE_GIVEN; vacancy = only AVAILABLE; RESERVED/RENOVATION/BLOCKED count as »other« (**N-03**) | view / read model | ➖ |
| LF-08 | Edit property | `property_edit` | `PropertyController::edit` | form (owner, address, year, management start, status) | changing the owner does not touch past bookings | AF-12 | 🔁 |
| LF-09 | Add building | `building_new` `…/{id}/gebaeude/neu` | `PropertyController::newBuilding` | number `<OB>-G<n>`, address prefilled from property | n = count+1 (**N-01**) | AF-13 Gebäude pflegen | 🔁 |
| LF-10 | Edit building | `building_edit` | `PropertyController::editBuilding` | form | – | AF-13 | 🔁 |
| LF-11 | List rental units (filter by status) | `unit_index` GET `/stammdaten/einheiten/?status=` | `RentalUnitController::index`, `RentalUnitRepository::findForList` | only units with `showInList = true` | hidden units still count in statistics (**N-04**) | view | ➖ |
| LF-12 | Create rental unit | `unit_new` `…/neu/{building}` | `RentalUnitController::new` | number, type WHG/GEW, floor, area, offer rent, NK advance, **status**, showInList | status freely selectable (VL01 Beobachtung 3, REGEL-19) | AF-14 Mieteinheit anlegen/pflegen | 🔁 |
| LF-13 | Show rental unit | `unit_show` | `RentalUnitController::show`, `unit/show.html.twig` | data, all tenancies, current tenancy + tenants, issues, prospects, charges, appointments; buttons »Mietvertrag anlegen« (only `AVAILABLE`), »Meldung erfassen« | rule in template (REGEL-01) | view | ➖ |
| LF-14 | Edit rental unit | `unit_edit` | `RentalUnitController::edit/handleForm` | saves all fields, sets `lastModifiedBy` | user can set RENTED/NOTICE_GIVEN etc. without any tenancy → inconsistent (S-4); `cssClass` recomputed in `RentalUnit::touch()` | AF-14 (+ new commands »sperren«, »Renovierung beginnen/beenden«) | 🔁 |

## 2. Vermietung (Interessent, Besichtigung, Mieter, Mietverhältnis, Übergabe)

| LF | Function | Route(s) | Fundstelle | What happens (normal case) | Checks / side effects / findings | AF | Migrate? |
|---|---|---|---|---|---|---|---|
| LF-15 | List prospects | `prospect_index` GET `/vermietung/interessenten` | `LettingController::prospects`, `letting/prospects.html.twig` | sorted by request date; buttons »Besichtigung«, »Zusage« only for NEW/VIEWING_PLANNED/APPLIED | rule in template | view of AF-01 | ➖ |
| LF-16 | Create / edit prospect | `prospect_new`, `prospect_edit` | `LettingController::handleProspectForm` | name (one text), email, phone, desired unit, date, **status**, remark | status freely selectable (B-09); »Absage« only via status field (B-12) | AF-01 | 🔁 (commands »Bewerbung erfassen«, »absagen«, E-25) |
| LF-17 | Accept prospect (Zusage) | `prospect_accept` POST `…/{id}/zusage` | `LettingController::accept`, `RentalService::acceptProspect` (44) | creates **Tenant** (name split at last space), prospect → ACCEPTED, unit AVAILABLE → RESERVED, redirect to new tenancy | no status check → double acceptance = second tenant (B-11); name split wrong for »Anna Maria von Berg« (E-18); origin only as free text in notes | AF-03 | 🔁 (REGEL-27) |
| LF-18 | List viewings | `viewing_index` | `LettingController::viewings` | sorted by date | – | view | ➖ |
| LF-19 | Plan viewing | `viewing_new` | `LettingController::newViewing`, `RentalService::planViewing` (24) | default tomorrow 17:00, employee = current user; prospect → VIEWING_PLANNED; creates Appointment `BESICHTIGUNG` (+30 min, ref UNIT) | resets APPLIED prospect to VIEWING_PLANNED (B-10); viewing status never changes (F-04) | AF-02 | 🔁 (REGEL-28) |
| LF-20 | List / search tenants | `tenant_index` `?q=` | `TenantController::index` | loads **all** tenants, filters in PHP by name | performance (**N-05**) | view of AF-04 | ➖ (search in DB) |
| LF-21 | Create / edit tenant | `tenant_new`, `tenant_edit` | `TenantController::handleForm` | salutation, names, contact, birth date, previous address, notes | no business number (E-16) | AF-04 | 🔁 |
| LF-22 | Show tenant | `tenant_show` | `TenantController::show` | data + tenancies | – | view | ➖ |
| LF-23 | List tenancies (filter) | `tenancy_index` `?filter=current|all|<STATUS>` | `TenancyController::index`, `TenancyRepository::findCurrent` | »current« = ACTIVE + NOTICE_GIVEN | TERMINATED not »current« (F-13) | view | ➖ |
| LF-24 | Create tenancy (draft) | `tenancy_new` GET/POST `/vermietung/mietverhaeltnisse/neu/{unit}` | `TenancyController::new` (52), `TenancyService::createTenancy` (48) | unit must be AVAILABLE **or RESERVED** (controller); start = first day of next month; rent/NK from unit; checks: no running tenancy, no overlap (drafts ignored), end ≥ start; number `MV-` count+1001; deposit default 3 × cold rent; status DRAFT; unit → RESERVED | template offers it only for AVAILABLE (REGEL-01 contradictory); two drafts for one unit possible (REGEL-15); 0 treated as »missing« (REGEL-18); **N-01** | AF-05 | 🔁 (REGEL-01, 15–18) |
| LF-25 | Show tenancy | `tenancy_show` | `TenancyController::show`, `tenancy/show.html.twig` | data, tenants, handovers, appointments, tenant account; action buttons depend on status/role in template | rules in template (S-2) | view | ➖ (API returns allowed actions) |
| LF-26 | Activate tenancy | `tenancy_activate` POST `…/{id}/aktivieren` | `TenancyService::activate` (90) | only DRAFT, ≥ 1 tenant → ACTIVE; unit → RENTED; Appointment move-in at start 10:00; **charges for the start month** (cold rent + NK, due on the 3rd) | overlap not re-checked (REGEL-15); couples Vermietung with Abrechnung (REGEL-20) | AF-07 | 🔁 (events) |
| LF-27 | Add / remove tenant | `tenancy_tenant` POST `…/{id}/mieter` (`action=remove`) | `TenancyController::tenants`, `TenancyService::addTenant/removeTenant` (113/119) | add (no duplicates); remove – last tenant of an ACTIVE tenancy cannot be removed | add/remove allowed in **any** status, also ENDED (REGEL-22); last tenant of NOTICE_GIVEN removable (REGEL-21) | AF-06 | 🔁 |
| LF-28 | **Terminate tenancy (Kündigung)** | `tenancy_terminate` POST `/tenancies/{id}/terminate` | `TenancyController::terminate` (147–166) | only ACTIVE; `noticeDate` from request; end = notice **+3 months** (PHP `modify`); status NOTICE_GIVEN; unit → NOTICE_GIVEN; Appointment move-out at end date | logic in controller (VL01 Beobachtung 1); `app.notice_period_months` ignored; month-end overflow (30.11. → 02.03.); no check notice ≥ start; overwrites end of fixed-term contract (B-08); template additionally checks `noticeGiven`; odd URL (S-11) | AF-08 | 🔁 (REGEL-23, ADR-013) |
| LF-29 | Cancel tenancy immediately (Aufhebung / fristlos) | `tenancy_terminate_immediately` POST `…/{id}/aufheben` | `TenancyService::terminateImmediately` (154) | end = given date (default today); status TERMINATED; flag `noticeGiven = true`; unit → NOTICE_GIVEN; Appointment move-out | **no status check, no role check** (only template hides it for non-admins, B-02); end may be before start (REGEL-16) | AF-09 | 🔁 (REGEL-24) |
| LF-30 | Record handover (Einzug/Auszug) | `handover_new` GET/POST `…/{id}/uebergabe` | `TenancyController::handover` (181), `TenancyService::recordHandover` (132) | type preselected (MOVE_OUT if NOTICE_GIVEN/TERMINATED); meter readings (text), keys, defects, remarks; **MOVE_OUT** → tenancy ENDED, end date set if empty, unit → RENOVATION if defects else AVAILABLE | MOVE_OUT from ACTIVE or even DRAFT ends the tenancy (B-01, B-03); unlimited move-ins (B-06) | AF-10 | 🔁 (REGEL-25, 26) |
| LF-31 | Book deposit as income | – (no route) | `TenancyService::bookDeposit` (210) | would book deposit as owner income | **never called** (dead code, S-12); legally a trust account (comment »Ticket #88«) | – | ❌ (note in ADR-014) |

## 3. Meldungen, Aufgaben, Dienstleister, Termine (»Vorgänge«)

| LF | Function | Route(s) | Fundstelle | What happens (normal case) | Checks / side effects / findings | AF (proposal) | Migrate? |
|---|---|---|---|---|---|---|---|
| LF-32 | List issues (filter) | `issue_index` `?filter=open|all|<STATUS>` | `IssueController::index`, `IssueRepository::findByStatusFilter` | default »open« = not CLOSED/REJECTED; sorted by priority, date; checkboxes for bulk change | `countOpen()` defines »open« differently (also excludes RESOLVED, REGEL-14) | view | ➖ |
| LF-33 | Create issue (Meldung erfassen) | `issue_new` `?unit=` | `IssueController::new`, `IssueService::createIssue` (48) | number `ME-` count+2001; property taken from unit (REGEL-04); reporting tenant = first tenant of first running tenancy (REGEL-05); assignee = current user (REGEL-06); priority ≥ 4 → IN_REVIEW (REGEL-08); history entry »Meldung erfasst« (REGEL-09) | **N-01**; only staff can report (no tenant access) | AF-15 Meldung erfassen | 🔁 |
| LF-34 | Show issue | `issue_show` | `IssueController::show`, `issue/show.html.twig` | data, status history, tasks, current tenancy of unit, appointments (ISSUE + UNIT); status dropdown; »schließen« only if not CLOSED/REJECTED | rule in template | view | ➖ |
| LF-35 | Edit issue | `issue_edit` | `IssueController::edit` | property, unit, tenant, category, description, priority, assignee, attachments (file **names** only), internal notes | property/unit can become inconsistent on edit (REGEL-04 only on create, **N-06**); priority change does not re-trigger REGEL-08 | AF-16 Meldung bearbeiten | 🔁 |
| LF-36 | Change issue status | `issue_status` POST `…/{id}/status` | `IssueController::status` (117) | any status → any status if different; history entry with comment | no transition rules (REGEL-10); can set CLOSED although tasks open (bypasses REGEL-02) | AF-17 Meldung bearbeiten (Statuswechsel) | 🔁 (state machine) |
| LF-37 | Close issue | `issue_close` POST `…/{id}/schliessen` | `IssueService::closeIssue` (84) | only if no open task (not DONE/CANCELLED) → CLOSED | **no history entry** (**N-07**) | AF-18 Meldung abschließen | 🔁 (REGEL-02) |
| LF-38 | Bulk status change | `issue_bulk` POST `…/sammelaenderung` | `IssueController::bulk` (153) | sets the same status for all selected issues | **no history, no rules, no open-task check** (**N-08**) | part of AF-17 | 🔁 or ❌ (decide) |
| LF-39 | Create task from issue | `issue_add_task` POST `…/{id}/aufgabe` | `IssueService::createTaskFromIssue` (98) | number `AU-` count+3001; copies property, unit, priority; responsible = user; due +2 days (prio ≥ 3) else +14 (REGEL-03); provider by trade for HEIZUNG/SANITAER/ELEKTRO/AUFZUG → contact + ASSIGNED (REGEL-12); issue NEW/IN_REVIEW → IN_PROGRESS (REGEL-11) | provider search ignores INACTIVE providers' status (`findOneBy` without status, **N-09**); issue status change without history (**N-07**) | AF-19 Aufgabe zu Meldung anlegen | 🔁 |
| LF-40 | Print notice to tenant | `issue_print` GET `…/{id}/druck` | `IssueController::print`, `issue/print.html.twig` | letter »Ihre Meldung … vom …« with current state | – | AF-20 Mieter informieren | 🔁 (later: notification feature) |
| LF-41 | List tasks | `task_index` `?filter=all` | `TaskController::index`, `TaskRepository::findOpen` | open = not DONE/CANCELLED, by due date | – | view | ➖ |
| LF-42 | Create / edit task | `task_new` `?issue=`, `task_edit` | `TaskController::handleForm`, `TaskService::save` (20) | number if missing; property from issue; with provider: contact person required (taken from provider), OPEN → ASSIGNED | status freely selectable in form (DONE without the »erledigt« action) | AF-21 Aufgabe planen/bearbeiten | 🔁 |
| LF-43 | Mark task done | `task_done` POST `…/{id}/erledigt` | `TaskController::done` (63) | status DONE | no check of current status (CANCELLED → DONE possible, **N-10**); issue status untouched | AF-22 Aufgabe erledigen | 🔁 |
| LF-44 | Reopen task | `task_reopen` POST `…/{id}/wiedereroeffnen` | `TaskController::reopen` (79) | reason required **only** if DONE; status OPEN; note `[date] wieder eröffnet: reason` appended | CANCELLED reopened without reason (**N-10**); issue stays CLOSED even if its task is reopened (**N-11**) | AF-23 Aufgabe wieder eröffnen | 🔁 |
| LF-45 | List / create / edit service providers | `provider_index`, `provider_new`, `provider_edit` | `ServiceProviderController` | company, trade, contact, phone, email, address, status | only ACTIVE providers in task form | AF-24 Dienstleister pflegen | 🔁 |
| LF-46 | List appointments | `appointment_index` `?filter=all` | `AppointmentController::index`, `AppointmentRepository::findUpcoming(200)` | upcoming from today | – | view | ➖ |
| LF-47 | Create / edit appointment | `appointment_new` `?refType&refId`, `appointment_edit` | `AppointmentController::handleForm` | type (9 kinds), title, start (default tomorrow 09:00), end, reference type + id, description | reference not validated (id may not exist, S-9) | AF-25 Termin planen | 🔁 |
| LF-48 | Create handover appointment automatically | – (called by LF-26, LF-28, LF-29) | `AppointmentService::createHandover` (26) | type UEBERGABE, at start (move-in) or end (move-out) date 10:00–11:00, else today+14 days; ref TENANCY | old appointment is not moved/cancelled when end date changes (**N-12**) | reaction to events | 🔁 (event handler) |

## 4. Abrechnung (optional in the course)

| LF | Function | Route(s) | Fundstelle | What happens | Findings | Migrate? |
|---|---|---|---|---|---|---|
| LF-49 | List charges of a month | `charge_index` `?month=YYYY-MM` | `AccountingController::charges` | charges (Sollstellungen) of the month | – | ⏸ |
| LF-50 | Generate monthly charges | `charge_generate` POST | `TenancyService::generateMonthlyCharges` (169) | for every ACTIVE/NOTICE_GIVEN tenancy running in the month and without charges: cold rent + NK advance, due on the 3rd | TERMINATED tenancies get no charges until move-out (F-13); full month even if the tenancy starts/ends mid-month (**N-13**) | ⏸ |
| LF-51 | List tenant accounts with balance | `account_index` | `AccountingController::accounts`, `AccountingService::getTenantAccount` | balance per running tenancy | – | ⏸ |
| LF-52 | Show tenant account + record payment | `account_show` GET/POST | `AccountingService::recordPayment` (79), `allocatePayments` | payment (default = total rent) assigned to oldest open charge; all payments re-allocated (OPEN/PARTIAL/PAID); **income booking** for the owner (MIETE) | payment counted as owner income although part is NK advance (**N-14**) | ⏸ |
| LF-53 | List bookings | `booking_index` | `BookingRepository::findLatest(200)` | latest 200 | – | ⏸ |
| LF-54 | Create booking | `booking_new` | `AccountingController::newBooking` | income/expense, property, unit, tenancy, date, amount, category; owner always from property | – | ⏸ |
| LF-55 | Owner statement (month) | `owner_statement` `?property&month` | `AccountingService::ownerStatement` (137) | income – expenses; **management fee 5 %** of income added if no VERWALTUNG booking exists | magic parameter `app.management_fee_percent` | ⏸ |
| LF-56 | Tenant account on tenancy page | (part of `tenancy_show`, `unit_show`) | `TenancyController::show` | shows account and charges next to the contract | two contexts on one page (only UI) | ⏸ |

## 5. Querschnitt (cross-cutting, no own business area)

| LF | Function | Route / trigger | Fundstelle | What happens | Findings | Migrate? |
|---|---|---|---|---|---|---|
| LF-57 | Login / logout | `app_login`, `app_logout` | `SecurityController`, `security.yaml` | form login with CSRF token, redirect to dashboard | – | 🔁 (token-based, ADR-011) |
| LF-58 | Access control | URL prefix | `security.yaml` `access_control` | `/verwaltung` = ROLE_ADMIN, everything else = ROLE_USER | roles of »Objektverwaltung« and »Vermietung« never checked (F-01, S-5) | 🔁 |
| LF-59 | Dashboard | `dashboard` GET `/` | `DashboardController::index` | unit count, free, notice given, running tenancies, open issues, next 10 open tasks, next 10 appointments | loads all units into memory | ➖ (read model) |
| LF-60 | Vacancy report | `report_vacancy` | `ReportController::vacancy` + `PropertyService::getStatistics` | statistics per property | same definition issue as LF-07 (**N-03**) | ➖ |
| LF-61 | User list (admin) | `admin_users` GET `/verwaltung/benutzer` | `ReportController::users` | read-only list of users | no user management (create/disable) at all | ➖ (users come from identity provider / seed) |
| LF-62 | Unit status colour + last change | Doctrine `@PrePersist/@PreUpdate` | `RentalUnit::touch()` | sets `lastModified`, `cssClass` by status | UI in the domain (S-7) | ❌ (client decides colours) |
| LF-63 | Seed demo data if empty | console `app:seed-if-empty` | `SeedIfEmptyCommand`, `AppFixtures` | loads fixtures when `app_user` is empty | – | 🔁 (Flyway dev data) |
| LF-64 | Reset database | `composer reset-db` | `composer.json` scripts | drop schema, migrate, load fixtures | – | 🔁 (docker compose down -v) |

---

## 6. What does **not** exist in the legacy system (gaps)

- No deletion of anything (no delete route at all) – no »Entwurf verwerfen« (E-26, F-11).
- No REST/JSON API, no tenant access, no notifications (only a printable letter, LF-40).
- No user/role management UI.
- No action to mark a viewing as done/cancelled (F-04), to record an application or a rejection (B-12).
- No automatic end of fixed-term tenancies (B-07).
- No audit trail except the issue status history (and even that is skipped by LF-37/38/39).

## 7. New findings from this analysis (N-xx) – to be added to `model/log.md`

| N | Finding | Fundstelle |
|---|---|---|
| N-01 | Business numbers are `COUNT(*) + offset` → duplicates under concurrent requests, unique-constraint errors after deletes | `TenancyRepository::nextContractNumber`, `IssueRepository::nextNumber`, `TaskRepository::nextNumber`, `PropertyService::nextPropertyNumber`, `OwnerController::new`, `PropertyController::newBuilding` |
| N-02 | Owner/property status INACTIVE has no effect | `Owner`, `Property` |
| N-03 | Vacancy counts only AVAILABLE; RESERVED/RENOVATION/BLOCKED are »other« | `PropertyService::getStatistics` |
| N-04 | `showInList = false` hides a unit in the list but not in statistics | `RentalUnitRepository::findForList` vs `getStatistics` |
| N-05 | Tenant search loads all tenants and filters in PHP | `TenantController::index` |
| N-06 | On edit, property and unit of an issue can contradict each other | `IssueController::edit` vs `IssueService::createIssue` |
| N-07 | Status changes by close / task creation write no history entry | `IssueService::closeIssue`, `createTaskFromIssue` |
| N-08 | Bulk change skips history and all rules | `IssueController::bulk` |
| N-09 | Automatic provider choice may pick an inactive provider | `IssueService::createTaskFromIssue` (`findOneBy(['trade'])`) vs `ServiceProviderRepository::createActiveQueryBuilder` |
| N-10 | »erledigt«/»wieder eröffnen« do not check the current task status | `TaskController::done`, `reopen` |
| N-11 | Reopening a task does not reopen a closed issue | `TaskController::reopen` |
| N-12 | Handover appointment is not adjusted when the end date changes again (e.g. Kündigung then Aufhebung → two move-out appointments) | `AppointmentService::createHandover` |
| N-13 | Charges are always full months | `TenancyService::createChargesForMonth` |
| N-14 | Whole payment booked as owner rent income (incl. NK advance) | `AccountingService::recordPayment` |
| N-15 | Kündigung URL breaks the URL scheme and reads `noticeDate` with `$req->get()` (query, attributes or body) | `TenancyController::terminate` |
| N-16 | `app.notice_period_months` is defined but never read | `config/services.yaml` |
| N-17 | No CSRF token on any action form (only login) | all templates with `method="post"` |
