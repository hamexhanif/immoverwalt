# ADR-007 · Persistenz mit PostgreSQL, JPA nur im Adapter und Flyway

| Feld | Wert |
|---|---|
| Status | angenommen (Gruppenentscheidung; Altdatenmigration offen) |
| Datum | 2026-12-14 |
| Betrifft | Ablage |

## Kontext

Das Altsystem nutzt PostgreSQL 13 mit Doctrine-Entities, die zugleich Fach- und Formularmodell sind.
VL06 zeigt zwei Ablagevarianten (Speicher, H2-Datenbank) und fragt, was für dauerhafte Speicherung nötig ist.

## Entscheidung

- **PostgreSQL 19** als neueste stabile Version per Docker Compose; Port getrennt vom Altsystem (Altsystem 5433).
- **Spring Data JPA nur in `ablage/`**: eigene JPA-Eintragsklassen (`…Eintrag`), Abbildung zum Aggregat im Adapter.
  Aggregate enthalten keine JPA-Annotationen (ADR-004).
- Schema mit **Flyway**-Migrationen (`db/migration`), keine automatische Schemaerzeugung (`ddl-auto=validate`).
- Wertobjekte als eingebettete Spalten (Zeitraum → `laufzeit_beginn`, `laufzeit_ende`; Geldbetrag → Betrag + Währung), wie im VL06-PSM.
- Optimistisches Sperren über eine Versionsspalte je Aggregat.
- Tests: Fachregeln ohne Datenbank; Adapter mit **Testcontainers (PostgreSQL)**; H2 nur für schnelle Generator-Beispiele.

## Betrachtete Alternativen

- **Doctrine-Schema 1:1 übernehmen** (verworfen): `css_class`, `show_in_list`, `notice_given` und polymorphe Termin-Verweise gehören nicht ins Zielmodell.
- **Datenmigration der Altdaten**: noch offen; klären, ob bestehende Altdaten übernommen werden müssen oder Beispieldaten
  im Zielschema genügen.
- **H2 dauerhaft** (verworfen): nicht produktionsnah, abweichendes SQL.

## Konsequenzen

- Mehr Abbildungscode im Adapter; dafür bleibt `kern` frei von Technik.
- Testcontainers braucht Docker auf dem Entwicklungsrechner (ist wegen des Altsystems ohnehin vorhanden).

## Offene Frage

Müssen Daten aus dem Altsystem migriert werden? Bis zur Klärung wird keine Entscheidung für oder gegen eine
Altdatenmigration vorausgesetzt.

## Prüfung

- Adaptertest: speichern → neu laden → Aggregat gleich (auch Wertobjekte, Teile wie Übergaben).
- `ddl-auto=validate` schlägt fehl, wenn Migration und Abbildung nicht übereinstimmen.

## Quellen

VL06 (Speicherung, Folien 21 ff.), UE06 Aufgabe 3, VL08 `rules.md` (Persistenz-Rule).
