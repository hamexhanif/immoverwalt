# ADR-008 · Modellgetriebene Generierung mit YAML-PIM, PSM und Jinja2-Vorlagen

| Feld | Wert |
|---|---|
| Status | vorgeschlagen (von der Gruppe zu bestätigen) |
| Datum | 2026-12-12 |
| Betrifft | Werkzeugkette, `modell/`, `generator/` |

## Kontext

Kern der Lehrveranstaltung ist MDSD: Fachmodell (PIM) + plattformspezifische Festlegungen → PSM (M2M) → Code (M2T).
VL05/VL06 liefern einen Python-Generator (`transformiere.py`, `generiere_psm.py`, Jinja2-Vorlagen) für das Aggregat Mietverhältnis.

## Entscheidung

- Je Aggregat ein **PIM in YAML** unter `modell/` (Format wie `mietverhaeltnis.yaml` aus VL05/06: Wertobjekte,
  Aufzählungen, Felder, Teile, Zustand, Befehle mit `von/nach/regel/vorbedingung/nachbedingung/ereignis`).
- Eine **Plattformdatei** `modell/plattform/spring_datenbank.yaml` (Paket, Typabbildung, Ablage, API-Pfad).
- Wir **übernehmen und erweitern** den VL06-Generator unter `generator/` (M2M `transformiere.py`, M2T `generiere_psm.py`).
- **Generiert** (nie von Hand ändern): Wertobjekte, Aufzählungen, `…Basis`-Klasse mit Zustandsautomat und Ereignissen,
  Repository-Port, Service, Controller, Anfrageobjekte, JPA-Adapter, `openapi.yaml`, Testgerüst.
- **Von Hand** (`von_hand/`, wird beim Generieren nur beim ersten Mal kopiert): Unterklasse mit den Fachregeln
  (`vorbedingung…`, `nachbedingung…`), Abnahmetests, ArchitekturTest.
- Erweiterungen der Modellierungssprache (z. B. Rollen an Befehlen, Verweise auf andere Aggregate) werden als Änderung am
  Metamodell (M2) **und** an Validator und Vorlagen umgesetzt – siehe UE05 Aufgabe 5 (»4a Rolle abgelehnt / 4b Werkzeugkette«).

## Betrachtete Alternativen

- **Alles von Hand schreiben** (verworfen): verfehlt das Lernziel; Modell und Code laufen auseinander.
- **Alles per LLM erzeugen** (verworfen als alleiniger Weg): nicht deterministisch; das Modell wäre nur Prüfmaßstab (siehe ADR-009 für die Kombination).
- **Eclipse-Werkzeuge (EMF, Xtext, Acceleo)**: fachlich passend, aber hoher Einarbeitungsaufwand und nicht Teil der Übungen.

## Konsequenzen

- Die Generator-Vorlagen müssen für Spring Boot 4 (ADR-002), PostgreSQL (ADR-007), Rollen (ADR-011) und Ereignisse (ADR-006) erweitert werden.
- Eine Modelländerung (z. B. Kündigungsfrist 3 → 6 Monate) ist eine einzeilige YAML-Änderung + Neugenerierung – genau das zeigen wir in der Prüfung.

## Prüfung

- Generieren in einen frischen Ordner + `mvn test` ist grün (reproduzierbar).
- Generierte Dateien tragen den Kopf »ERZEUGT … nicht von Hand ändern«; `git diff` nach Neugenerierung ohne Modelländerung ist leer.

## Quellen

VL05, VL06, UE05, UE06, Generator in `VL06_Beispiel_PIM-zu-PSM/generator/`.
