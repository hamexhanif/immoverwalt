# ADR-005 · Modularer Monolith mit einem Paket je Bounded Context

| Feld | Wert |
|---|---|
| Status | vorgeschlagen (von der Gruppe zu bestätigen) |
| Datum | 2026-12-12 |
| Betrifft | Backend-Struktur |

## Kontext

`model/kontexte.md` legt die Kontexte Bestand, Vermietung, Meldungen/Aufgaben (inkl. Termin) und Abrechnung (optional) fest.
Die Gruppe hat 2–3 Personen und ein Semester Zeit. Betrieb mehrerer Dienste ist nicht gefordert.

## Entscheidung

- **Ein** Spring-Boot-Deployable (`backend/`), darin je Kontext ein Top-Level-Paket:
  `de.thb.immoverwalt.bestand`, `.vermietung`, `.vorgaenge`, `.abrechnung` (später), `.gemeinsam`.
- Kontexte greifen **nicht** auf `kern`-Klassen anderer Kontexte zu; Verweise nur über fachliche Nummern
  (`Einheitsnummer`, `Mieternummer`) und Ereignisse (ADR-006).
- Eine Datenbank, aber getrennte Tabellen je Kontext (Präfix oder Schema je Kontext).

## Betrachtete Alternativen

- **Microservices je Kontext** (verworfen): Betriebsaufwand (Netz, verteilte Transaktionen, mehrere Datenbanken) ohne Nutzen für die Aufgabe.
- **Ein Paket für alles nach Technik (`controller/`, `service/` …)** (verworfen): wiederholt die Struktur des Altsystems.
- **Spring Modulith**: optional als Werkzeug zur Prüfung der Modulgrenzen; Entscheidung bei Bedarf in einer neuen ADR.

## Konsequenzen

- Kontextgrenzen sind im Code sichtbar und testbar; späteres Herauslösen bleibt möglich.
- Gemeinsame Wertobjekte (Geldbetrag, Zeitraum, Personenname) liegen in `gemeinsam.kern`.

## Prüfung

- ArchUnit-Regel: keine Abhängigkeit `vermietung.kern → bestand.kern` usw.

## Quellen

`model/kontexte.md`, VL03 (Kontexte), `model/log.md` E-12, E-17.
