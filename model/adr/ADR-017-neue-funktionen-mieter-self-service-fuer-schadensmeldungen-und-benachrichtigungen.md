# ADR-017 · Neue Funktionen: Mieter-Self-Service für Schadensmeldungen und Benachrichtigungen

| Feld | Wert |
|---|---|
| Status | angenommen (Gruppenentscheidung) |
| Datum | 2026-12-14 |
| Betrifft | neue Fachanforderungen |

## Kontext

Die Aufgabe verlangt eine oder zwei neue Funktionen nach Wahl der Gruppe. Im Altsystem haben Mieter keinen Zugang;
Meldungen werden telefonisch angenommen und von Mitarbeitenden erfasst (LF-33), Mieter werden nur per Druckbrief informiert (LF-40).
Leitfaden Teil 3 beschreibt die Mieter-App ohne Altsystem (Schritte 1' und 2').

## Entscheidung

Beide Funktionen werden als neue Anforderungen umgesetzt:

1. **NF-1 Mieter meldet Schaden selbst (Mieter-App)**: angemeldeter Mieter wählt sein Mietverhältnis bzw. seine Einheit,
   erfasst Kategorie, Beschreibung, optional Fotos; sieht Status und Verlauf seiner Meldungen (nicht interne Notizen).
   Neue Regeln u. a.: Mieter darf nur für eigene laufende Mietverhältnisse melden; interne Felder sind nicht sichtbar.
2. **NF-2 Benachrichtigung bei Statuswechsel**: bei Statuswechsel einer Meldung und bei geplanten Terminen (Handwerker,
   Übergabe) erhält der Mieter eine Benachrichtigung (E-Mail, in der PWA zusätzlich Push). Ersetzt den Druckbrief (LF-40).
   Umsetzung als Reaktion auf Domänenereignisse (ADR-006), Versand hinter einem Port (`Benachrichtigungsdienst`).

Andere erwogene Kandidaten waren eine Fristenübersicht (B-07), Entwurf verwerfen (E-26) und strukturierte Zählerstände
(F-14); sie werden nicht anstelle von NF-1 und NF-2 umgesetzt.

## Betrachtete Alternativen

- **Nur Abrechnung nachbauen** (verworfen): keine neue Funktion.
- **Online-Mietvertragsunterschrift**: rechtlich und technisch zu groß für das Semester.

## Konsequenzen

- NF-1 braucht Leitfaden Teil 3 (Ziele/Akteure, Anwendungsfälle) und erweitert Glossar, Kontexte und Rechte (Rolle MIETER, ADR-011).
- NF-2 braucht einen Mail-Adapter (für Entwicklung z. B. Mailpit-Container).

## Prüfung

- Je Funktion Anwendungsfall in `model/mieter-app.md`, Regeln im Regelkatalog, Abnahmetests.

## Quellen

Leitfaden Teil 3 (VL 9), VL01 (»Self-Service für Mieter«), `docs/legacy_funcs.md` LF-33, LF-40.
