# ADR-002 · Zielplattform Java 21 und Spring Boot 4

| Feld | Wert |
|---|---|
| Status | vorgeschlagen (von der Gruppe zu bestätigen) |
| Datum | 2026-12-12 |
| Betrifft | Backend |

## Kontext

Das Altsystem läuft auf PHP 7.4 und Symfony 4.4 – beide ohne Herstellersupport. VL06 fordert: »Unterstützte Plattform
auswählen und Entscheidung begründen«. Die Lehrbeispiele (VL05/VL06) erzeugen Spring Boot 3 mit Java 17.
Stand Dezember 2026: Die OSS-Unterstützung für Spring Boot 3.5 endete am 30.06.2026, für 4.0 endet sie am 31.12.2026;
4.1 (Juni 2026) und 4.2 (November 2026) werden unterstützt.

## Entscheidung

- **Java 21 (LTS)**, **Spring Boot 4.x in der jeweils aktuellen unterstützten Linie** (bei Projektstart 4.1 oder 4.2),
  Build mit **Maven**.
- Die Vorlagen des VL06-Generators (`pom.xml.j2`) werden auf Spring Boot 4 angehoben; Abweichungen zu den Lehrbeispielen
  werden in `progress.md` notiert.

## Betrachtete Alternativen

- **Spring Boot 3.5 / Java 17 wie in den Lehrbeispielen** (verworfen): keine kostenlosen Sicherheitsupdates mehr –
  wir würden das Legacy-Problem »Plattform ohne Support« wiederholen.
- **Java 25 (LTS)**: möglich; verworfen, weil Java 21 auf den Rechnern der Gruppe und auf dipa sicher verfügbar ist.
  Wechsel ist später mit geringem Aufwand möglich.
- **Gradle**: verworfen, weil die Lehrbeispiele Maven nutzen.

## Konsequenzen

- Spring Boot 4 bringt Breaking Changes gegenüber 3.x (u. a. Jakarta EE 11, Jackson 3, modularisierte Starter) –
  Beispielcode aus dem Netz und aus den Vorlesungen muss teilweise angepasst werden.
- Vor Abgabe auf die aktuelle Patch-Version heben.

## Prüfung

- `mvn -v` / `java -version` in der README dokumentiert; CI-Build (falls eingerichtet) nutzt dieselbe Version.
- Die VL06-Tests (`ArchitekturTest`, Regeltests) laufen mit der neuen Version grün.

## Quellen

VL06 (Verbesserungsziele, Folie 10), spring.io Support-Policy, Stand 12/2026.
