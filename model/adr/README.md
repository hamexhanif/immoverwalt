# Architekturentscheidungen (ADR)

Architecture Decision Records für die Transformation von ImmoVerwalt (PHP/Symfony) nach Java/Spring Boot.

**Abgrenzung:** *Fachliche* Entscheidungen (Begriffe, Zustände, Regeln, Aggregatgrenzen) stehen als **E-01 … E-nn** in
[`../log.md`](../log.md) und im Regelkatalog. Hier stehen die *Architektur- und Technikentscheidungen*, die das
Fachmodell auf eine Plattform abbilden (PSM, Code, Werkzeugkette). Eine ADR verweist auf die E-Nummern, die sie voraussetzt.

**Status:** `vorgeschlagen` → `angenommen` (Gruppe hat zugestimmt) → ggf. `ersetzt durch ADR-0xx`.
Eine angenommene ADR wird nicht mehr umgeschrieben; Änderungen bekommen eine neue ADR.

**Aufbau jeder ADR:** Kontext · Entscheidung · Betrachtete Alternativen · Konsequenzen · Prüfung · Quellen
(wie `docs/ADR-001.md` im VL08-Beispiel, ergänzt um Alternativen).

| Nr. | Titel | Betrifft | Status |
|---|---|---|---|
| [ADR-001](ADR-001-transformation-ueber-das-fachmodell-statt-code-uebersetzung.md) | Transformation über das Fachmodell statt Code-Übersetzung | gesamtes Projekt | angenommen (Vorgabe der Lehrveranstaltung) |
| [ADR-002](ADR-002-zielplattform-java-21-und-spring-boot-4.md) | Zielplattform Java 21 und Spring Boot 4 | Backend | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-003](ADR-003-headless-backend-mit-rest-api-und-openapi-vertrag.md) | Headless-Backend mit REST-API und OpenAPI-Vertrag | Backend, Clients | angenommen (Vorgabe der Lehrveranstaltung) |
| [ADR-004](ADR-004-fachregeln-in-der-domaenenschicht-vier-schichten-je-kontext.md) | Fachregeln in der Domänenschicht – vier Schichten je Kontext | Backend-Architektur | angenommen (Vorgabe der Lehrveranstaltung) |
| [ADR-005](ADR-005-modularer-monolith-mit-einem-paket-je-bounded-context.md) | Modularer Monolith mit einem Paket je Bounded Context | Backend-Struktur | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-006](ADR-006-abstimmung-zwischen-aggregaten-ueber-domaenenereignisse.md) | Abstimmung zwischen Aggregaten über Domänenereignisse | Vermietung ↔ Bestand ↔ Vorgänge ↔ Abrechnung | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-007](ADR-007-persistenz-mit-postgresql-jpa-nur-im-adapter-und-flyway.md) | Persistenz mit PostgreSQL, JPA nur im Adapter und Flyway | Ablage | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-008](ADR-008-modellgetriebene-generierung-mit-yaml-pim-psm-und-jinja2-vorlagen.md) | Modellgetriebene Generierung mit YAML-PIM, PSM und Jinja2-Vorlagen | Werkzeugkette, `modell/`, `generator/` | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-009](ADR-009-ki-gestuetzte-umsetzung-nach-spec-driven-development.md) | KI-gestützte Umsetzung nach Spec-Driven Development | Arbeitsweise | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-010](ADR-010-fachliche-nummern-als-identitaet-und-vergabe-ueber-datenbanksequenzen.md) | Fachliche Nummern als Identität und Vergabe über Datenbanksequenzen | alle Aggregate, API | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-011](ADR-011-authentifizierung-mit-tokens-und-serverseitige-rechtepruefung.md) | Authentifizierung mit Tokens und serverseitige Rechteprüfung | Sicherheit | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-012](ADR-012-fehlerabbildung-409-fuer-zustand-422-fuer-fachregel-problem-details.md) | Fehlerabbildung: 409 für Zustand, 422 für Fachregel, Problem Details | Schnittstelle | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-013](ADR-013-kuendigungsfrist-in-kalendermonaten-mit-monatsende-regel.md) | Kündigungsfrist in Kalendermonaten mit Monatsende-Regel | Vermietung, REGEL-23 | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-014](ADR-014-umfang-der-transformation-pflichtbereiche-zuerst-abrechnung-zurueckgestellt.md) | Umfang der Transformation: Pflichtbereiche zuerst, Abrechnung zurückgestellt | Projektumfang | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-015](ADR-015-teststrategie-abnahmetests-mit-festen-sollwerten-und-charakterisierungstests.md) | Teststrategie: Abnahmetests mit festen Sollwerten und Charakterisierungstests | Qualitätssicherung | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-016](ADR-016-clients-angular-verwaltung-und-mieter-app-als-pwa-auf-derselben-api.md) | Clients: Angular-Verwaltung und Mieter-App als PWA auf derselben API | Teilprojekt Clients | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-017](ADR-017-neue-funktionen-mieter-self-service-fuer-schadensmeldungen-und-benachrichtigungen.md) | Neue Funktionen: Mieter-Self-Service für Schadensmeldungen und Benachrichtigungen | neue Fachanforderungen | vorgeschlagen (von der Gruppe zu bestätigen) – Auswahl offen |
| [ADR-018](ADR-018-sprache-und-benennung-im-code.md) | Sprache und Benennung im Code | Code, API, Modell | vorgeschlagen (von der Gruppe zu bestätigen) |
| [ADR-019](ADR-019-entwicklungsumgebung-monorepo-docker-compose-altsystem-parallel.md) | Entwicklungsumgebung: Monorepo, Docker Compose, Altsystem parallel | Repository, Betrieb | vorgeschlagen (von der Gruppe zu bestätigen) |

## Neue ADR anlegen

1. Nächste freie Nummer, Datei `ADR-0nn-kurzer-titel.md` (Kleinbuchstaben, Umlaute ausschreiben).
2. Abschnitte wie oben; jede Alternative mit Grund für die Ablehnung.
3. In diese Tabelle eintragen und im Logbuch (`../logbuch.md`) mit Datum erwähnen.
