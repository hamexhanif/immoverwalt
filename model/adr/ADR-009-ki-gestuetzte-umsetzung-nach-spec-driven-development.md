# ADR-009 · KI-gestützte Umsetzung nach Spec-Driven Development

| Feld | Wert |
|---|---|
| Status | angenommen (Vorgabe der Lehrveranstaltung) |
| Datum | 2026-12-14 |
| Betrifft | Arbeitsweise |

## Kontext

Nicht jede Fachregel ist sinnvoll generierbar (z. B. Datumsrechnung, Übernahme von Werten). VL07/VL08 zeigen Spec-Driven
Development mit einem LLM (Qwen auf dipa, Claude, Copilot). LLM-Ausgaben sind probabilistisch und können lesbaren, aber fachlich falschen Code liefern.

## Entscheidung

- Für von Hand zu schreibende Teile gilt die Reihenfolge: **Spec** (Fachregel + Akzeptanzbeispiele mit festen Sollwerten)
  → **Rules** (`rules.md`: Vorgabe, Quelle, Prüfung) → **Tests zuerst** → LLM-Vorschlag → Mensch prüft und übernimmt → Tests grün.
- Sollwerte werden **vor** dem Codevorschlag festgelegt und nie an den Code angepasst. KI-Ergebnisse werden nicht
  ungeprüft übernommen; die Gruppe prüft und verantwortet die fachliche Korrektheit.
- Jeder KI-Einsatz wird im Logbuch (`model/logbuch.md`, Feld »KI-Einsatz«) festgehalten: Auftrag, übernommen, korrigiert.
- Der KI-Agent committet nicht selbst; Commits macht die Gruppe nach Review.

## Betrachtete Alternativen

- **LLM ohne Spec und Tests** (verworfen): nicht prüfbar, verletzt die Nachvollziehbarkeit (VL01, Folie 34).
- **Kein KI-Einsatz** (verworfen): KI-gestützte Synthese ist ausdrücklich Teil der Lehrveranstaltung.

## Konsequenzen

- Zusätzlicher Aufwand für Specs und Testtabellen; dafür sind Abweichungen sofort sichtbar.
- `CLAUDE.md` und `rules.md` sind der Kontext für den Agenten (Context Engineering).

## Prüfung

- Für jede von Hand geschriebene Regel existiert eine Testtabelle mit Sollwerten in der Spec.
- Fehlervariante (z. B. 90 Tage statt 3 Kalendermonate) wird von den Tests erkannt (UE08).

## Quellen

VL07 (SDD), VL08 (Rules), UE07/UE08 (Qwen auf dipa).
