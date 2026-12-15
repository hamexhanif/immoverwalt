# Logbuch der Transformation

Projektgruppe: _Namen (2–3 Personen)_

Hier halten Sie Ihren Weg fest – nicht nur das Ergebnis. In der mündlichen Prüfung wird die Transformation
bewertet, vor allem der Weg dorthin: Welche Entscheidungen haben Sie getroffen, warum, und was haben Sie
verworfen? Schreiben Sie nach jeder Übung und jeder Arbeitssitzung einen kurzen Eintrag. Größere
Architekturentscheidungen dokumentieren Sie zusätzlich als ADR in `model/adr/`.

## Vorlage für einen Eintrag

```markdown
## JJJJ-MM-TT – Thema (z. B. Übung 3: Aggregate)

**Was wir gemacht haben:** …
**Entscheidung:** … **Begründung:** …
**Verworfen:** … (und warum)
**KI-Einsatz:** Wofür, mit welchem Auftrag? Was haben wir übernommen, was korrigiert?
**Offene Fragen:** …
**Artefakte:** z. B. model/fachmodell.md, Commit abc1234
```

## Einträge

## 2026-10-13 – Übung 2: Regeln

**Was wir gemacht haben:** Paare Regeln für Meldungen extrahieren
**Entscheidung:** REGEL-02 und REGEL-03 hinzufügen **Begründung:** -
**Verworfen:** -
**KI-Einsatz:** -
**Offene Fragen:** -
**Artefakte:** `model/regelkatalog.md`

## 2026-10-27 – Übung 2: Regeln (cont.)

**Was wir gemacht haben:** Paare Regeln für Meldungen vervollständigen
**Entscheidung:** REGEL-04 bis 14 hinzufügen **Begründung:** Die Regel ist noch zu wenig
**Verworfen:** -
**KI-Einsatz:** Copilot für Vorschläge für mögliche zusätzliche Regeln; anschließend die Regeln manuell testen und ebenfalls den Code  manuell analysieren.
**Offene Fragen:** Die Regeln sind nur noch für Meldungen, für andere Bereiche sind noch zu vervollständigen.
**Artefakte:** `model/regelkatalog.md`

## 2026-10-27 – Übung 4: Bausteine, Zustände, Regeln, Aggregate (Vermietung)

**Was wir gemacht haben:** Leitfaden Schritte 5–8 für die Vermietung: Bausteine (Entität, Wertobjekt, weggelassen) und Klassendiagramm, Zustandstabellen und -diagramme mit Fundstellen, Regeln als Vor-/Nachbedingung/Invariante (REGEL-01 überarbeitet, REGEL-15 bis 29 neu), Aggregate Mietverhältnis, Interessent, Mieter (Mieteinheit im Bestand).
**Entscheidung:** u. a. Merker `noticeGiven` entfällt (nur Zustand); Mieteinheit ist eigenes Aggregat und reagiert auf Ereignisse; Aufhebung nur durch Administration und nur aus aktiv/gekündigt; Kündigungsfrist als benannter Wert im Modell. **Begründung:** siehe `log.md`, E-13 bis E-26.
**Verworfen:** Mieteinheit im Aggregat Mietverhältnis (würde bei jeder Renovierung berührt); Übergabe als eigenes Aggregat; Kante aktiv → beendet für unbefristete Verträge.
**KI-Einsatz:** Claude für den Entwurf von `fachmodell.md`, `verhalten.md`, Regeln REGEL-15 bis 29 und Logbuch aus Code und VL 4 / UE 04. *(Gruppe: was geprüft, was korrigiert?)*
**Offene Fragen:** F-11 bis F-17 in `log.md` (u. a. Entwurf verwerfen, Nachmieter während der Kündigungsfrist, Kaution-Obergrenze).
**Artefakte:** `model/fachmodell.md`, `model/verhalten.md`, `model/regelkatalog.md`, `model/glossar.md`, `model/log.md`

## 2026-12-12 – Regelkatalog: Bestand und Termine (Entwurf)

**Was wir gemacht haben:** Routen (`debug:router`, 65 Routen) und Entitäten (`doctrine:mapping:info`, 18 Entitäten) mit `docs/legacy_funcs.md` abgeglichen; Regeln für Bestand und Termine aus dem Code rekonstruiert (REGEL-30 bis 39, Befund mit Fundstellen); Übersicht der Bereiche und Zuordnung Arbeitsblatt P1 (REGEL-11 / AF-V7 = REGEL-23 / AF-08) im Regelkatalog ergänzt.
**Entscheidung:** – (Entscheidungen in REGEL-30 bis 39 sind nur Vorschläge, noch keine E-xx)
**Verworfen:** -
**KI-Einsatz:** Claude hat die Docker-Befehle ausgeführt, den Code gelesen und REGEL-30 bis 39 entworfen. *(Gruppe: Fundstellen nachprüfen, v. a. REGEL-33 Einheitsnummer nicht eindeutig – Datenbankabfrage – und REGEL-36 Gegenbeobachtung 3 in der laufenden Anwendung nachstellen; Vorschläge entscheiden und als E-xx in `log.md` eintragen.)*
**Offene Fragen:** Eindeutige Einheitsnummer (betrifft ADR-010); Eigentümerwechsel; Folgen von »Verwaltung beendet«; Sperren einer vermieteten Einheit; Übergabetermin fest 10:00?
**Artefakte:** `model/regelkatalog.md`

## 2026-12-14 – Bestätigung der Architekturentscheidungen

**Was wir gemacht haben:** Gruppenentscheidungen zu ADR-001 bis ADR-019 in den ADRs und im Index nachgetragen.
**Entscheidung:** ADR-001…007 und ADR-009…019 angenommen; ADR-008 bleibt offen. NF-1 und NF-2 werden umgesetzt.
**Verworfen:** –
**KI-Einsatz:** GitHub Copilot (GPT-6-Luna) wird zur Unterstützung beim Aktualisieren der relevanten ADRs und der zugehörigen Dokumentation genutzt.
**Offene Fragen:** Muss der Datenbestand des Altsystems migriert werden? Welche Modellierungs-/Generatorlösung wird für ADR-008 gewählt?
**Artefakte:** `model/adr/`

## 2026-12-15 – Bestand (Leitfaden Schritte 1–4)

**Was wir gemacht haben:** 14 Routen des Bestands analysiert, AF-11 bis AF-14 formuliert, acht Begriffe im Glossar ergänzt und die Anwendungsfälle dem Kontext Bestand zugeordnet.
**Entscheidung:** Bestehende Entscheidungen E-02 und E-03 auf den Bestand angewendet. **Begründung:** siehe `log.md`.
**Verworfen:** Eigene Anwendungsfälle für reine Listen- und Detailansichten.
**KI-Einsatz:** OpenAI Codex für Quellcodeanalyse und Dokumentation, ChatGPT für Hinweise und Prüfung der Diffs. Manuelle Prüfung im Team steht noch aus.
**Offene Fragen:** F-01 und F-18 bis F-22 in `log.md`; Laufzeitprüfung steht noch aus.
**Artefakte:** `model/bestand.md`, `model/anwendungsfaelle.md`, `model/glossar.md`, `model/kontexte.md`, `model/log.md`.
