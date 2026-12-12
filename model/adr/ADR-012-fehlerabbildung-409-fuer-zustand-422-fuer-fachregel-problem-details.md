# ADR-012 · Fehlerabbildung: 409 für Zustand, 422 für Fachregel, Problem Details

| Feld | Wert |
|---|---|
| Status | vorgeschlagen (von der Gruppe zu bestätigen) |
| Datum | 2026-12-12 |
| Betrifft | Schnittstelle |

## Kontext

Im Altsystem enden Ablehnungen als Flash-Meldung mit Redirect. Eine API braucht unterscheidbare, maschinenlesbare Antworten.
VL06 zeigt: Zustandsprüfung → `IllegalStateException` → 409; Datumsregel → `IllegalArgumentException` → 422.

## Entscheidung

- Fachliche Ausnahmen im `kern`: `ZustandVerletzt` (Befehl im aktuellen Zustand nicht erlaubt) und `RegelVerletzt`
  (Inhalt verletzt eine Fachregel, trägt die Regelnummer, z. B. `REGEL-23`).
- Abbildung in `schnittstelle`: `ZustandVerletzt` → **409 Conflict**, `RegelVerletzt` → **422 Unprocessable Content**,
  nicht gefunden → 404, fehlende Rechte → 403, Validierungsfehler der Anfrage → 400.
- Antwortformat **Problem Details (RFC 9457)** mit zusätzlichem Feld `regel`.

## Betrachtete Alternativen

- **Generische 400 für alles** (verworfen): Client kann Zustand und Regel nicht unterscheiden.
- **Java-Standardausnahmen direkt** (`IllegalStateException`): wie VL06; verworfen zugunsten eigener Typen, damit nicht jede
  technische `IllegalStateException` als 409 erscheint.

## Konsequenzen

- Clients können Meldungen gezielt anzeigen (»Mietverhältnis ist nicht aktiv«, »Kündigung vor Mietbeginn«).

## Prüfung

- Controller-Test zu UE06 Aufgabe 5: ENTWURF kündigen → 409; Beginn 01.11.2026, Kündigung 15.10.2026 → 422 mit `regel: REGEL-23`.

## Quellen

VL06 (Folien 18–20), UE06 Aufgabe 5, RFC 9457.
