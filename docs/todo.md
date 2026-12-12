# todo.md – Next concrete steps

_Tick items off here and move finished work into `progress.md`. Phases: see `dev_plan.md`._

## Now (P0 – setup and decisions)

- [ ] `git pull` – local clone is at `083eae6` (27.10.); check what the group pushed since then
- [ ] Add the template remote: `git remote add vorlage https://github.com/wolpert-coniant/thb_immoverwalt.git` then `git fetch vorlage`
- [ ] Read through and commit the new docs: `CLAUDE.md`, `docs/*`, `model/adr/*` (decide commit message together)
- [ ] Group meeting: set each ADR to `angenommen` / change it (`model/adr/README.md`)
  - [ ] ADR-002 platform (Spring Boot 4.x line + Java 21)
  - [ ] ADR-006 events vs. one transaction
  - [ ] ADR-011 JWT vs. session cookie
  - [ ] ADR-017 **choose the new feature(s)** (NF-1 tenant damage report, NF-2 notifications, or other)
- [ ] Confirm the meaning of »2 sub-projects« and the submission/presentation dates (Moodle)
- [ ] Review AI-drafted model files from 27.10. (`fachmodell.md`, `verhalten.md`, REGEL-15…29); fill »KI-Einsatz: was geprüft, was korrigiert« in `model/logbuch.md`
- [ ] Put group names into `model/logbuch.md`
- [ ] Logbook entry 2026-12-12: legacy analysis, function catalogue, ADRs, glossary (KI-Einsatz: Claude, drafts to be checked)

## P1 – domain model

- [x] Add mapping note in `model/regelkatalog.md`: P1 worksheet »REGEL-11 / AF-V7« = our REGEL-23 / AF-08
- [ ] Review REGEL-30 … REGEL-39 (Bestand, Termine; drafted 12.12. by Claude): check Fundstellen, decide the »Vorschlag« entries → E-xx in `model/log.md`
- [ ] **Decide REGEL-33 first:** Einheitsnummer is not unique system-wide (»WE 03 links« ×4) → adjust ADR-010 before writing `mieteinheit.yaml`
- [ ] Glossary: add Bestand/Termin terms used in REGEL-30…39 (Eigentümer, Eigentümernummer, Objekt, Objektnummer, Gebäude, Gebäudenummer, Einheitsnummer, Leerstand, Termin, Terminart) to `model/glossar.md`
- [ ] Add findings N-01 … N-17 (`docs/legacy_funcs.md` §7) to `model/log.md`; check each one in the running legacy app
- [ ] Bestand: `bestand.md` routes (LF-01…14), AF-11…14, glossary terms ⟡ → `model/glossar.md`, contexts
- [ ] Meldungen/Aufgaben: routes (LF-32…48), AF-15…25, glossary ⟡, contexts
- [ ] Steps 5–8 for Bestand: Mieteinheit (states only via events + sperren/Renovierung), Objekt with Gebäude, Eigentümer
- [ ] Steps 5–8 for Meldungen/Aufgaben: state machines Meldung + Aufgabe (REGEL-10 transitions), decide LF-38 bulk change, Termin reference
- [ ] REGEL-02 … REGEL-14 into the extended format (Vor-/Nachbedingung, Aggregat, Entscheidung)
- [ ] `model/mieter-app.md` (Leitfaden Teil 3) for the chosen new feature
- [ ] Old open tasks from `model/log.md`: PDF export, click-check B-01…B-03, B-10/B-11, Abschlusscheck P1

## P2 – PIM and generator

- [ ] Copy `VL06_Beispiel_PIM-zu-PSM/generator` into `generator/`; run it unchanged once (48 tests green) as baseline
- [ ] Raise `pom.xml.j2` to Spring Boot 4 / Java 21; fix templates until baseline is green again
- [ ] PostgreSQL + Flyway templates (`spring_datenbank.yaml` → real DB), Testcontainers test
- [ ] Metamodel extensions: `rolle`, `verweise` (by number), `ereignisse` published, `erlaubteAktionen`, Problem Details
- [ ] `modell/mietverhaeltnis.yaml` updated to our model (VERWORFEN, Kündigung ≥ Mietbeginn, REGEL numbers 15–29)
- [ ] YAML for Interessent, Mieter, Mieteinheit, Objekt, Eigentuemer, Meldung, Aufgabe, Dienstleister, Termin

## P3+ – implementation (details in `dev_plan.md`)

- [ ] Backend skeleton `backend/` + `docker-compose.ziel.yml` (PostgreSQL 5434, backend 8081, Mailpit)
- [ ] Vermietung rules + acceptance tests (ADR-013 values: 15.10.2026→15.01.2027, 30.11.2026→28.02.2027, 31.08.2026→30.11.2026, 31.01.2027→30.04.2027, before start → 422)
- [ ] Characterization tests on the legacy system (Kündigung month end, REGEL-01, REGEL-26)
- [ ] Bestand + Vorgänge backend, events, security, OpenAPI v1 freeze
- [ ] Angular admin client, tenant PWA, new feature(s)
- [ ] Rule → test → result table in `progress.md`; presentation demo script

## Questions for the lecturer / Fachbereich (copy to `model/log.md` if new)

- [ ] Is Spring Boot 4 fine, or does the course expect the Spring Boot 3 setup from the examples? (ADR-002)
- [ ] Is migrating the existing data required, or is new seed data enough? (ADR-007)
- [ ] Is the Abrechnung really optional for the final submission? (ADR-014)
