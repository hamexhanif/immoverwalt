# CLAUDE.md – Project guide for Claude Code

University project **Model Driven Software Development** (TH Brandenburg, WiSe 2026/27).
We transform the legacy system **ImmoVerwalt** (PHP 7.4 / Symfony 4.4, in this repository root) into a
**headless Java / Spring Boot backend** with a REST/OpenAPI contract, an **Angular admin client** and a
**tenant app (PWA)** – **through explicit models** (PIM → PSM → code), not by translating PHP line by line.
We also add one or two new features (proposal: ADR-017).

## Read first (in this order)

1. `docs/progress.md` – where we are right now
2. `docs/todo.md` – next concrete steps
3. `docs/Plan.md` – structure of the legacy system and target structure
4. `docs/legacy_funcs.md` – all 64 legacy functions (LF-01 … LF-64) with Fundstellen
5. `model/` – the domain model (Leitfaden steps 1–8): `glossar.md`, `anwendungsfaelle.md`, `kontexte.md`,
   `fachmodell.md`, `verhalten.md`, `regelkatalog.md`, `log.md` (decisions E-xx, questions F-xx, findings B-xx), `logbuch.md`
6. `model/adr/README.md` – architecture decisions ADR-001 … ADR-019
7. `docs/glossar.md` – project glossary (legacy name ↔ domain term ↔ Java name)
8. `docs/dev_plan.md` – phases until the final presentation

## Hard rules

- **Never commit, push, or change git remotes/branches** unless the user explicitly asks in this session.
- **Do not modify legacy files** (`src/`, `templates/`, `config/`, `migrations/`, `tests/`, `public/`, `docker/`,
  `composer.*`, `docker-compose.yml`). They are the evidence for every Fundstelle and must stay mergeable with
  `git pull vorlage main`. Exception: only if the user asks for a characterization test.
- **Every statement about the legacy system needs a Fundstelle** (file + method, line if useful). If you cannot find one,
  mark it as **Annahme**.
- **Ist vs. Soll:** keep »Befund« (what PHP does) separate from »Zielentscheidung« (what the target does). A deviation from legacy
  behaviour is only allowed with an entry E-xx in `model/log.md` (domain) or an ADR (architecture).
- **Use the domain terms from `model/glossar.md` exactly.** New term → glossary first, then code. Do not invent synonyms
  (»Mietverhältnis«, never »Mietvertrag«; »Mieteinheit«, »Übergabe«, »Kündigung« vs. »Aufhebung«).
- **Tests before code (SDD, ADR-009):** expected values come from the spec / Regelkatalog and are fixed **before** writing
  the implementation. Never change an expected value to make a test pass – report the mismatch instead.
- **Generated code is never edited by hand** (files with header »ERZEUGT … nicht von Hand ändern«). Change the YAML model or the
  Jinja2 template and regenerate. Hand-written rules live in `von_hand/` classes.
- **`kern` packages stay framework-free** (no Spring, Jakarta, JPA imports) – checked by ArchUnit.
- After you helped with something substantial, add a short line to the »KI-Einsatz« part of the current entry in
  `model/logbuch.md` (what was asked, what the group must still check). The group decides; you propose.
- Ask before deleting files or making large refactors.

## Repository layout

```
/ (legacy, unchanged)  src/ templates/ config/ migrations/ tests/ docker/ public/ composer.json docker-compose.yml
model/                 domain model (German, graded): glossar, anwendungsfaelle, kontexte, fachmodell, verhalten,
                       regelkatalog, log, logbuch, adr/
docs/                  working docs: Plan.md, legacy_funcs.md, glossar.md, dev_plan.md, progress.md, todo.md
modell/                (planned) PIM YAML per aggregate + plattform/*.yaml          – ADR-008
generator/             (planned) M2M transformiere.py + M2T generiere_psm.py + vorlagen/ (from VL06) – ADR-008
backend/               (planned) Spring Boot 4, Java 21, Maven                       – ADR-002
frontend-verwaltung/   (planned) Angular admin client                                – ADR-016
mieter-app/            (planned) PWA for tenants                                     – ADR-016/017
docker-compose.ziel.yml (planned) PostgreSQL 5434, backend 8081, Mailpit             – ADR-019
```

## Target architecture (short)

- One Spring Boot app, one package per bounded context: `de.thb.immoverwalt.{bestand,vermietung,vorgaenge,abrechnung,gemeinsam}` (ADR-005).
- Each context has `kern` (aggregates, value objects, rules, events, repository ports) · `anwendung` (service: load → command → save → publish)
  · `schnittstelle` (REST controller, request/response DTOs) · `ablage` (JPA adapter) (ADR-004).
- Aggregates reference other aggregates **only by business number** (`Vertragsnummer`, `Einheitsnummer`, `Mieternummer` …) (ADR-010).
- Cross-aggregate effects via domain events, e.g. `MietverhaeltnisGekuendigt` → Mieteinheit becomes `GEKUENDIGT`, move-out appointment created (ADR-006).
- Errors: state not allowed → `ZustandVerletzt` → 409; rule violated → `RegelVerletzt` (with REGEL-nn) → 422; Problem Details (ADR-012).
- Security: JWT bearer, roles `ADMINISTRATION`, `OBJEKTVERWALTUNG`, `VERMIETUNG`, `MIETER`; checked server-side per command (ADR-011).
- API paths German plural: `/mietverhaeltnisse/{vertragsnummer}/kuendigen` (ADR-003, ADR-018).

## Naming

German domain names without umlauts (ä→ae, ö→oe, ü→ue, ß→ss): `Mietverhaeltnis`, `kuendigen()`, `Uebergabe`, enum `GEKUENDIGT`.
Technical suffixes as in the course generator: `…Basis`, `…Service`, `…Controller`, `…Anfrage`, `…Ablage`, `…Eintrag`.

## Commands

Legacy system (for checking behaviour):
```bash
docker compose up -d                       # http://localhost:8080  (admin/admin, verwalter/verwalter, vermieter/vermieter)
docker compose logs -f php                 # wait for "[immoverwalt] Bereit"
docker compose exec php php bin/console debug:router
docker compose exec php php bin/console doctrine:mapping:info
docker compose exec php vendor/bin/phpunit
docker compose exec php composer reset-db  # reset demo data
```

Target system (once created – keep this section updated):
```bash
python generator/transformiere.py modell/mietverhaeltnis.yaml modell/plattform/spring_datenbank.yaml build/psm-mietverhaeltnis.yaml
python generator/generiere_psm.py build/psm-mietverhaeltnis.yaml backend --von-hand modell/von_hand
docker compose -f docker-compose.ziel.yml up -d
mvn -f backend/pom.xml verify
```

## Workflow for one aggregate (repeat per aggregate)

1. Check `model/` for the aggregate: states (`verhalten.md`), rules (`regelkatalog.md`), decisions (`log.md`). Missing → do Leitfaden steps first.
2. Write/extend the PIM YAML in `modell/` (commands with `von`, `nach`, `regel`, `vorbedingung`, `nachbedingung`, `ereignis`, `rolle`).
3. Write the acceptance test table (spec) with fixed expected values; write the hand tests in `von_hand/`.
4. Generate (M2M + M2T). Implement only the hand-written rule methods. Run `mvn verify`.
5. Update `docs/progress.md` (rule → test → result) and `docs/todo.md`; propose a logbuch entry.

## Writing style for docs

- `model/` and `model/adr/` in **German** (graded, same language as lectures). `docs/` helper files may be English.
- Markdown tables, Mermaid diagrams as text; keep Fundstellen in backticks.
- Plain, humble wording; mark assumptions as »Annahme«.
