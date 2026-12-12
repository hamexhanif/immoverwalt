# ADR-011 · Authentifizierung mit Tokens und serverseitige Rechteprüfung

| Feld | Wert |
|---|---|
| Status | vorgeschlagen (von der Gruppe zu bestätigen) |
| Datum | 2026-12-12 |
| Betrifft | Sicherheit |

## Kontext

Im Altsystem prüft der Server nur `/verwaltung` (Admin); alle anderen Rollen werden nie geprüft, die Aufhebung ist nur im
Template versteckt (B-02, E-22, F-01). Es gibt keinen CSRF-Schutz (N-17). Künftig greifen zwei Clients zu, darunter Mieter.

## Entscheidung

- **Spring Security** als OAuth2 Resource Server mit **JWT-Bearer-Tokens**. Für das Projekt stellt das Backend die Tokens
  selbst aus (Login-Endpunkt, Benutzer aus der Datenbank, BCrypt); ein externer Identity Provider (z. B. Keycloak) ist eine spätere Option.
- Rollen: `ADMINISTRATION`, `OBJEKTVERWALTUNG`, `VERMIETUNG` (aus dem Altsystem) und **neu** `MIETER` (Mieter-App).
- Rechte stehen am **Befehl im PIM** (Erweiterung der Modellsprache, UE05 »4b«), z. B. `aufheben: rolle: ADMINISTRATION`;
  der generierte Anwendungsservice prüft sie (`@PreAuthorize` bzw. explizite Prüfung). Zuordnung Rolle → Befehl ist bis zur Klärung von F-01 eine Annahme.
- **Objektbezogene Rechte** für Mieter: ein Mieter sieht nur eigene Mietverhältnisse und eigene Meldungen.
- Kein CSRF-Token nötig, da keine Cookie-Sitzung (Bearer-Header); CORS nur für die Client-Origins.

## Betrachtete Alternativen

- **Sitzungs-Cookie wie im Altsystem**: dann CSRF-Schutz Pflicht (VL06, Folie 10); für PWA umständlicher. Verworfen.
- **Rollen nur im Client prüfen** (verworfen): wiederholt Befund B-02.
- **Keycloak sofort**: realistischer, aber zusätzlicher Container und Einarbeitung; als spätere Option dokumentiert.

## Konsequenzen

- Rechte sind testbar (`@WithMockUser`-Tests je Befehl und Rolle).
- Die Modellsprache braucht ein neues Element `rolle` – Generator und Validator müssen erweitert werden (ADR-008).

## Prüfung

- Test: Rolle VERMIETUNG ruft `aufheben` auf → 403; ADMINISTRATION → 200.
- Test: Mieter A liest Meldung von Mieter B → 403/404.

## Quellen

VL06 (Folie 10, 18), UE05 Aufgabe 5, `model/log.md` E-22, F-01.
