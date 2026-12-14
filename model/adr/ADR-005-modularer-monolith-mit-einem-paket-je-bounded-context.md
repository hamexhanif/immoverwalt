# ADR-005 · Modularer Monolith mit einem Paket je Bounded Context

| Feld | Wert |
|---|---|
| Status | angenommen (Gruppenentscheidung) |
| Datum | 2026-12-14 |
| Betrifft | Backend-Struktur |

## Kontext

`model/kontexte.md` legt die Kontexte Bestand, Vermietung, Meldungen/Aufgaben (inkl. Termin) und Abrechnung (optional) fest.
Die Gruppe hat 2–3 Personen und ein Semester Zeit. Betrieb mehrerer Dienste ist nicht gefordert.

## Entscheidung

- **Ein** Spring-Boot-Deployable (`backend/`), darin je Kontext ein Top-Level-Paket:
  `de.thb.immoverwalt.bestand`, `.vermietung`, `.vorgaenge`, `.abrechnung` (später), `.gemeinsam`.
- Kontexte greifen **nicht** auf `kern`-Klassen anderer Kontexte zu. Aggregate referenzieren andere Aggregate nur über
  fachliche Nummern (`Einheitsnummer`, `Mieternummer`); transaktionale Koordination erfolgt über Anwendungsservice-
  Schnittstellen, nachgelagerte Folgearbeit über Ereignisse (ADR-006).
- Eine Datenbank mit getrennten Tabellen je Kontext.
- **Spring Modulith** wird als unterstützendes Werkzeug eingesetzt, um Modulgrenzen sichtbar zu machen und zu prüfen.

## Betrachtete Alternativen

- **Microservices je Kontext** (verworfen): Betriebsaufwand (Netz, verteilte Transaktionen, mehrere Datenbanken) ohne Nutzen für die Aufgabe.
- **Ein Paket für alles nach Technik (`controller/`, `service/` …)** (verworfen): wiederholt die Struktur des Altsystems.
- **Mehrere Datenbanken** (verworfen): unnötiger Betriebs- und Transaktionsaufwand für den modularen Monolithen.

## Konsequenzen

- Kontextgrenzen sind im Code sichtbar und mit Spring Modulith prüfbar; späteres Herauslösen bleibt möglich.
- Gemeinsame Wertobjekte (Geldbetrag, Zeitraum, Personenname) liegen in `gemeinsam.kern`.

## Prüfung

- ArchUnit-Regel: keine Abhängigkeit `vermietung.kern → bestand.kern` usw.

## Quellen

`model/kontexte.md`, VL03 (Kontexte), `model/log.md` E-12, E-17.
