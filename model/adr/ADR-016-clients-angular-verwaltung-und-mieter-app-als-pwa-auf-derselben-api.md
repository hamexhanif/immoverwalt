# ADR-016 · Clients: Angular-Verwaltung und Mieter-App als PWA auf derselben API

| Feld | Wert |
|---|---|
| Status | angenommen (Gruppenentscheidung) |
| Datum | 2026-12-14 |
| Betrifft | Teilprojekt Clients |

## Kontext

Die Semesteraufgabe besteht aus Spring Boot, Angular-Verwaltung und angebundener Mieter-App (VL06, VL07 Folie 19).
Die Twig-Oberfläche des Altsystems enthält Regeln (S-2).

## Entscheidung

- `frontend-verwaltung/`: **Angular 22.3.x** für die Mitarbeitenden; ersetzt die Twig-Oberfläche funktional für die
  migrierten Bereiche. **Node.js 24.15.0 oder höher** (LTS) und **TypeScript `~6.0.0`** werden verwendet; Angular 22
  benötigt TypeScript `>=6.0.0 <6.1.0`.
- `mieter-app/`: **PWA** (Angular mit Service Worker) für Mieter (neue Funktion, ADR-017).
- **RxJS 7.8.x** wird bei Bedarf eingesetzt, etwa für `HttpClient`, Router-Observables oder streambasierte Bibliotheken;
  es ist optional, wenn Signale genügen.
- Beide nutzen einen aus `openapi.yaml` **generierten TypeScript-Client** (z. B. `openapi-generator` typescript-angular).
- Clients zeigen Aktionen nur anhand von `erlaubteAktionen` aus der API (ADR-003).

## Betrachtete Alternativen

- **Twig-Oberfläche behalten und gegen neue API laufen lassen** (verworfen): Plattformwechsel unvollständig.
- **React/Vue**: technisch gleichwertig; verworfen, weil die Aufgabe Angular nennt.

## Konsequenzen

- Zweites Teilprojekt ist unabhängig vom Backend entwickelbar, sobald der API-Vertrag steht.

## Prüfung

- Kein Statusvergleich für Aktionen im Client-Code; E2E-Smoke-Test für »Mietverhältnis kündigen« und »Schaden melden«.

## Quellen

VL06 (Folien 13, 17), VL07 (Folie 19), VL01 (Zielarchitektur).
