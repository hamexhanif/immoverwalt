# Bestand – Vermietung und Stammdaten (Leitfaden Schritt 1)

Bestandsaufnahme aller Aktionen der **Vermietung** und des **Bestands (Stammdaten)** im Altsystem ImmoVerwalt.
Jede Route ist eine Aktion, die ein Nutzer auslösen kann. Für jede Route wurde die Controller-Methode
(und, wo vorhanden, die Service-Methode) gelesen.

**Eingabe:** `bin/console debug:router`, `bin/console doctrine:mapping:info`, `src/Controller`, `src/Service`, `templates/`

> Hinweis: Die Routen wurden aus den `@Route`-Annotationen im Code übernommen.
> Abgleich mit `docker compose exec php php bin/console debug:router` steht noch aus (siehe Logbuch).
> Methode `ANY` = in der Annotation ist keine Methode angegeben.

## Routen der Vermietung

| Nr. | Route | Methode, URL | Controller → Service | Was passiert fachlich? | Beobachtung |
|---|---|---|---|---|---|
| 1 | `prospect_index` | ANY `/vermietung/interessenten` | `LettingController::prospects()` | Liste aller Mietinteressenten, neueste Anfrage zuerst. Buttons »Besichtigung« und »Zusage« nur bei Status Neu, Besichtigung geplant, Bewerbung eingegangen. | Listenansicht, keine Fachlogik |
| 2 | `prospect_new` | GET, POST `/vermietung/interessenten/neu` | `LettingController::newProspect()` → `handleProspectForm()` | Neue Mietanfrage erfassen: Name, E-Mail, Telefon, gewünschte Einheit, Anfragedatum, Status, Bemerkung. | Status ist im Formular frei wählbar; Speichern direkt im Controller |
| 3 | `prospect_edit` | GET, POST `/vermietung/interessenten/{id}/bearbeiten` | `LettingController::editProspect()` → `handleProspectForm()` | Interessent ändern. **Absage** und **Bewerbung eingegangen** werden nur hier von Hand als Status gesetzt. | keine Prüfung der Statusfolge (z. B. von »Zusage« zurück auf »Neu« möglich) |
| 4 | `prospect_accept` | POST `/vermietung/interessenten/{id}/zusage` | `LettingController::accept()` → `RentalService::acceptProspect()` | **Zusage:** aus dem Interessenten wird ein Mieter angelegt (Name wird am letzten Leerzeichen in Vor- und Nachname geteilt), Interessent → Zusage, gewünschte Einheit → reserviert (nur wenn frei). Danach Weiterleitung zur Vertragsanlage (mit Einheit) bzw. zum Mieter (ohne Einheit). | Statusprüfung nur im Template, nicht im Code → zweite Zusage legt einen zweiten Mieter an |
| 5 | `viewing_index` | ANY `/vermietung/besichtigungen` | `LettingController::viewings()` | Liste aller Besichtigungen. | Status (geplant / durchgeführt / abgesagt) wird angezeigt, kann aber über keine Route geändert werden |
| 6 | `viewing_new` | GET, POST `/vermietung/besichtigungen/neu` | `LettingController::newViewing()` → `RentalService::planViewing()` | **Besichtigung planen:** Einheit, Interessent, Termin (Vorschlag: morgen 17:00), zuständiger Mitarbeiter. Interessent → Besichtigung geplant. Zusätzlich ein Termin vom Typ »Besichtigung« (30 Minuten) im Terminkalender. | setzt den Interessenten auch dann auf »Besichtigung geplant« zurück, wenn er schon »Bewerbung eingegangen« oder »Zusage« hatte |
| 7 | `tenant_index` | ANY `/stammdaten/mieter/` | `TenantController::index()` | Liste und Namenssuche der Mieter mit ihren Verträgen. | im Menü unter »Stammdaten«, fachlich Vermietung (VL 3, Folie 13) |
| 8 | `tenant_new` | GET, POST `/stammdaten/mieter/neu` | `TenantController::new()` → `handleForm()` | Mieter direkt anlegen (ohne vorherigen Interessenten): Anrede, Vor-/Nachname, Kontakt, Geburtsdatum, Voranschrift, Notizen. | zweiter Weg zum Mieter neben der Zusage |
| 9 | `tenant_show` | ANY `/stammdaten/mieter/{id}` | `TenantController::show()` | Mieterdaten und alle seine Mietverhältnisse anzeigen. | Anzeige |
| 10 | `tenant_edit` | GET, POST `/stammdaten/mieter/{id}/bearbeiten` | `TenantController::edit()` → `handleForm()` | Mieterdaten ändern. | – |
| 11 | `tenancy_index` | ANY `/vermietung/mietverhaeltnisse` | `TenancyController::index()` | Liste der Mietverhältnisse mit Filter: **laufende** (aktiv + gekündigt, Standard), Entwürfe, gekündigte, beendete, alle. | Filter »aufgehoben« fehlt in der Oberfläche |
| 12 | `tenancy_new` | GET, POST `/vermietung/mietverhaeltnisse/neu/{unit}` | `TenancyController::new()` → `TenancyService::createTenancy()` | **Mietvertrag als Entwurf anlegen.** Prüfungen: Einheit frei oder reserviert (Controller); kein laufendes Mietverhältnis für die Einheit; kein überschneidender Zeitraum; Ende nicht vor Beginn (Service). Vertragsnummer `MV-0xxxx` wird vergeben. Kaltmiete und NK-Vorauszahlung aus der Einheit vorbelegt, Kaution = 3 × Kaltmiete, falls leer. Beginn-Vorschlag: 1. des Folgemonats. Einheit → reserviert. | Widerspruch REGEL-01: Template bietet den Button nur bei »frei«, Controller lässt auch »reserviert« zu (nötig für den Weg über die Zusage, Nr. 4) |
| 13 | `tenancy_show` | ANY `/vermietung/mietverhaeltnisse/{id}` | `TenancyController::show()` | Vertragsdaten, Mieter, Übergaben, Mieterkonto (aus der Abrechnung) und Termine; Buttons je nach Status. | Seite mischt Vermietung und Abrechnung |
| 14 | `tenancy_activate` | POST `/vermietung/mietverhaeltnisse/{id}/aktivieren` | `TenancyController::activate()` → `TenancyService::activate()` | **»Vertrag unterschrieben – aktivieren«:** nur aus Entwurf, mindestens ein Mieter. Mietverhältnis → aktiv, Einheit → vermietet. Übergabetermin (Einzug) am Mietbeginn 10:00. Erste Sollstellungen (Kaltmiete + NK-Vorauszahlung) für den Monat des Mietbeginns, fällig am 3. | wirkt direkt in Termine und Abrechnung hinein |
| 15 | `tenancy_tenant` | POST `/vermietung/mietverhaeltnisse/{id}/mieter` | `TenancyController::tenants()` → `TenancyService::addTenant()` / `removeTenant()` | Mieter zu einem Mietverhältnis hinzufügen oder entfernen. Der letzte Mieter eines **aktiven** Mietverhältnisses kann nicht entfernt werden. | bei »gekündigt« darf der letzte Mieter entfernt werden; Änderung auch nach Vertragsende möglich |
| 16 | `tenancy_terminate` | POST `/tenancies/{id}/terminate` | `TenancyController::terminate()` (kein Service) | **Kündigung erfassen:** nur bei aktiv. Kündigungsdatum aus dem Formular, Ende = Kündigungsdatum + 3 Monate. Mietverhältnis → gekündigt, Einheit → gekündigt. Rückgabetermin (Auszug) am Vertragsende. | Fachlogik im Controller; englische URL (Altlast); Merker `noticeGiven` wird **nicht** gesetzt; feste Frist 3 Monate (unabhängig von Mietdauer, Wohnung/Gewerbe); leitet zur Einheit statt zum Vertrag |
| 17 | `tenancy_terminate_immediately` | POST `/vermietung/mietverhaeltnisse/{id}/aufheben` | `TenancyController::terminateImmediately()` → `TenancyService::terminateImmediately()` | **Aufhebung / fristlose Kündigung:** Ende = gewähltes Datum (Standard heute), Mietverhältnis → aufgehoben, Merker `noticeGiven` = ja, Einheit → gekündigt, Rückgabetermin. | keine Statusprüfung (auch für Entwurf oder beendetes Mietverhältnis möglich); Button nur für `admin`, die Route selbst für alle angemeldeten Nutzer |
| 18 | `handover_new` | GET, POST `/vermietung/mietverhaeltnisse/{id}/uebergabe` | `TenancyController::handover()` → `TenancyService::recordHandover()` | **Übergabe protokollieren:** Art (Einzug / Auszug), Datum, Zählerstände (Freitext), Anzahl Schlüssel, Mängel, Bemerkungen. Art vorbelegt: Auszug bei gekündigt/aufgehoben, sonst Einzug. Bei **Auszug**: Mietverhältnis → beendet, Ende = Rückgabedatum (falls leer); Einheit → Renovierung, wenn Mängel eingetragen sind, sonst frei. | keine Statusprüfung (Auszug auch bei Entwurf möglich); Einzug ändert keinen Status; Button nur bei aktiv/gekündigt/aufgehoben |

**Ergebnis:** 18 Routen (14 unter `/vermietung` bzw. `tenancy_*`, 4 Mieter-Routen unter `/stammdaten/mieter`).

## Angrenzende Routen (anderer Bereich, aber Teil der Abläufe)

| Route | Bereich | Bezug zur Vermietung |
|---|---|---|
| `unit_show` | Bestand | Einstieg »Mietvertrag anlegen« (nur bei Einheit frei); zeigt Mietverhältnisse und Interessenten der Einheit |
| `account_show` | Abrechnung | Button »Mieterkonto« auf dem Mietverhältnis; das Mieterkonto ist das Mietverhältnis aus Sicht der Abrechnung |
| `charge_generate` | Abrechnung | erzeugt Sollstellungen für alle laufenden Mietverhältnisse |
| `appointment_index` | Termine | zeigt die von der Vermietung angelegten Besichtigungs- und Übergabetermine |

## Entities der Vermietung (`doctrine:mapping:info`)

| Entity | Tabelle | Inhalt | Bemerkung |
|---|---|---|---|
| `Prospect` | `prospect` | Mietinteressent | Status als Zeichenkette (`NEW`, `VIEWING_PLANNED`, `APPLIED`, `ACCEPTED`, `REJECTED`) |
| `Viewing` | `viewing` | Besichtigung | Status `PLANNED`, `DONE`, `CANCELLED` – nur Vorgabewert, wird nie geändert |
| `Tenant` | `tenant` | Mieter | keine Verbindung zum Interessenten außer Freitext in `notes` |
| `Tenancy` | `tenancy`, `tenancy_tenant` | Mietverhältnis / Mietvertrag | Status `DRAFT`, `ACTIVE`, `NOTICE_GIVEN`, `TERMINATED`, `ENDED`; zusätzlich Merker `noticeGiven` (Ticket #213) |
| `Handover` | `handover` | Übergabe / Rückgabe | Art `MOVE_IN`, `MOVE_OUT` |

Mitbenutzt aus anderen Bereichen: `RentalUnit` (Bestand), `Appointment` (Termine), `Charge` (Abrechnung), `User` (Mitarbeiter).

## Rechte

`config/packages/security.yaml`: Alle Routen der Vermietung verlangen nur `ROLE_USER`.
Die Rollen `ROLE_LETTING_MANAGER` (Benutzer `vermieter`) und `ROLE_PROPERTY_MANAGER` (`verwalter`) werden im Code
nirgends geprüft. Einzige Einschränkung: der Button »Aufhebung / fristlos« erscheint nur für `ROLE_ADMIN` (Template).

**Prüffrage:** Ist jede Route der Vermietung erfasst? – Ja, alle Routen aus `LettingController`, `TenancyController`
und `TenantController` (18). Abgleich mit `debug:router` siehe Logbuch.

## Routen des Bestands

> Hinweis: Der Bestand wurde statisch im Quellcode geprüft. Der Abgleich mit `debug:router` und `doctrine:mapping:info` steht noch aus.
> Nr. 1–14 gelten nur in diesem Abschnitt und entsprechen der Reihe nach LF-01 … LF-14 in `docs/legacy_funcs.md`.

| Nr. | Route | Methode, URL | Controller → Service | Was passiert fachlich? | Beobachtung |
|---|---|---|---|---|---|
| 1 | `owner_index` | ANY `/stammdaten/eigentuemer/` | `OwnerController::index()` | Liste aller Eigentümer nach Name mit Anzahl der Objekte und Status. | auch inaktive Eigentümer |
| 2 | `owner_new` | GET, POST `/stammdaten/eigentuemer/neu` | `OwnerController::new()` → `handleForm()` | Eigentümer anlegen: Name/Firma, Anschrift, Ansprechpartner, E-Mail, Telefon, Status. Eigentümernummer `EI-xxxx` vorbelegt (Anzahl Eigentümer + 1). | Nummer änderbar (N-01) |
| 3 | `owner_show` | ANY `/stammdaten/eigentuemer/{id}` | `OwnerController::show()` | Eigentümerdaten und alle seine Objekte mit Anschrift und Verwaltungsbeginn anzeigen. | Anzeige |
| 4 | `owner_edit` | GET, POST `/stammdaten/eigentuemer/{id}/bearbeiten` | `OwnerController::edit()` → `handleForm()` | Eigentümerdaten ändern, auch Status (aktiv / inaktiv). | inaktive Eigentümer bleiben im Objektformular auswählbar (N-02) |
| 5 | `property_index` | ANY `/stammdaten/objekte/` | `PropertyController::index()` | Liste aller Objekte nach Bezeichnung mit Anschrift, Eigentümer, Anzahl der Gebäude und Baujahr. | Listenansicht, keine Filterung nach Status |
| 6 | `property_new` | GET, POST `/stammdaten/objekte/neu` | `PropertyController::new()` → `PropertyService::nextPropertyNumber()` → `handleForm()` | Objekt anlegen: Bezeichnung, Anschrift, Eigentümer, Baujahr, Verwaltungsbeginn, Status. Objektnummer `OB-xxxx` vorbelegt (Anzahl Objekte + 101). | Nummer änderbar (N-01) |
| 7 | `property_show` | ANY `/stammdaten/objekte/{id}` | `PropertyController::show()` → `PropertyService::getStatistics()` / `AppointmentService::findFor()` | Objektdaten, Gebäude mit Einheiten und Mietern, Termine. Kennzahlen: Anzahl Einheiten, Wohn-/Nutzfläche, Soll-Kaltmiete, Leerstandsquote. | »gekündigt« zählt als vermietet, nur »frei« als Leerstand, reserviert / Renovierung / gesperrt als »sonstige« (N-03) |
| 8 | `property_edit` | GET, POST `/stammdaten/objekte/{id}/bearbeiten` | `PropertyController::edit()` → `handleForm()` | Objektdaten ändern, auch Eigentümer und Status (aktiv / Verwaltung beendet). | »Verwaltung beendet« verhindert keine Gebäudeanlage (N-02) |
| 9 | `building_new` | GET, POST `/stammdaten/objekte/{id}/gebaeude/neu` | `PropertyController::newBuilding()` → `handleBuildingForm()` | Gebäude zum Objekt anlegen: Bezeichnung, Anschrift, Anzahl Etagen, Baujahr. Straße und Hausnummer vom Objekt vorbelegt. | Gebäudenummer `<Objektnummer>-G<n>` vorbelegt (Anzahl Gebäude des Objekts + 1, N-01) |
| 10 | `building_edit` | GET, POST `/stammdaten/objekte/gebaeude/{id}/bearbeiten` | `PropertyController::editBuilding()` → `handleBuildingForm()` | Gebäudedaten ändern. | Zuordnung zum Objekt im Formular nicht änderbar |
| 11 | `unit_index` | ANY `/stammdaten/einheiten/` | `RentalUnitController::index()` → `RentalUnitRepository::findForList()` | Liste der Mieteinheiten mit Filter nach Status, sortiert nach Objektname und Einheitennummer. | nur Einheiten mit `showInList = true`; ausgeblendete Einheiten zählen in der Objektstatistik mit (N-04) |
| 12 | `unit_new` | GET, POST `/stammdaten/einheiten/neu/{building}` | `RentalUnitController::new()` → `handleForm()` | Mieteinheit anlegen: Nummer, Gebäude (vorbelegt), Typ (Wohnung / Gewerbe), Etage, Fläche, Kaltmiete (Angebot), NK-Vorauszahlung, Status, »in Liste anzeigen«. | Gebäude änderbar; Status frei wählbar (REGEL-19) |
| 13 | `unit_show` | ANY `/stammdaten/einheiten/{id}` | `RentalUnitController::show()` → `RentalUnit::getCurrentTenancy()` / `ChargeRepository::findForTenancy()` / `AppointmentService::findFor()` | Einheitendaten, Mietverhältnisse, aktuelle Mieter, Meldungen, letzte sechs Sollstellungen des aktuellen Vertrags, Interessenten und Termine. | Button »Mietvertrag anlegen« nur bei »frei« (REGEL-01) |
| 14 | `unit_edit` | GET, POST `/stammdaten/einheiten/{id}/bearbeiten` | `RentalUnitController::edit()` → `handleForm()` | Mieteinheit ändern. Benutzername wird vermerkt, `RentalUnit::touch()` setzt Änderungszeitpunkt und Statusfarbe. | keine Prüfung gegen das Mietverhältnis → »vermietet« auch ohne Vertrag möglich |

**Ergebnis:** 14 Routen (4 Eigentümer, 4 Objekte, 2 Gebäude, 4 Mieteinheiten). Gebäude gehören zum `PropertyController`.

## Angrenzende Routen (anderer Bereich, aber Teil der Abläufe)

| Route | Bereich | Bezug zum Bestand |
|---|---|---|
| `tenancy_new` | Vermietung | »Mietvertrag anlegen« auf der Einheit; Controller lässt auch »reserviert« zu (`templates/unit/show.html.twig:48–50`, `src/Controller/TenancyController.php:54`) |
| `issue_new` | Meldungen | »Meldung erfassen« zur Einheit (`templates/unit/show.html.twig:76`) |
| `report_vacancy` | Berichte | Leerstandsbericht je Objekt, gleiche Berechnung wie in der Objektansicht (`src/Controller/ReportController.php:20–21`, `PropertyService::getStatistics()`, N-03, N-04) |

## Entities des Bestands

| Entity | Tabelle | Inhalt | Bemerkung |
|---|---|---|---|
| `Owner` | `owner` | Eigentümer | Eigentümernummer eindeutig; Status `ACTIVE` / `INACTIVE` |
| `Property` | `property` | Objekt | Objektnummer eindeutig; ein Eigentümer; Status `ACTIVE` / `ENDED` |
| `Building` | `building` | Gebäude | gehört zu einem Objekt; eigene Anschrift |
| `RentalUnit` | `rental_unit` | Mieteinheit | gehört zu einem Gebäude; Status `AVAILABLE`, `RESERVED`, `RENTED`, `NOTICE_GIVEN`, `RENOVATION`, `BLOCKED` |

Tabellen und Fremdschlüssel: `migrations/Version20190301120000.php:49–50, 63–64, 68–70, 73–74, 98, 108, 110`.

## Rechte

`config/packages/security.yaml:12–15, 33–36`: Alle Routen des Bestands verlangen nur `ROLE_USER`, auch zum Anlegen und Ändern.

**Prüffrage:** Ist jede Route des Bestands erfasst? – Ja, alle Routen aus `OwnerController`, `PropertyController`
und `RentalUnitController` (14) laut `@Route`-Annotationen. Abgleich mit `debug:router` steht noch aus.
