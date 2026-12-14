# ADR-014 · Umfang der Transformation: Pflichtbereiche zuerst, Abrechnung zurückgestellt

| Feld | Wert |
|---|---|
| Status | angenommen (Gruppenentscheidung) |
| Datum | 2026-12-14 |
| Betrifft | Projektumfang |

## Kontext

Der Leitfaden nennt Bestand, Vermietung und Meldungen/Aufgaben als Pflichtbereiche; die Abrechnung ist optional.
Das Altsystem hat 64 Funktionen (`docs/legacy_funcs.md`), davon 8 in der Abrechnung.

## Entscheidung

- **Iteration 1** (Pflicht): Vermietung (Aggregate Mietverhältnis, Interessent, Mieter), Bestand (Eigentümer, Objekt mit
  Gebäuden, Mieteinheit), Vorgänge (Meldung, Aufgabe, Dienstleister, Termin).
- **Abrechnung** wird zunächst zurückgestellt und nur umgesetzt, wenn nach den Pflichtbereichen Zeit bleibt; die Vermietung
  veröffentlicht trotzdem die Ereignisse, auf die die Abrechnung später reagieren kann (ADR-006).
- **Nicht übernommen**: `bookDeposit` (toter Code, LF-31), CSS-Statusfarbe (LF-62), Merker `noticeGiven` (E-14), Sammeländerung
  von Meldungen ohne Regeln (LF-38) – Letzteres nur, falls die Gruppe nicht anders entscheidet.
- Lesemodelle (Dashboard, Leerstand) werden als einfache Abfrage-Endpunkte umgesetzt, ohne eigenes Aggregat.

## Betrachtete Alternativen

- **Alles 1:1 übernehmen** (verworfen): Zeit reicht nicht; Abrechnung hat eigene fachliche Probleme (N-13, N-14).

## Konsequenzen

- Die Abrechnung bleibt dokumentiert (`docs/legacy_funcs.md` Abschnitt 4) und kann als Erweiterung folgen.

## Prüfung

- Jede LF in `docs/legacy_funcs.md` hat eine Spalte »Migrate?«; `docs/progress.md` verfolgt den Stand.

## Quellen

Leitfaden Modellierung (Pflichtbereiche), `docs/legacy_funcs.md`.
