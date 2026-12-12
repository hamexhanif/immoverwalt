# ADR-010 · Fachliche Nummern als Identität und Vergabe über Datenbanksequenzen

| Feld | Wert |
|---|---|
| Status | vorgeschlagen (von der Gruppe zu bestätigen) |
| Datum | 2026-12-12 |
| Betrifft | alle Aggregate, API |

## Kontext

Das Altsystem vergibt Nummern als `Präfix + COUNT(*) + Offset` (MV-, ME-, AU-, OB-, EI-; `docs/legacy_funcs.md` N-01).
Das erzeugt Dubletten bei gleichzeitigen Anfragen. Mieter und Interessent haben gar keine fachliche Nummer (E-16).

## Entscheidung

- Jedes Aggregat hat eine **fachliche Identität**: Vertragsnummer `MV-nnnnn`, Meldungsnummer `ME-nnnnn`,
  Aufgabennummer `AU-nnnnn`, Objektnummer `OB-nnnn`, Eigentümernummer `EI-nnnn`, Einheitsnummer, **neu** Mieternummer `MI-nnnnn`
  und Interessentennummer `IN-nnnnn` (Präfixe für die neuen Nummern sind Annahmen, F-16).
- Die API verwendet ausschließlich diese Nummern in Pfaden und Verweisen; technische IDs bleiben in `ablage/`.
- Vergabe über **eine PostgreSQL-Sequenz je Nummernkreis** im Adapter; Startwerte wie im Altsystem (z. B. MV ab 1001).
- Nummern sind unveränderlich (REGEL-17).

## Betrachtete Alternativen

- **UUIDs in der API** (verworfen): für Sachbearbeitung nicht sprechend; Fachleute nennen Verträge »MV-01001«.
- **Zählen wie im Altsystem** (verworfen): Dubletten (N-01).

## Konsequenzen

- Das Format steht im Modell, das Verfahren in der Ablage (REGEL-17 »Entscheidung«).
- Neue Nummernkreise für Mieter und Interessent müssen mit dem Fachbereich bestätigt werden (F-16).

## Prüfung

- Test: 50 parallele Anlagen erzeugen 50 verschiedene Vertragsnummern.

## Quellen

REGEL-17, `model/log.md` E-16, F-16.
