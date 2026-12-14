# ADR-013 · Kündigungsfrist in Kalendermonaten mit Monatsende-Regel

| Feld | Wert |
|---|---|
| Status | angenommen (Gruppenentscheidung; nach Lehrbeispiel) |
| Datum | 2026-12-14 |
| Betrifft | Vermietung, REGEL-23 |

## Kontext

Das Altsystem rechnet `noticeDate->modify('+3 months')` im Controller (`TenancyController::terminate`). Bei Monatsenden
läuft das Datum über: 30.11.2026 → 02.03.2027, 31.08.2026 → 01.12.2026. Der Parameter `app.notice_period_months` wird nicht genutzt.
Ein Kündigungsdatum vor Mietbeginn wird nicht abgelehnt (P1-Arbeitsunterlage).

## Entscheidung

- **Kündigungsfrist** ist eine benannte Konstante im PIM: `KUENDIGUNGSFRIST_MONATE: 3` (E-23).
- Mietende = Kündigungsdatum **plus Frist in Kalendermonaten**; der Kalendertag bleibt; fehlt er im Zielmonat, gilt dessen
  letzter Tag (Java `LocalDate.plusMonths`). **Bewusste Verhaltensänderung** gegenüber dem Altsystem.
- Vorbedingungen: Mietverhältnis ist aktiv; Kündigungsdatum ≥ Mietbeginn. Eine Kündigung verlängert ein befristetes
  Mietverhältnis nicht (E-23, Annahme F-17).
- Akzeptanzbeispiele (fest): 15.10.2026 → 15.01.2027 · 30.11.2026 → 28.02.2027 · 31.08.2026 → 30.11.2026 · 31.01.2027 → 30.04.2027;
  Beginn 01.02.2026, Kündigung 31.01.2026 → Ablehnung (422).

## Betrachtete Alternativen

- **Altsystem-Verhalten übernehmen** (Überlauf in den Folgemonat) (verworfen): fachlich nicht gewollt laut Spec VL07/VL08.
- **Frist in Tagen (90)** (verworfen): Fehlervariante aus UE08.

## Konsequenzen

- Charakterisierungstest am Altsystem dokumentiert den alten Wert, Abnahmetest im Ziel den neuen – die Abweichung ist begründet.

## Prüfung

- `MietverhaeltnisRegelnTest` mit den obigen Sollwerten; Fehlerprobe »90 Tage« schlägt fehl.

## Quellen

P1-Arbeitsunterlage, VL07 (Folien 13–18), VL08 `docs/kuendigung-spec.md`, REGEL-23, `model/log.md` E-23.
