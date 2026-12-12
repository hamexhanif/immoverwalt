# ADR-019 · Entwicklungsumgebung: Monorepo, Docker Compose, Altsystem parallel

| Feld | Wert |
|---|---|
| Status | vorgeschlagen (von der Gruppe zu bestätigen) |
| Datum | 2026-12-12 |
| Betrifft | Repository, Betrieb |

## Kontext

Das Gruppen-Repository enthält das Altsystem (für Fundstellen und Charakterisierungstests) und soll das Zielsystem aufnehmen.
Die Gruppe arbeitet mit VS Code, Claude Code im Terminal und Qwen auf dipa.

## Entscheidung

- **Ein Repository** (Monorepo): Altsystem bleibt unverändert im Wurzelverzeichnis (Pfade der Fundstellen bleiben gültig);
  neu: `modell/`, `generator/`, `backend/`, `frontend-verwaltung/`, `mieter-app/`, `docs/`.
- Eigene **Docker-Compose-Datei** `docker-compose.ziel.yml` für PostgreSQL (Port 5434), Backend (8081), Mailpit; das Altsystem
  läuft parallel auf 8080/5433 zum Vergleich.
- Beispieldaten des Ziels als Flyway-Migration im Profil `dev`, inhaltlich an `AppFixtures` angelehnt.
- `git pull vorlage main` für Korrekturen der Vorlage bleibt möglich, weil wir keine Altsystem-Dateien ändern.

## Betrachtete Alternativen

- **Getrenntes Repository für das Ziel** (verworfen): Fundstellen und Logbuch wären vom Code getrennt; Historie zeigt den Weg schlechter.
- **Altsystem in Unterordner verschieben** (verworfen): bricht alle Fundstellen-Pfade und `git pull vorlage main`.

## Konsequenzen

- Wurzelverzeichnis enthält PHP- und Java-Dateien nebeneinander; `CLAUDE.md` erklärt die Aufteilung.

## Prüfung

- `docker compose -f docker-compose.ziel.yml up -d` und `mvn -f backend/pom.xml verify` laufen auf einem frischen Klon.

## Quellen

Anleitung Projekt-Repository, README des Altsystems.
