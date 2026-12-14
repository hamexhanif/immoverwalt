# ADR-002 · Zielplattform Java 21 und Spring Boot 4.2.0

| Feld | Wert |
|---|---|
| Status | angenommen (Gruppenentscheidung) |
| Datum | 2026-12-14 |
| Betrifft | Backend |

## Kontext

Das Altsystem läuft auf PHP 7.4 und Symfony 4.4 – beide ohne Herstellersupport. VL06 fordert: »Unterstützte Plattform
auswählen und Entscheidung begründen«. Die Lehrbeispiele (VL05/VL06) erzeugen Spring Boot 3 mit Java 17.
Die Zielplattform soll mit Java 21 betrieben werden. Die Gruppe legt die genaue Spring-Boot-Version fest, damit die
Implementierung reproduzierbar ist und die Version zu Java 21 passt.

## Entscheidung

- **Java 21 (LTS)** und **Spring Boot 4.2.0** als neueste stabile Spring-Boot-Version für Java 21.
- Build mit **Maven**, entsprechend dem Lehrbeispiel und der Vertrautheit der Gruppe mit Maven.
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
- Java 21 und Spring Boot 4.2.0 während der Umsetzung konsistent verwenden.

## Prüfung

- `mvn -v` / `java -version` in der README dokumentiert; CI-Build (falls eingerichtet) nutzt dieselbe Version.
- Die VL06-Tests (`ArchitekturTest`, Regeltests) laufen mit der neuen Version grün.

## Quellen

VL06 (Verbesserungsziele, Folie 10), spring.io Support-Policy, Stand 12/2026.
