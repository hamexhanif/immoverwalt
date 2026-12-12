# ADR-003 · Headless-Backend mit REST-API und OpenAPI-Vertrag

| Feld | Wert |
|---|---|
| Status | angenommen (Vorgabe der Lehrveranstaltung) |
| Datum | 2026-12-12 |
| Betrifft | Backend, Clients |

## Kontext

Das Altsystem rendert HTML auf dem Server; Fachregeln stecken auch in Templates (welche Aktion erlaubt ist).
Neue Clients (Angular-Verwaltung, Mieter-App als PWA) sollen dieselbe Fachlogik nutzen.

## Entscheidung

- Das Backend hat **keine eigene Oberfläche**. Alle Clients nutzen dieselbe **REST-API** (JSON).
- Der Vertrag steht als **OpenAPI 3.1** in `api/openapi.yaml` und wird aus dem PSM erzeugt (ADR-008).
- Ressourcen tragen fachliche Pfade und Nummern: `/mietverhaeltnisse/{vertragsnummer}`, Befehle als
  `POST /mietverhaeltnisse/{nr}/kuendigen` (wie VL06).
- Detailantworten enthalten **`erlaubteAktionen`** (z. B. `["kuendigen","aufheben"]`), damit Clients Buttons nicht
  selbst aus Zuständen ableiten (Gegenmittel zu Befund S-2).

## Betrachtete Alternativen

- **Server-Side-Rendering mit Thymeleaf** (verworfen): wiederholt die Kopplung UI ↔ Fachlogik; Mieter-App bräuchte trotzdem eine API.
- **GraphQL** (verworfen): Lehrveranstaltung und Generator arbeiten mit REST/OpenAPI; kein Mehrwert für die Aufgabe.
- **Code-first-OpenAPI (springdoc aus Annotationen)**: nur zur Anzeige (Swagger UI) zulässig, maßgeblich ist der erzeugte Vertrag.

## Konsequenzen

- Clients können aus `openapi.yaml` TypeScript-Clients erzeugen (ADR-016).
- Zustandsabhängige Sichtbarkeit wird serverseitig berechnet – eine Regel, ein Ort.

## Prüfung

- Vertragstest: Controller-Tests prüfen Pfade, Statuscodes und Schemas gegen `openapi.yaml`.
- Kein Client enthält Statusvergleiche wie `status == 'ACTIVE'` für Aktionen (Code-Review).

## Quellen

VL01 (Zielarchitektur, Folie 40), VL06 (OpenAPI, Folien 17–20).
