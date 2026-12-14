# ADR-004 · Fachregeln in der Domänenschicht – vier Schichten je Kontext

| Feld | Wert |
|---|---|
| Status | angenommen (Vorgabe der Lehrveranstaltung) |
| Datum | 2026-12-14 |
| Betrifft | Backend-Architektur |

## Kontext

Fachlogik ist im Altsystem auf Controller, Services, Repositories und Templates verteilt (`docs/Plan.md` S-1, S-2).
Die Zielimplementierung soll Fachregeln ohne HTTP und Datenbank prüfen können. Diese ADR übernimmt die
ADR-001 aus den VL06/VL08-Beispielen für das ganze Projekt.

## Entscheidung

Jeder Kontext hat dieselben vier Pakete:

| Paket | Verantwortung | darf abhängen von |
|---|---|---|
| `kern` | Aggregate, Wertobjekte, Aufzählungen, Fachregeln, Domänenereignisse, Repository-**Ports** | nur Java-Standard + `gemeinsam.kern` |
| `anwendung` | Anwendungsservices: laden → fachlichen Befehl aufrufen → speichern → Ereignisse veröffentlichen; Rechteprüfung (ADR-011); kontextübergreifende Koordination über Anwendungsservice-Schnittstellen (ADR-006) | `kern`, Anwendungsservice-Schnittstellen anderer Kontexte nur für Koordination (ADR-006) |
| `schnittstelle` | REST-Controller, Anfrage-/Antwortobjekte, Übersetzung HTTP ↔ Befehl, Fehlerabbildung (ADR-012) | `anwendung`, `kern` (nur lesend) |
| `ablage` | Persistenzadapter: JPA-Einträge, Spring-Data-Repositories, Implementierung der Ports | `kern` |

Der Service berechnet **keine** Fachregel (z. B. keine Kündigungsfrist); das Aggregat entscheidet.

## Betrachtete Alternativen

- **Klassische Drei-Schichten-Architektur mit JPA-Entities als Fachmodell** (verworfen): Fachmodell, Persistenzmodell
  und Webmodell würden wieder zusammenfallen (VL01 Beobachtung 3).
- **Fachlogik in Services (anämisches Modell)** (verworfen): Regeln wären wieder über Services verteilt.

## Konsequenzen

- Mehr Klassen und explizite Abbildungen (Anfrage → Befehlsparameter, Aggregat ↔ JPA-Eintrag).
- Fachregeln sind mit reinen Unit-Tests prüfbar.

## Prüfung

- `ArchitekturTest` mit **ArchUnit**: `kern` hängt nicht von `org.springframework..`, `jakarta..`, `javax..` ab;
  `schnittstelle` greift nicht auf `ablage` zu; Kontexte greifen nur über `anwendung`-Schnittstellen oder Ereignisse aufeinander zu.

## Quellen

VL06 (Folien 12–16), VL08-Beispiel `docs/ADR-001.md`, `referenzen/ArchitekturTest.java`.
