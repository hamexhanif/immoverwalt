# ADR-018 · Sprache und Benennung im Code

| Feld | Wert |
|---|---|
| Status | vorgeschlagen (von der Gruppe zu bestätigen) |
| Datum | 2026-12-12 |
| Betrifft | Code, API, Modell |

## Kontext

Die Fachsprache (Ubiquitous Language) ist deutsch (`model/glossar.md`). Das Altsystem mischt englische Klassennamen
(`Tenancy`, `RentalUnit`) mit deutschen URLs und Oberflächentexten. Die Lehrbeispiele verwenden deutsche Namen ohne Umlaute.

## Entscheidung

- **Fachliche Namen deutsch** und exakt wie im Glossar: `Mietverhaeltnis`, `Mieteinheit`, `kuendigen()`, `Kuendigungsfrist`.
  Umlaute werden ersetzt (ä → ae, ö → oe, ü → ue, ß → ss), damit Java-, Datei- und URL-Namen unverändert bleiben.
- **Technische Namen englisch bzw. Framework-üblich** (`Controller`, `Repository`, `Config`), Paketnamen deutsch wie im Generator
  (`kern`, `anwendung`, `schnittstelle`, `ablage`).
- REST-Pfade deutsch im Plural (`/mietverhaeltnisse`, `/mieteinheiten`, `/meldungen`).
- Enum-Werte deutsch in Großbuchstaben (`AKTIV`, `GEKUENDIGT`).

## Betrachtete Alternativen

- **Alles englisch** (verworfen): Bruch zwischen Modell und Code; Übersetzungsfehler (»Tenancy« vs. »Lease«).

## Konsequenzen

- Neue Begriffe zuerst ins Glossar, dann in Code.

## Prüfung

- Review-Checkliste: Jeder Klassenname in `kern` steht im Glossar.

## Quellen

VL03 (Fachsprache), VL05/VL06-Beispiele, `model/glossar.md`.
