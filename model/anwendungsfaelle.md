# Anwendungsfälle – Vermietung und Bestand (Leitfaden Schritt 2)

Die Routen der Vermietung und des Bestands aus `bestand.md` sind zu fachlichen Anwendungsfällen gebündelt: **Wer will was erreichen?**
Reine Anzeigen ohne Fachlogik sind keine eigenen Anwendungsfälle; sie stehen unten bei »Zugeordnete Ansichten«.

Nummerierung: AF-01 bis AF-10 für die Vermietung. AF-11 bis AF-14 für den Bestand (Vorschläge aus `docs/legacy_funcs.md`).
Meldungen/Aufgaben folgen anschließend (siehe Logbuch E-03).

## Akteure

| Akteur | Benutzer / Rolle im Altsystem | Aufgabe | Quelle |
|---|---|---|---|
| Sachbearbeitung Vermietung | `vermieter` / `ROLE_LETTING_MANAGER` | betreut Interessenten, Verträge, Übergaben | README (»Vermietung«), Fixtures |
| Objektverwaltung | `verwalter` / `ROLE_PROPERTY_MANAGER` | betreut Objekte und Einheiten; in der Vermietung nur angrenzend | README (»Objektverwaltung«) |
| Administration | `admin` / `ROLE_ADMIN` | alle Rechte; als einzige Rolle sieht sie »Aufhebung / fristlos« | `tenancy/show.html.twig` |

> Das Altsystem prüft die Rollen nicht (alle Routen nur `ROLE_USER`). Die Zuordnung Akteur → Anwendungsfall ist
> deshalb eine **Annahme** aus den Rollennamen und ist mit dem Fachbereich zu klären (Logbuch F-01).
> Das gilt auch für die Zuordnung von AF-11 bis AF-14 zur Objektverwaltung.

## Anwendungsfälle

| Nr. | Anwendungsfall | Akteur | Ziel (aus Sicht des Akteurs, ein Satz) | Routen | Bereich |
|---|---|---|---|---|---|
| AF-01 | Interessent erfassen und pflegen | Sachbearbeitung Vermietung | Ich halte jede Mietanfrage mit Kontakt und gewünschter Einheit fest und pflege ihren Stand bis zur Bewerbung oder Absage, damit keine Anfrage verloren geht. | `prospect_new`, `prospect_edit` | Vermietung |
| AF-02 | Besichtigung planen | Sachbearbeitung Vermietung | Ich vereinbare mit einem Interessenten einen Besichtigungstermin für eine Einheit, damit er sie ansehen kann und der Termin im Kalender steht. | `viewing_new` | Vermietung |
| AF-03 | Zusage erteilen | Sachbearbeitung Vermietung | Ich sage einem Interessenten die Einheit zu, damit er als Mieter übernommen und die Einheit für ihn reserviert wird. | `prospect_accept` | Vermietung |
| AF-04 | Mieter erfassen und pflegen | Sachbearbeitung Vermietung | Ich lege einen Mieter an oder ändere seine Daten, damit er Vertragspartner eines Mietverhältnisses werden kann. | `tenant_new`, `tenant_edit` | Vermietung |
| AF-05 | Mietverhältnis anlegen | Sachbearbeitung Vermietung | Ich erstelle für eine freie oder reservierte Einheit einen Vertragsentwurf mit Mietern, Laufzeit, Miete und Kaution, damit der Vertrag unterschrieben werden kann. | `tenancy_new` | Vermietung |
| AF-06 | Mieter eines Mietverhältnisses ändern | Sachbearbeitung Vermietung | Ich nehme einen Mieter in ein Mietverhältnis auf oder entferne ihn, damit alle Vertragspartner richtig eingetragen sind. | `tenancy_tenant` | Vermietung |
| AF-07 | Mietverhältnis aktivieren | Sachbearbeitung Vermietung | Wenn der Vertrag unterschrieben ist, mache ich das Mietverhältnis wirksam, damit die Einheit als vermietet gilt, der Einzug geplant ist und die Miete gefordert wird. | `tenancy_activate` | Vermietung |
| AF-08 | Mietverhältnis kündigen | Sachbearbeitung Vermietung (Annahme) | Ich erfasse eine eingegangene Kündigung mit Datum, damit das Mietende nach Kündigungsfrist feststeht und die Rückgabe geplant wird. | `tenancy_terminate` | Vermietung |
| AF-09 | Mietverhältnis aufheben | Administration | Ich beende ein Mietverhältnis sofort zu einem gewählten Datum (Aufhebung oder fristlose Kündigung), damit die Rückgabe ohne Kündigungsfrist geplant werden kann. | `tenancy_terminate_immediately` | Vermietung |
| AF-10 | Übergabe protokollieren | Sachbearbeitung Vermietung | Ich halte beim Einzug und beim Auszug Zählerstände, Schlüssel und Mängel fest; mit dem Auszug endet das Mietverhältnis und die Einheit wird wieder frei oder geht in die Renovierung. | `handover_new` | Vermietung |
| AF-11 | Eigentümer pflegen | Objektverwaltung | Ich erfasse einen Eigentümer und halte seine Kontaktdaten aktuell, damit ich ihn bei Fragen zu seinen Objekten erreichen kann. | `owner_new`, `owner_edit` | Bestand |
| AF-12 | Objekt anlegen und pflegen | Objektverwaltung | Ich lege ein Objekt mit Anschrift und Eigentümer an und pflege seine Daten, damit feststeht, welches Objekt ich für wen verwalte. | `property_new`, `property_edit` | Bestand |
| AF-13 | Gebäude pflegen | Objektverwaltung | Ich erfasse die Gebäude eines Objekts mit Bezeichnung und Anschrift und halte die Angaben aktuell, damit ich die Mieteinheiten dem richtigen Gebäude zuordnen kann. | `building_new`, `building_edit` | Bestand |
| AF-14 | Mieteinheit anlegen und pflegen | Objektverwaltung | Ich lege eine Mieteinheit im Gebäude an und pflege Typ, Fläche, Kaltmiete und NK-Vorauszahlung, damit die Angaben für die Vermietung aktuell sind. | `unit_new`, `unit_edit` | Bestand |

**Prüffrage:** Lässt sich jeder Anwendungsfall in einem Satz aus Sicht des Akteurs formulieren? – Ja, siehe Spalte »Ziel«.

## Zugeordnete Ansichten (kein eigener Anwendungsfall)

| Route | Was wird gezeigt? | gehört zu |
|---|---|---|
| `prospect_index` | Liste der Interessenten, Einstieg zu Besichtigung und Zusage | AF-01, AF-02, AF-03 |
| `viewing_index` | Liste der Besichtigungen | AF-02 |
| `tenant_index`, `tenant_show` | Liste, Suche und Detail der Mieter | AF-04 |
| `tenancy_index` | Liste der Mietverhältnisse mit Filter (laufende, Entwürfe, …) | AF-05 bis AF-10 (Einstieg) |
| `tenancy_show` | Detail eines Mietverhältnisses; alle Aktionen AF-06 bis AF-10 starten hier | AF-05 bis AF-10 (Einstieg) |
| `owner_index` | Liste der Eigentümer mit Anzahl der Objekte und Status | AF-11 |
| `owner_show` | Eigentümerdaten und zugehörige Objekte | AF-11 |
| `property_index` | Liste der Objekte mit Eigentümer und Anzahl der Gebäude | AF-12 |
| `property_show` | Objektdaten, Kennzahlen, Gebäude, Einheiten und Termine, Einstieg zur Gebäude- und Einheitenpflege | AF-12, AF-13, AF-14 |
| `unit_index` | Liste der Mieteinheiten mit Filter nach Status | AF-14 |
| `unit_show` | Einheitendaten, Mietverhältnisse, Mieter, Meldungen, Sollstellungen, Interessenten und Termine, Einstieg zur Vertragsanlage bei »frei« | AF-14, AF-05 |

## Ablauf der Anwendungsfälle

Die gestrichelten Pfeile im Bestand zeigen die Zuordnung der Stammdaten. Eine feste Reihenfolge der Pflege ist damit nicht vorgegeben.

```mermaid
flowchart LR
    AF01[AF-01 Interessent erfassen] --> AF02[AF-02 Besichtigung planen]
    AF02 --> AF03[AF-03 Zusage erteilen]
    AF01 --> AF03
    AF03 --> AF05[AF-05 Mietverhältnis anlegen]
    AF04[AF-04 Mieter erfassen] --> AF05
    AF05 --> AF06[AF-06 Mieter ändern]
    AF05 --> AF07[AF-07 aktivieren]
    AF07 --> AF10a[AF-10 Übergabe Einzug]
    AF07 --> AF08[AF-08 kündigen]
    AF07 --> AF09[AF-09 aufheben]
    AF08 --> AF10b[AF-10 Übergabe Auszug]
    AF09 --> AF10b

    subgraph Bestand
        AF11[AF-11 Eigentümer pflegen]
        AF12[AF-12 Objekt anlegen und pflegen]
        AF13[AF-13 Gebäude pflegen]
        AF14[AF-14 Mieteinheit anlegen und pflegen]
        AF12 -. Eigentümer des Objekts .-> AF11
        AF13 -. Objekt des Gebäudes .-> AF12
        AF14 -. Gebäude der Einheit .-> AF13
    end
```

## Betrachtet, aber kein eigener Anwendungsfall

| Kandidat | Warum nicht eigenständig | Entscheidung |
|---|---|---|
| Interessent absagen | keine eigene Route; nur Statuswert »Absage« im Formular von AF-01 | Teil von AF-01; ggf. im Zielsystem eigener AF (Logbuch E-04) |
| Besichtigung durchführen / absagen | Status existiert, aber keine Aktion im Altsystem | fehlender Anwendungsfall → offene Frage F-04 |
| Kaution verbuchen (`TenancyService::bookDeposit()`) | Methode ohne Route, wird nirgends aufgerufen | nicht aufgenommen; Abrechnung (optional) |
