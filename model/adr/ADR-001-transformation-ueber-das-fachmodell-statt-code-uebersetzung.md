# ADR-001 · Transformation über das Fachmodell statt Code-Übersetzung

| Feld | Wert |
|---|---|
| Status | angenommen (Vorgabe der Lehrveranstaltung) |
| Datum | 2026-12-12 |
| Betrifft | gesamtes Projekt |

## Kontext

ImmoVerwalt (PHP 7.4 / Symfony 4.4) soll auf eine neue Plattform. Die Fachregeln stehen verteilt in Templates,
Controllern, Services und Repositories (z. B. REGEL-01 an vier Orten, `docs/Plan.md` S-1 bis S-4).
Eine KI oder ein Werkzeug könnte den PHP-Code direkt nach Java übersetzen.

## Entscheidung

Wir transformieren nach dem **Hufeisenmodell**: Reverse Engineering vom PHP-Code zum Ist-Fachmodell (`model/`),
fachliche Zielentscheidungen auf Modellebene (Soll-Fachmodell, PIM), danach Forward Engineering zum Java-Code
(PSM, Generator, von Hand ergänzte Fachregeln). Jede übernommene Regel bekommt eine Kette
**Fundstelle → Zielregel → Implementierung → Abnahmetest**.

## Betrachtete Alternativen

- **Direkte Übersetzung PHP → Java** (verworfen): Controller bleibt Controller mit Fachlogik, verteilte Regeln bleiben
  verteilt; Ergebnis wäre ein Java-Monolith mit denselben fachlichen Legacy-Problemen (VL01, Folie 39).
- **Technisches Upgrade auf Symfony 7 / PHP 8.3** (verworfen): Ziel der Aufgabe ist ein Plattformwechsel und eine neue
  Architektur; ein Upgrade konserviert die Struktur.

## Konsequenzen

- Mehr Aufwand vor der ersten Zeile Java (Schritte 1–8 des Leitfadens).
- Abweichungen vom Altsystem sind erlaubt, müssen aber als Zielentscheidung im Logbuch (`model/log.md`) begründet sein.
- Das Fachmodell bleibt bei einem späteren erneuten Stackwechsel gültig (VL07, Folie 22).

## Prüfung

- Abschlusscheck P1: Eine andere Gruppe kann aus `model/` das System erklären, ohne PHP zu lesen.
- Für jede Regel in `model/regelkatalog.md` existiert ein Abnahmetest im Zielprojekt (siehe ADR-015).

## Quellen

VL01 (Hufeisenmodell, »Warum nicht einfach übersetzen lassen?«), Leitfaden Modellierung, VL07.
