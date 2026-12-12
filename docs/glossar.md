# Glossar – Projekt ImmoVerwalt (Altsystem → Zielsystem)

Projektweites Glossar: Fachbegriffe **aller** Kontexte mit ihrer Entsprechung im Altsystem (PHP) und im Zielsystem (Java),
dazu Methoden-, Technik- und Projektbegriffe.

- Die **Fachsprache der Vermietung** ist in [`model/glossar.md`](../model/glossar.md) begründet (Leitfaden Schritt 3,
  Entscheidungen E-05 … E-26). Dieses Glossar übernimmt diese Begriffe **unverändert** und ergänzt nur die Spalte »Ziel (Java)«.
- Begriffe für **Bestand** und **Meldungen/Aufgaben** sind hier als **Vorschlag** markiert (⟡), bis die Gruppe Leitfaden-Schritt 3
  für diese Bereiche erledigt hat; danach wandern sie mit Begründung nach `model/glossar.md`.
- Java-Namen folgen ADR-018: deutsch, Umlaute ausgeschrieben, Enum-Werte in Großbuchstaben.

---

## 1. Kontexte

| Begriff | Bedeutung | Java-Paket |
|---|---|---|
| Bestand | Eigentümer, Objekte, Gebäude, Mieteinheiten und deren Zustand | `de.thb.immoverwalt.bestand` |
| Vermietung | vom Interessenten über das Mietverhältnis bis zur Übergabe | `de.thb.immoverwalt.vermietung` |
| Meldungen/Aufgaben (Vorgänge) | Schadensmeldungen, Aufgaben, Dienstleister, Termine | `de.thb.immoverwalt.vorgaenge` |
| Abrechnung (optional) | Sollstellungen, Zahlungen, Mieterkonto, Buchungen, Eigentümerabrechnung | `de.thb.immoverwalt.abrechnung` |
| Mieter-App (neu) | Self-Service der Mieter (ADR-017); nutzt Vermietung und Vorgänge | Client `mieter-app/`, Backend-Endpunkte in `vorgaenge` |

## 2. Bestand ⟡

| Begriff | Definition | Altsystem (Code / DB / Oberfläche) | Ziel (Java) |
|---|---|---|---|
| Eigentümer | Person oder Gesellschaft, der Objekte gehören; Empfänger der Eigentümerabrechnung | `Owner` / `owner` / »Eigentümer« | Aggregat `Eigentuemer` |
| Eigentümernummer | fachliche Nummer `EI-nnnn` | `ownerNumber` | Identität `Eigentuemernummer` |
| Objekt | verwaltete Liegenschaft unter einer Adresse, gehört genau einem Eigentümer | `Property` / `property` / »Objekt« | Aggregat `Objekt` |
| Objektnummer | fachliche Nummer `OB-nnnn` | `propertyNumber` | Identität `Objektnummer` |
| Gebäude | Baukörper eines Objekts mit Mieteinheiten | `Building` / `building` / »Gebäude« | Entität im Aggregat `Objekt` (Vorschlag) |
| Mieteinheit | Wohnung oder Gewerbeeinheit in einem Gebäude, die vermietet werden kann | `RentalUnit` / `rental_unit` / »Einheit« | Aggregat `Mieteinheit` |
| Einheitsnummer | Bezeichnung der Einheit im Gebäude, z. B. »WE 03 links« | `unitNumber` | Identität `Einheitsnummer` (eindeutig im Objekt – zu klären) |
| Nutzungsart | Wohnung oder Gewerbe | `type` = `WHG` / `GEW` | Enum `Nutzungsart { WOHNUNG, GEWERBE }` |
| Fläche | Wohn-/Nutzfläche in m² | `area` | Wertobjekt `Flaeche` |
| Angebotsmiete | Kaltmiete, zu der eine Einheit angeboten wird (E-06) | `RentalUnit::coldRent` / »Kaltmiete (Angebot)« | Wertobjekt `Geldbetrag angebotsmiete` |
| Zustand Mieteinheit | frei, reserviert, vermietet, gekündigt, Renovierung, gesperrt (E-08) | `AVAILABLE` … `BLOCKED` | Enum `EinheitZustand` (siehe Abschnitt 6) |
| Leerstand | Anteil freier Einheiten eines Objekts | `PropertyService::getStatistics` / »Leerstand« | Lesemodell `LeerstandsBericht` |

## 3. Vermietung (aus `model/glossar.md`, ergänzt um Java-Namen)

| Begriff | Kurzdefinition | Altsystem | Ziel (Java) |
|---|---|---|---|
| Interessent | Person, die eine Einheit mieten möchte, noch ohne Vertrag | `Prospect` | Aggregat `Interessent` |
| Interessentennummer | neue fachliche Nummer (E-16, Annahme) | – | `Interessentennummer` (`IN-nnnnn`, ADR-010) |
| Besichtigung | vereinbarter Termin zur Besichtigung einer Einheit | `Viewing` | Entität `Besichtigung` im Aggregat `Interessent` |
| Bewerbung / Zusage / Absage | Erklärung des Interessenten / Entscheidung der Hausverwaltung | `APPLIED` / `ACCEPTED` / `REJECTED` | Befehle `bewerbungErfassen()`, `zusagen()`, `absagen()` |
| Mieter | Vertragspartner in mindestens einem Mietverhältnis | `Tenant` | Aggregat `Mieter` |
| Mieternummer | neue fachliche Nummer (E-16, Annahme) | – | `Mieternummer` (`MI-nnnnn`) |
| Herkunft | Verweis Mieter → Interessent aus der Zusage (E-18) | Text in `notes` | Feld `herkunft: Interessentennummer` |
| Personenname | Anrede, Vorname, Nachname (E-18) | `salutation`, `firstName`, `lastName`; beim Interessenten ein Text | Wertobjekt `Personenname` |
| Kontakt | E-Mail und Telefon | `email`, `phone` | Wertobjekt `Kontakt` |
| Mietverhältnis | Vertragliche Beziehung Mieter ↔ Mieteinheit über einen Zeitraum (E-05) | `Tenancy` | Aggregat `Mietverhaeltnis` |
| Vertragsnummer | `MV-nnnnn`, unveränderlich (REGEL-17) | `contractNumber` | Identität `Vertragsnummer` |
| Laufzeit | Mietbeginn bis Mietende (leer = unbefristet) | `startDate`, `endDate` | Wertobjekt `Zeitraum` |
| Kaltmiete / Nebenkostenvorauszahlung / Kaution / Gesamtmiete | vereinbarte Beträge im Mietverhältnis | `coldRent`, `serviceChargeAdvance`, `deposit`, `getTotalRent()` | `Geldbetrag kaltmiete` … `gesamtmiete()` |
| laufend | aktiv oder gekündigt (E-07) | `findCurrent()` | Methode `istLaufend()` |
| Kündigung / Kündigungsdatum / Kündigungsfrist | einseitige Beendigung mit Frist; Frist 3 Kalendermonate (ADR-013) | `terminate()`, `noticeDate`, `+3 months` | Befehl `kuendigen(LocalDate kuendigungsdatum)`, Konstante `KUENDIGUNGSFRIST_MONATE` |
| Aufhebung | sofortige Beendigung zu gewähltem Datum, nur Administration (E-22) | `terminateImmediately()`, `TERMINATED` | Befehl `aufheben(LocalDate endedatum)` |
| Reservierung | Bindung einer freien Einheit an einen zugesagten Mieter/Entwurf (E-20) | `RESERVED` | Zustand der Mieteinheit + Feld `reserviertFuer` |
| Übergabe (Einzug / Auszug) | Protokoll bei Ein- bzw. Auszug (E-09, E-15) | `Handover`, `MOVE_IN`/`MOVE_OUT` | Entität `Uebergabe` im Aggregat, Enum `Uebergabeart` |
| Übergabemangel | bei Übergabe festgestellter Schaden (E-10) | `defects` | Feld `uebergabemaengel` |
| verworfen | Endzustand eines nie unterschriebenen Entwurfs (E-26, Annahme) | – | `MVZustand.VERWORFEN` |

## 4. Meldungen, Aufgaben, Dienstleister, Termine ⟡

| Begriff | Definition | Altsystem (Code / DB / Oberfläche) | Ziel (Java) |
|---|---|---|---|
| Meldung | von Mieter oder Mitarbeiter gemeldeter Schaden oder Beschwerde zu einem Objekt / einer Einheit | `Issue` / `issue` / »Meldung« | Aggregat `Meldung` |
| Meldungsnummer | `ME-nnnnn` | `issueNumber` | Identität `Meldungsnummer` |
| Kategorie | Heizung, Wasser/Sanitär, Elektrik/Licht, Fenster/Türen, Aufzug, Schimmel/Feuchtigkeit, Beschwerde, Sonstiges | `Issue::CATEGORIES` | Enum `Meldungskategorie` |
| Priorität | niedrig (1), normal (2), hoch (3), dringend (4) | `priority` | Enum `Prioritaet` |
| meldender Mieter | Mieter, der die Meldung abgegeben hat bzw. informiert wird (Bedeutung im Kontext Vorgänge, siehe `model/kontexte.md`) | `Issue::tenant` | Verweis `Mieternummer meldenderMieter` |
| zuständige Person | Mitarbeiter, der die Meldung betreut | `assignee` | Verweis `Mitarbeiterkennung zustaendig` |
| Statusverlauf | Liste der Zustandswechsel mit Zeitpunkt, Person, Kommentar | `IssueStatusChange` | Entität `Statuswechsel` im Aggregat `Meldung` |
| interne Notiz | nur für Mitarbeitende sichtbar | `internalNotes` | Feld `interneNotiz` (in der Mieter-App nie sichtbar) |
| Aufgabe | konkrete Arbeit zur Behebung, intern oder durch Dienstleister | `Task` / `task` / »Aufgabe« | Aggregat `Aufgabe` |
| Aufgabennummer | `AU-nnnnn` | `taskNumber` | Identität `Aufgabennummer` |
| Fälligkeit | Datum, bis wann die Aufgabe erledigt sein soll (REGEL-03) | `dueDate` | Feld `faelligAm` |
| Dienstleister | externer Handwerksbetrieb eines Gewerks | `ServiceProvider` / »Dienstleister« | Aggregat `Dienstleister` |
| Gewerk | Sanitär, Heizung, Elektro, Maler, Hausmeister, Gebäudereinigung, Aufzug | `trade` | Enum `Gewerk` |
| Ansprechpartner | Kontaktperson beim Dienstleister für eine Aufgabe | `contactPerson` | Feld `ansprechpartner` |
| Termin | Kalendereintrag mit Uhrzeit und Dauer (E-12) | `Appointment` | Aggregat `Termin` |
| Terminart | Rauchmelderprüfung, Heizungswartung, Zählerablesung, Aufzugswartung, Besichtigung, Wohnungsübergabe, Handwerkertermin, Wasserabschaltung, Sonstiges | `Appointment::TYPES` | Enum `Terminart` |
| Terminbezug | worauf sich ein Termin bezieht (Bestand, Objekt, Gebäude, Einheit, Mietverhältnis, Meldung, Aufgabe) | `refType` + `refId` (polymorph) | Wertobjekt `Terminbezug(art, nummer)` mit fachlicher Nummer statt id |

## 5. Abrechnung (optional, zurückgestellt – ADR-014)

| Begriff | Definition | Altsystem | Ziel |
|---|---|---|---|
| Sollstellung | monatliche Forderung an den Mieter (Kaltmiete, NK-Vorauszahlung), fällig am 3. | `Charge` | später |
| Zahlung | Zahlungseingang eines Mieters | `Payment` | später |
| Mieterkonto | Sicht der Abrechnung auf ein Mietverhältnis: Soll, Haben, Saldo | `getTenantAccount()` | später |
| Buchung | Einnahme oder Ausgabe zu einem Objekt für den Eigentümer | `Booking` | später |
| Eigentümerabrechnung | Einnahmen – Ausgaben – Verwaltungsgebühr (5 %) je Objekt und Monat | `ownerStatement()` | später |

## 6. Zustände: Altsystem → Ziel

| Objekt | Altsystem | Ziel (Enum-Werte) | Bemerkung |
|---|---|---|---|
| Mietverhältnis | `DRAFT`, `ACTIVE`, `NOTICE_GIVEN`, `TERMINATED`, `ENDED` (+ Merker `noticeGiven`) | `ENTWURF`, `AKTIV`, `GEKUENDIGT`, `AUFGEHOBEN`, `BEENDET`, **`VERWORFEN`** | Merker entfällt (E-14); `VERWORFEN` neu (E-26) |
| Mieteinheit | `AVAILABLE`, `RESERVED`, `RENTED`, `NOTICE_GIVEN`, `RENOVATION`, `BLOCKED` | `FREI`, `RESERVIERT`, `VERMIETET`, `GEKUENDIGT`, `RENOVIERUNG`, `GESPERRT` | erste vier nur per Ereignis (ADR-006) |
| Interessent | `NEW`, `VIEWING_PLANNED`, `APPLIED`, `ACCEPTED`, `REJECTED` | `NEU`, `BESICHTIGUNG_GEPLANT`, `BEWERBUNG_EINGEGANGEN`, `ZUGESAGT`, `ABGESAGT` | nur über Befehle (E-25) |
| Besichtigung | `PLANNED` | `GEPLANT`, `DURCHGEFUEHRT`, `ABGESAGT` | Befehle fehlen im Altsystem (F-04) |
| Meldung ⟡ | `NEW`, `IN_REVIEW`, `IN_PROGRESS`, `RESOLVED`, `CLOSED`, `REJECTED` | `NEU`, `IN_PRUEFUNG`, `IN_BEARBEITUNG`, `ERLEDIGT`, `GESCHLOSSEN`, `ABGELEHNT` | Übergänge noch zu modellieren (REGEL-10) |
| Aufgabe ⟡ | `OPEN`, `ASSIGNED`, `IN_PROGRESS`, `WAITING`, `DONE`, `CANCELLED` | `OFFEN`, `ZUGEWIESEN`, `IN_BEARBEITUNG`, `WARTEND`, `ERLEDIGT`, `ABGEBROCHEN` | |
| Übergabeart | `MOVE_IN`, `MOVE_OUT` | `EINZUG`, `AUSZUG` | |

## 7. Rollen und Akteure

| Akteur (Fachsprache) | Altsystem | Ziel-Rolle | Bemerkung |
|---|---|---|---|
| Administration | `admin`, `ROLE_ADMIN` | `ADMINISTRATION` | darf aufheben (E-22) |
| Objektverwaltung | `verwalter`, `ROLE_PROPERTY_MANAGER` | `OBJEKTVERWALTUNG` | Rechte offen (F-01) |
| Sachbearbeitung Vermietung | `vermieter`, `ROLE_LETTING_MANAGER` | `VERMIETUNG` | »Vermieter« = Eigentümer (E-11) |
| Mieter (als Nutzer der App) | – | `MIETER` | neu, nur eigene Daten (ADR-011, ADR-017) |
| Mitarbeiter | `User` | – | Oberbegriff für angestellte Personen der Hausverwaltung |

## 8. Methoden- und Technikbegriffe

| Kürzel / Begriff | Ausgeschrieben | Bedeutung im Projekt |
|---|---|---|
| MDSD / MDD | Model-Driven Software Development / Development | Software aus Modellen und Transformationen erzeugen |
| MDE | Model-Driven Engineering | Modelle treiben den ganzen Prozess, auch Reverse Engineering |
| MDA | Model-Driven Architecture | OMG-Standard mit den Ebenen CIM, PIM, PSM |
| CIM | Computation Independent Model | Fachlichkeit ohne IT-Bezug |
| PIM | Platform Independent Model | unser Fachmodell (`model/`, YAML in `modell/`) |
| PSM | Platform Specific Model | PIM + Plattformfestlegungen (Spring, JPA, REST), erzeugt durch M2M |
| M1 / M2 | Modellebene / Metamodellebene | M1 = konkretes Modell (`mietverhaeltnis.yaml`), M2 = erlaubte Bausteine (Generator-Validator) |
| M2M / M2T | Model-to-Model / Model-to-Text | `transformiere.py` (PIM → PSM) / `generiere_psm.py` (PSM → Java, OpenAPI) |
| Hufeisenmodell | – | Reverse Engineering → Transformation auf Modellebene → Forward Engineering (ADR-001) |
| DDD | Domain-Driven Design | Fachsprache, Kontexte, Aggregate, Wertobjekte |
| Ubiquitous Language | gemeinsame Fachsprache | `model/glossar.md` + dieses Glossar |
| Bounded Context | abgegrenzter Kontext | Bestand, Vermietung, Vorgänge, Abrechnung |
| Aggregat / Aggregate Root | Konsistenzgrenze / Wurzelobjekt | z. B. `Mietverhaeltnis` mit `Uebergabe` |
| Entität | Objekt mit Identität über Änderungen hinweg | `Mieter`, `Uebergabe` |
| Wertobjekt | nur durch Werte bestimmt, austauschbar | `Geldbetrag`, `Zeitraum`, `Personenname` |
| Domänenereignis | etwas fachlich Geschehenes in Vergangenheitsform | `MietverhaeltnisGekuendigt` (ADR-006) |
| Vorbedingung / Nachbedingung / Invariante | gilt vor / nach einem Befehl / immer | Regelformat im Regelkatalog (Leitfaden Schritt 7) |
| Fundstelle | Datei + Methode/Zeile im Altsystem, die eine Aussage belegt | Pflicht für jede Modellaussage |
| Befund (Ist) / Zielentscheidung (Soll) | was der Code tut / was künftig gelten soll | VL07 Folie 10 |
| Charakterisierungstest | Test, der das heutige Verhalten festhält | ADR-015 |
| Abnahmetest | Test mit vorab festgelegten Sollwerten aus der Spec | ADR-015 |
| SDD / Spec | Spec-Driven Development / Spezifikation | ADR-009 |
| Rules (`rules.md`) | technische Vorgaben mit Vorgabe, Quelle, Prüfung | UE08 |
| ADR | Architecture Decision Record | `model/adr/` |
| Headless | Backend ohne eigene Oberfläche | ADR-003 |
| Port / Adapter | Schnittstelle im `kern` / Implementierung in `ablage` | ADR-004, ADR-007 |
| OpenAPI | maschinenlesbarer REST-Vertrag | `api/openapi.yaml` |
| JPA | Jakarta Persistence API | Java-Gegenstück zu Doctrine |
| DQL | Doctrine Query Language | Abfragesprache im Altsystem |
| ArchUnit | Bibliothek für Architekturtests | `ArchitekturTest` |
| PWA | Progressive Web App | Mieter-App |
| JWT | JSON Web Token | Anmeldung der Clients (ADR-011) |
| CSRF | Cross-Site Request Forgery | fehlt im Altsystem (N-17) |
| dipa | GPU-Server der TH Brandenburg | Qwen (qwen3-coder:30b) über Ollama (UE07) |

## 9. Projektkürzel

| Kürzel | Bedeutung | Ort |
|---|---|---|
| LF-nn | Funktion des Altsystems | `docs/legacy_funcs.md` |
| AF-nn | Anwendungsfall | `model/anwendungsfaelle.md` |
| REGEL-nn | Fachregel | `model/regelkatalog.md` |
| E-nn | fachliche Entscheidung | `model/log.md` |
| F-nn | offene Frage an den Fachbereich | `model/log.md` |
| B-nn | Befund (Abweichung im Altsystem) | `model/log.md`, `model/verhalten.md` |
| N-nn | neuer Befund aus der Funktionsanalyse | `docs/legacy_funcs.md` Abschnitt 7 |
| S-n | Strukturproblem des Altsystems | `docs/Plan.md` Abschnitt 6 |
| ADR-nnn | Architekturentscheidung | `model/adr/` |
| NF-n | neue Funktion | ADR-017 |
