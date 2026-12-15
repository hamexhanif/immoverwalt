# dev_plan.md – Development plan until the final presentation

_Created 2026-12-12. The revised schedule is a proposal requiring team agreement. **Check the team-reported submission (2027-01-22) and final examination/presentation (2027-01-29) dates in Moodle.**_

## Scope

| Sub-project | Content | Main ADRs |
|---|---|---|
| **TP1 – Transformation (backend)** | domain model complete for Bestand, Vermietung, Meldungen/Aufgaben → PIM YAML → generator → Spring Boot backend with REST/OpenAPI, tests | 001–015, 018, 019 |
| **TP2 – Clients + new features** | Angular admin client on the API, tenant app (PWA) with the new feature(s) | 003, 011, 016, 017 |

> Assumption: »2 sub-projects make one project« = TP1 backend transformation + TP2 clients/new features (matches VL06/VL07:
> »Spring Boot, Angular-Verwaltung und Mieter-App«). Confirm with the group / lecturer.

## Phases

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    axisFormat  %d.%m.
    section Decide
    P0 Setup and decisions            :p0, 2026-12-12, 3d
    section Model
    P1 Leitfaden Bestand and Vorgaenge :p1, 2026-12-15, 6d
    P2 PIM YAML and generator          :p2, 2026-12-21, 2027-01-04
    section Build
    P3 Backend Vermietung              :p3, 2027-01-04, 7d
    P4 Backend Bestand and Vorgaenge   :p4, 2027-01-08, 7d
    P5 Security events OpenAPI freeze  :p5, 2027-01-11, 6d
    P6 Clients and new features        :p6, 2027-01-11, 2027-01-19
    section Finish
    P7 Tests docs logbook              :p7, 2027-01-18, 4d
    Submission                         :milestone, submission, 2027-01-22, 0d
    P8 Presentation                    :p8, 2027-01-23, 7d
    Final examination/presentation     :milestone, exam, 2027-01-29, 0d
```

### P0 – Setup and decisions (12.–14.12.)
- Pull latest `origin/main`, add `vorlage` remote, commit these docs (by the group).
- Group meeting: go through ADR-001 … ADR-019, set each to `angenommen` or change it; **choose new feature(s)** (ADR-017).
- Review the AI-drafted Vermietung model (`fachmodell.md`, `verhalten.md`, REGEL-15 … 29) and fill »was geprüft, was korrigiert« in the logbook.
- **Done when:** ADR statuses set, logbook entry for 2026-12-12 written.

### P1 – Finish the domain model (15.–20.12.)
- Leitfaden steps 1–4 for **Bestand** and **Meldungen/Aufgaben** (use LF-01…14, LF-32…48 and the ⟡ proposals in `docs/glossar.md`).
- Steps 5–8: bausteine, Zustände (Meldung, Aufgabe, Mieteinheit), REGEL-02…14 into the new format, new rules from N-xx findings, aggregates.
- Add N-01 … N-17 to `model/log.md` as findings; answer or keep open the F-questions.
- Leitfaden Teil 3 for the tenant app (`model/mieter-app.md`): steps 1'/2', then 3–8.
- **Done when:** Abschlusscheck P1 passes for all mandatory areas (another team could build from `model/`).

### P2 – PIM YAML and generator (21.12.–3.1., lighter over the holidays)
- Copy the VL06 generator into `generator/`, raise templates to Spring Boot 4 / Java 21, PostgreSQL + Flyway (ADR-002, 007).
- Extend the metamodel (M2) + validator + templates: `rolle` on commands (ADR-011), references to other aggregates by number,
  domain events publishing (ADR-006), `erlaubteAktionen` in responses (ADR-003), Problem Details (ADR-012).
- Write `modell/*.yaml` for each aggregate: Mietverhaeltnis, Interessent, Mieter, Mieteinheit, Objekt, Eigentuemer, Meldung, Aufgabe, Dienstleister, Termin.
- **Done when:** `mietverhaeltnis.yaml` generates a project that passes the VL06 tests + ArchitekturTest on Spring Boot 4.

### P3 – Backend Vermietung (4.–10.1.)
- Aggregates Mietverhältnis, Interessent, Mieter: hand-written rules + acceptance tests (REGEL-01, 15–29; ADR-013 values).
- Characterization tests for 3–5 key rules on the legacy system (Kündigung month end, REGEL-01, REGEL-26).
- **Done when:** all Vermietung rules have a green test; `POST /mietverhaeltnisse/{nr}/kuendigen` works against PostgreSQL.

### P4 – Backend Bestand and Vorgänge (8.–14.1.)
- Mieteinheit reacts to Vermietung events; Objekt/Eigentümer CRUD with rules; Meldung/Aufgabe state machines; Termin with typed reference.
- Read models: dashboard, vacancy report.

### P5 – Security, events, API freeze (11.–16.1.)
- JWT login, roles per command, object-level rights for MIETER; integration tests for events (Kündigung → Einheit + Termin).
- Freeze `openapi.yaml` v1 for the clients.

### P6 – Clients and new features (11.–18.1., in parallel)
- Generate TS client from OpenAPI; Angular admin screens for the main AFs (Mietverhältnis lifecycle, Meldung → Aufgabe).
- Tenant PWA: login, own tenancy, **NF-1 report damage**, status list; **NF-2 notifications** if chosen.

### P7 – Tests, docs, logbook (18.–21.1.)
- Fill the »Regel → Test → Ergebnis« table in `progress.md`; export `fachmodell.pdf`, `verhalten.pdf`, `regelkatalog.pdf` (log.md open task).
- Logbook complete with decisions, discarded options and AI use.

### P8 – Presentation (23.–29.1.)
- Demo script: (1) a rule in four places in PHP → (2) the rule in the model → (3) change `KUENDIGUNGSFRIST_MONATE` 3 → 6 in YAML, regenerate,
  test turns green (UE05 story) → (4) same API used by admin client and tenant app → (5) new feature.
- Each member can explain one ADR and one rule chain (Fundstelle → Regel → Code → Test) – oral exam.

## Suggested split (2–3 people)

| Person | Focus |
|---|---|
| A | Vermietung model + generator + backend Vermietung (TP1) |
| B | Bestand + Meldungen/Aufgaben model and backend (TP1) |
| C (or B later) | clients, tenant app, new features (TP2) |

## Risks

| Risk | Mitigation |
|---|---|
| Spring Boot 4 breaks the course generator templates | fix templates once in P2; fallback: generate for 3.5, document in ADR (not preferred) |
| Event handling too complex for the time | fallback in ADR-006: application service updates both aggregates in one transaction |
| AI-drafted model not understood by everyone | review session in P0; everyone explains one part before coding |
| Holidays reduce capacity | P2 is designed to be done alone and in small steps |
