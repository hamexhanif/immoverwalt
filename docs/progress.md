# progress.md – Project status

_Last update: 2026-12-14_

## Repository state

| Item | State |
|---|---|
| Local clone | `main` = `origin/main` at `083eae6` (2026-10-27). **Pull first** – the group may have pushed since then. |
| `origin` | `https://github.com/hamexhanif/immoverwalt.git` (group repository) |
| `vorlage` remote | **missing** – add it so template fixes can be pulled (`docs/todo.md`) |
| Uncommitted files | the new docs from 2026-12-12 (`CLAUDE.md`, `docs/*`, `model/adr/*`) – not committed yet |

### Git history

| Commit | Date | Author | Content |
|---|---|---|---|
| `13bb457` | 2026-09-28 | Ilonka Wolpert | **First version**: legacy system Symfony 4.4 / PHP 7.4 + empty `model/fachmodell.md`, `model/regelkatalog.md` (REGEL-01 only) |
| `fc01696` | 2026-09-28 | Ilonka Wolpert | Docker: composer.lock checksum without line endings |
| `5e5e173` | 2026-09-28 | Ilonka Wolpert | README: Git prerequisite, ZIP download |
| `d709e28` | 2026-10-18 | hamexhanif | logbook template `model/logbuch.md` |
| `93764b0` | 2026-10-18 | hamexhanif | REGEL-02, REGEL-03 (Meldungen) |
| `c6fe1a7` | 2026-10-27 | hamexhanif | REGEL-04 … REGEL-14 (Meldungen/Aufgaben, old format) |
| `69f569c` | 2026-10-27 | Almonder | Leitfaden steps 1–4 for Vermietung: `bestand.md`, `anwendungsfaelle.md`, `glossar.md`, `kontexte.md` |
| `083eae6` | 2026-10-27 | Almonder | Leitfaden steps 5–8 for Vermietung: `fachmodell.md`, `verhalten.md`, `log.md`, REGEL-01 revised, REGEL-15 … REGEL-29 — **marked »to check«** |

## Modelling status (Leitfaden steps 1–8)

| Area | 1 Bestand(saufnahme) | 2 AF | 3 Glossar | 4 Kontexte | 5 Bausteine | 6 Zustände | 7 Regeln | 8 Aggregate |
|---|---|---|---|---|---|---|---|---|
| Vermietung | ✅ | ✅ AF-01…10 | ✅ | ✅ | ✅ (to review) | ✅ (to review) | ✅ REGEL-01, 15–29 (to review) | ✅ Mietverhältnis, Interessent, Mieter |
| Bestand | ❌ (only routes in `docs/legacy_funcs.md` LF-01…14) | ❌ (proposals AF-11…14) | ⟡ proposals in `docs/glossar.md` | partial | ❌ | ❌ | ❌ | ❌ |
| Meldungen/Aufgaben | ❌ (routes in LF-32…48) | ❌ (proposals AF-15…25) | ⟡ proposals | partial | ❌ | ❌ | ⚠ REGEL-02…14 in old format | ❌ |
| Abrechnung (optional) | – | – | – | listed | – | – | – | – (deferred, ADR-014) |

## Documentation status

| Artefact | State |
|---|---|
| `docs/Plan.md` – legacy structure + target structure | ✅ new (2026-12-12) |
| `docs/legacy_funcs.md` – 64 functions, findings N-01…N-17 | ✅ new |
| `model/adr/` – ADR-001…019 | ✅ ADR-001…007, ADR-009…019 angenommen; ADR-008 noch offen; Altdatenmigration in ADR-007 offen |
| `docs/glossar.md` – project glossary | ✅ new |
| `CLAUDE.md`, `docs/dev_plan.md`, `docs/todo.md` | ✅ new |
| `model/logbuch.md` | ⚠ last entry 2026-10-27; group names missing; »KI-Einsatz: was geprüft, was korrigiert?« still open |

## Known inconsistencies to resolve

1. **Rule numbers differ from the P1 worksheet:** the worksheet calls the Kündigung rule **REGEL-11** and the use case **AF-V7**;
   in our catalogue REGEL-11 is a Meldungen rule and Kündigung is **REGEL-23 / AF-08** (E-03). Keep ours, but add a mapping note in
   `regelkatalog.md` so reviewers find it.
2. REGEL-02 … REGEL-14 use the old format (no Vor-/Nachbedingung, no aggregate) – E-13.
3. Vermietung model files were drafted with AI support (logbuch 2026-10-27) and are marked »to check« in the commit message.

## Implementation status

| Part | State |
|---|---|
| PIM YAML (`modell/`) | not started |
| Generator (`generator/`) | not started (base: VL06 generator; target Java 21 / Spring Boot 4.2.0, ADR-002) |
| Backend | not started |
| Clients | not started |
| New features (ADR-017) | NF-1 Schadensmeldungen und NF-2 Benachrichtigungen angenommen |

## Rule → test → result (fill in during implementation)

| Regel | Aggregat | Test | Result |
|---|---|---|---|
| REGEL-23 Kündigung | Mietverhältnis | `MietverhaeltnisRegelnTest#regel23_*` | – |
| … | | | |
