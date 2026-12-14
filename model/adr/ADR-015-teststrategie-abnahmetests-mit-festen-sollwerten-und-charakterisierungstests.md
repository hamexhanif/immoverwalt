# ADR-015 · Teststrategie: Abnahmetests mit festen Sollwerten und Charakterisierungstests

| Feld | Wert |
|---|---|
| Status | angenommen (Gruppenentscheidung) |
| Datum | 2026-12-14 |
| Betrifft | Qualitätssicherung |

## Kontext

Das Altsystem hat 5 Tests, keiner prüft eine Fachregel. Für die Transformation müssen wir zeigen, dass Regeln
übernommen oder bewusst geändert wurden.

## Entscheidung

Testpyramide je Kontext:
1. **Fachregeltests** (JUnit 5, ohne Spring) für jede Regel aus `model/regelkatalog.md`, mit ausreichenden positiven,
   negativen und Grenzfalltests entsprechend der Regel. Tests heißen nach der Regel (z. B.
   `regel23_ende_drei_kalendermonate_nach_kuendigung`); Sollwerte kommen aus der Spec und stehen vor der Implementierung fest.
2. **Zustandsautomat-Tests** (generiert): jeder nicht erlaubte Übergang wirft `ZustandVerletzt`.
3. **Architekturtests** (ArchUnit, ADR-004/005).
4. **Adaptertests** mit Testcontainers (ADR-007).
5. **API-Tests** (`@WebMvcTest` / `MockMvc`) für Statuscodes und Rechte (ADR-011/012).
6. **Charakterisierungstests am Altsystem** für ausgewählte Regeln (dokumentiert in `model/log.md`): halten das Ist-Verhalten fest,
   damit jede Abweichung im Ziel als Entscheidung sichtbar ist.

## Betrachtete Alternativen

- **Nur End-to-End-Tests über die Oberfläche** (verworfen): langsam, schwer zuzuordnen.

## Konsequenzen

- Rückverfolgbarkeit Regel → Test über den Testnamen.

## Prüfung

- Vor Abgabe: Tabelle »Regel → Test → Ergebnis« in `docs/progress.md`.

## Quellen

VL01 (Charakterisierungstest, Folie 39), VL05/VL06 (Regeltests), UE05/UE08 (Sollwerte vorab).
