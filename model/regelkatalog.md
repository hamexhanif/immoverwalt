# Regelkatalog ImmoVerwalt

Fachliche Regeln des Altsystems – rekonstruiert aus dem Code.
Dieser Katalog ist die erste Fassung des Fachmodells und wird im Semester weiterentwickelt
(Fachmodell → Zustandsmodell → DSL → API-Spezifikation).

**Regeln formulieren:** als deutscher Satz, ohne technische Begriffe (kein Controller, kein Template, keine Tabelle).
Begriffe nach `glossar.md`.

**Status:** `bestätigt` · `widersprüchlich` · `zu klären`

| Feld | Bedeutung |
|---|---|
| Regel | fachliche Aussage in einem Satz |
| Bereich | Bestand · Vermietung · Meldungen/Aufgaben · Termine · Abrechnung |
| Fundstellen | Datei und Methode bzw. Template, an denen die Regel umgesetzt ist |
| Gegenbeobachtung | Stellen, an denen die Regel fehlt, umgangen wird oder anders umgesetzt ist |
| Status | siehe oben |
| Offene Frage | was mit dem Fachbereich zu klären ist |

**Erweiterung in Übung 4 (Leitfaden Schritt 7)** – zusätzliche Felder:

| Feld | Bedeutung |
|---|---|
| Anwendungsfall | AF-Nummer aus `anwendungsfaelle.md` |
| Vorbedingung | muss gelten, **bevor** der Befehl ausgeführt wird – sonst wird er abgelehnt |
| Nachbedingung | gilt, **nachdem** der Befehl ausgeführt wurde |
| Invariante | gilt **immer** |
| Betroffene Objekte | Objekte aus `fachmodell.md`, die die Regel gleichzeitig prüft oder ändert |
| Aggregat | Aggregat, das die Regel einhält (Schritt 8) – oder »mehrere → Anwendungsschicht« |
| Entscheidung | bei Widerspruch im Altsystem: gewählte Lösung (Begründung im Logbuch `log.md`) |

So zerlegt, lässt sich jede Regel später in einen Test übersetzen.

**Stand:** Die Regeln der **Vermietung** (REGEL-01, REGEL-15 bis REGEL-29) sind im erweiterten Format.
REGEL-02 bis REGEL-14 (Meldungen/Aufgaben, Übung 2) werden erweitert, sobald für Meldungen/Aufgaben die Schritte 1–6
erledigt sind (Logbuch, offene Aufgaben).
REGEL-30 bis REGEL-39 (**Bestand** und **Termine**, 12.12.2026) sind im erweiterten Format als Befund erfasst; die
Felder »Entscheidung« sind dort meist noch **offen** (Vorschlag), weil die Leitfaden-Schritte 1–6 für Bestand noch fehlen.
Die Anwendungsfälle AF-11 bis AF-14 und AF-25 sind Vorschläge aus `docs/legacy_funcs.md`.

| Bereich | Regeln | Stand |
|---|---|---|
| Vermietung | REGEL-01, REGEL-15 … REGEL-29 | erweitert, entschieden |
| Meldungen/Aufgaben | REGEL-02 … REGEL-14 | Grundformat (Übung 2) |
| Bestand | REGEL-30 … REGEL-37 | erweitert, Entscheidung offen |
| Termine | REGEL-38, REGEL-39 (dazu REGEL-28 Besichtigung) | erweitert, Entscheidung offen |
| Abrechnung | – | optional, noch nicht erfasst (ADR-014) |

**Zuordnung Arbeitsblatt P1:** »REGEL-11 / AF-V7« im Arbeitsblatt entspricht hier REGEL-23 / AF-08 (Kündigung) –
nicht REGEL-11 dieses Katalogs (Meldung → in Bearbeitung).

## Übersicht Vermietung

| Regel | Kurzform | Art | Anwendungsfall | Aggregat | Status |
|---|---|---|---|---|---|
| REGEL-01 | Anlegen nur für freie oder eigens reservierte Mieteinheit | Vorbedingung | AF-05 | mehrere → Anwendungsschicht | widersprüchlich → entschieden |
| REGEL-15 | keine Überschneidung der Laufzeiten einer Mieteinheit | Invariante | AF-05 | mehrere → Anwendungsschicht | widersprüchlich → entschieden |
| REGEL-16 | Mietende nicht vor Mietbeginn | Invariante | AF-05, AF-08, AF-09, AF-10 | Mietverhältnis | widersprüchlich → entschieden |
| REGEL-17 | Vertragsnummer eindeutig | Nachbedingung, Invariante | AF-05 | Ablage | zu klären |
| REGEL-18 | Vorbelegung Kaltmiete, Nebenkostenvorauszahlung, Kaution | Nachbedingung | AF-05 | Mietverhältnis | zu klären |
| REGEL-19 | Zustand der Mieteinheit folgt dem Mietverhältnis | Nachbedingung (über Ereignis) | AF-03, AF-05, AF-07–AF-10 | mehrere → Reaktion auf Ereignisse | widersprüchlich → entschieden |
| REGEL-20 | Aktivieren | Vor- und Nachbedingung | AF-07 | Mietverhältnis | bestätigt |
| REGEL-21 | laufendes Mietverhältnis hat mindestens einen Mieter | Invariante | AF-06 | Mietverhältnis | widersprüchlich → entschieden |
| REGEL-22 | Mieterliste ändern | Vorbedingung, Invariante | AF-06 | Mietverhältnis | widersprüchlich → entschieden |
| REGEL-23 | Kündigung | Vor- und Nachbedingung | AF-08 | Mietverhältnis | widersprüchlich → entschieden |
| REGEL-24 | Aufhebung | Vor- und Nachbedingung | AF-09 | Mietverhältnis | widersprüchlich → entschieden |
| REGEL-25 | Einzug protokollieren | Vor- und Nachbedingung | AF-10 | Mietverhältnis | widersprüchlich → entschieden |
| REGEL-26 | Auszug protokollieren | Vor- und Nachbedingung | AF-10 | Mietverhältnis | widersprüchlich → entschieden |
| REGEL-27 | Zusage | Vor- und Nachbedingung | AF-03 | Interessent (Folgen über Ereignis) | widersprüchlich → entschieden |
| REGEL-28 | Besichtigung planen | Vor- und Nachbedingung | AF-02 | Interessent | widersprüchlich → entschieden |
| REGEL-29 | Zustandsfolge des Interessenten | Invariante | AF-01 | Interessent | widersprüchlich → entschieden |

»widersprüchlich → entschieden«: Das Altsystem ist widersprüchlich; für das Zielmodell ist entschieden (Feld
»Entscheidung«). Die Entscheidung bleibt mit dem Fachbereich zu bestätigen.

## Übersicht Bestand und Termine

| Regel | Kurzform | Art | Anwendungsfall | Aggregat | Status |
|---|---|---|---|---|---|
| REGEL-30 | Eigentümernummer eindeutig | Nachbedingung, Invariante | AF-11 | Ablage | zu klären |
| REGEL-31 | Objektnummer eindeutig | Nachbedingung, Invariante | AF-12 | Ablage | zu klären |
| REGEL-32 | Gebäudenummer aus Objektnummer | Nachbedingung | AF-13 | Objekt | zu klären |
| REGEL-33 | Einheitsnummer nur je Gebäude eindeutig | Invariante | AF-14 | Mieteinheit | widersprüchlich → **offen** |
| REGEL-34 | Zuordnung Eigentümer → Objekt → Gebäude → Mieteinheit | Invariante | AF-12–AF-14 | Objekt; Mieteinheit | zu klären |
| REGEL-35 | Zustand der Mieteinheit von Hand | Vorbedingung | AF-14 | Mieteinheit | widersprüchlich → teilweise entschieden |
| REGEL-36 | Leerstandsquote | Nachbedingung | – (Ansicht) | Lesemodell | widersprüchlich → offen |
| REGEL-37 | Eigentümer inaktiv / Verwaltung beendet ohne Folge | – | AF-11, AF-12 | Eigentümer; Objekt | zu klären |
| REGEL-38 | Übergabetermin automatisch | Nachbedingung (über Ereignis) | AF-07–AF-09 | mehrere → Reaktion auf Ereignisse | widersprüchlich → offen |
| REGEL-39 | Termin mit Art, Beginn und Bezug | Vorbedingung, Invariante | AF-25 | Termin | zu klären |

---

## REGEL-01

- **Regel:** Ein Mietverhältnis darf nur für eine Mieteinheit angelegt werden, die frei ist oder die für genau diesen Mieter (aus seiner Zusage) reserviert ist.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-05 Mietverhältnis anlegen
- **Vorbedingung:** Zustand der Mieteinheit = frei, **oder** Zustand = reserviert und die Reservierung gehört zu einem der Mieter des neuen Mietverhältnisses.
- **Nachbedingung:** – (siehe REGEL-19: die Einheit ist danach reserviert)
- **Invariante:** –
- **Betroffene Objekte:** Mieteinheit, Mietverhältnis, Mieter
- **Aggregat:** mehrere (Mieteinheit, Mietverhältnis) → Anwendungsschicht prüft vor dem Anlegen
- **Fundstellen:**
  - `templates/unit/show.html.twig` – Button »Mietvertrag anlegen« nur bei Status `AVAILABLE` (frei)
  - `src/Controller/TenancyController.php::new()` – lässt `AVAILABLE` und `RESERVED` zu
  - `src/Service/TenancyService.php::createTenancy()` – prüft vorhandene laufende Mietverhältnisse
  - `src/Repository/TenancyRepository.php::findActiveForUnit()` – laufend = aktiv oder gekündigt
- **Gegenbeobachtung:** Der Controller lässt auch reservierte Einheiten zu, das Template bietet den Vertrag nur bei freien Einheiten an. Der Weg über die Zusage (AF-03) braucht »reserviert« – dort wird die Einheit reserviert und sofort zur Vertragsanlage weitergeleitet. Das Altsystem merkt sich nicht, **für wen** reserviert ist; jeder kann die reservierte Einheit vermieten.
- **Status:** widersprüchlich
- **Entscheidung:** Alternative B aus VL 4 – auch reserviert, aber nur für die eigene Reservierung; sonst entstehen doppelte Verträge. Die Reservierung muss deshalb wissen, für wen sie gilt (E-20). Die Prüfung »kein laufendes Mietverhältnis« entfällt als eigene Regel, sie ist in REGEL-15 enthalten.
- **Offene Frage:** Darf während der Kündigungsfrist (Einheit »gekündigt«) schon das Mietverhältnis des Nachmieters angelegt werden? (F-12)

---

## REGEL-02

- **Regel:** Eine Meldung kann nur geschlossen werden, nur wenn sie keine offenen Aufgaben übrig hat.
- **Bereich:** Meldungen/Aufgaben
- **Fundstellen:**
  - `src/Service/IssueService.php::closeIssue()`
  - `src/Controller/IssueController.php::close()`
  - `templates/issue/show.html.twig::Meldung schließen-Button`
- **Gegenbeobachtung:** Die Regel gilt nur über den Button “Meldung schließen”. Über das Status-Auswahlfeld (Controller::status()) und die Sammeländerung (Controller::bulk()) lässt sich der Status “Geschlossen” ohne Prüfung setzen.
- **Status:** widersprüchlich
- **Offene Frage:** Soll die Regel auch für Statuswechsel und Sammeländerung gelten?

---

## REGEL-03

- **Regel:** Eine neue Aufgabe ist bei Priorität 3 oder höher in 2 Tagen fällig, sonst in 14 Tagen.
- **Bereich:** Aufgaben
- **Fundstellen:**
  - `src/Service/IssueService.php::createTaskFromIssue()`
  - `templates/issue/show.html.twig::Aufgaben fällig Spalte`
- **Gegenbeobachtung:** - 
- **Status:** zu klären
- **Offene Frage:** Sind hier Kalendertage oder Werktage gemeint?

---

## REGEL-04

- **Regel:** Ist eine Mieteinheit angegeben, wird das zugehörige Objekt aus dem Gebäude der Einheit übernommen und ein zuvor angegebenes Objekt überschrieben.
- **Bereich:** Meldungen
- **Fundstellen:**
  - `src/Service/IssueService.php::createIssue()`
  - `src/Controller/IssueController.php::new()`
- **Gegenbeobachtung:** Das Formular erlaubt die Auswahl von Objekt und Mieteinheit unabhängig voneinander; die Zuordnung wird erst beim Speichern anhand der Einheit korrigiert.
- **Status:** bestätigt
- **Offene Frage:** -

---

## REGEL-05

- **Regel:** Ist bei einer Meldung zu einer Mieteinheit kein meldender Mieter angegeben, wird der erste Mieter des ersten aktiven Mietverhältnisses dieser Einheit übernommen, sofern ein aktives Mietverhältnis mit Mietern gefunden wird. Wird kein Mieter gefunden, kann die Meldung trotzdem ohne Mieter angelegt werden.
- **Bereich:** Meldungen
- **Fundstellen:**
  - `src/Service/IssueService.php::createIssue()`
  - `src/Form/IssueType.php::Feld tenant`
- **Gegenbeobachtung:** Keine Fehlermeldung, Ausnahme oder Warnung, wenn kein aktives Mietverhältnis oder kein Mieter gefunden wird.
- **Status:** zu klären
- **Offene Frage:** Soll beim Versuch, eine Meldung für eine Mieteinheit ohne zugeordneten Mieter anzulegen, ein Fehler, eine Ausnahme oder eine Warnung ausgegeben werden?

---

## REGEL-06

- **Regel:** Fehlt eine zuständige Person, wird beim Erfassen der aktuell angemeldete Benutzer als zuständig gesetzt.
- **Bereich:** Meldungen
- **Fundstellen:**
  - `src/Service/IssueService.php::createIssue()`
  - `src/Form/IssueType.php::Feld assignee`
- **Gegenbeobachtung:** -
- **Status:** bestätigt
- **Offene Frage:** -

---

## REGEL-07

- **Regel:** Beim Erfassen einer Meldung wird eine Meldungsnummer im Format ME- plus fünfstelliger Nummer vergeben. Die Nummer wird aus der aktuellen Anzahl gespeicherter Meldungen berechnet: `2000 + Anzahl + 1`.
- **Bereich:** Meldungen
- **Fundstellen:**
  - `src/Service/IssueService.php::createIssue()`
  - `src/Repository/IssueRepository.php::nextNumber()`
- **Gegenbeobachtung:** Die Nummer basiert auf der Anzahl vorhandener Meldungen und nicht auf einer fortlaufenden Sequenz. Die Datenbank verlangt zugleich Eindeutigkeit. Verhalten bei paralleler Erstellung oder gelöschten Meldungen ist nicht abgesichert.
- **Status:** zu klären
- **Offene Frage:** Soll die Nummerierung dauerhaft fortlaufend und gegen parallele Vergabe abgesichert sein?

---

## REGEL-08

- **Regel:** Eine Meldung mit Priorität 4 oder höher wird beim Erfassen direkt auf IN_REVIEW gesetzt.
- **Bereich:** Meldungen
- **Fundstellen:**
  - `src/Service/IssueService.php::createIssue()`
  - `src/Entity/Issue.php::PRIORITIES, $status`
- **Gegenbeobachtung:** Das Formular bietet nur Prioritäten 1 bis 4 an; die Regel verwendet aber >= 4. Für niedrigere Prioritäten bleibt der Standardstatus NEW.
- **Status:** zu klären
- **Offene Frage:** Soll die automatische Prüfung ausschließlich für die auswählbare Priorität „dringend“ gelten?

---

## REGEL-09

- **Regel:** Beim Erfassen wird ein Statusverlaufseintrag mit dem bisherigen Status `null`, dem aktuellen Meldungsstatus, dem Benutzernamen des erfassenden Benutzers und dem Kommentar „Meldung erfasst“ angelegt.
- **Bereich:** Meldungen
- **Fundstellen:**
  - `src/Service/IssueService.php::createIssue()`
  - `src/Entity/IssueStatusChange.php::Konstruktor`
- **Gegenbeobachtung:** Nicht alle späteren Statusänderungswege legen ebenfalls einen Verlaufseintrag an; siehe REGEL-10.
- **Status:** bestätigt
- **Offene Frage:** -

---

## REGEL-10

- **Regel:** Eine Statusänderung über das Status-Auswahlfeld der Detailansicht wird nur verarbeitet, wenn ein neuer, nicht-leerer Status eingegeben wurde und dieser vom bisherigen Status abweicht. Dabei wird ein Verlaufseintrag mit Benutzer und Kommentar gespeichert.
- **Bereich:** Meldungen
- **Fundstellen:**
  - `src/Controller/IssueController.php::status()`
  - `src/Entity/Issue.php::STATUSES`
- **Gegenbeobachtung:** Der eingegebene Status wird nicht gegen die erlaubten Statuswerte validiert. Beim Schließen (`IssueService::closeIssue()`), bei der Sammeländerung (`IssueController::bulk()`) und beim automatischen Wechsel auf `IN_PROGRESS` nach dem Anlegen einer Aufgabe (`IssueService::createTaskFromIssue()`) wird zwar der Meldungsstatus geändert, aber kein Verlaufseintrag angelegt. Die Detailansicht zeigt ausschließlich gespeicherte Verlaufseinträge an.
- **Status:** widersprüchlich
- **Offene Frage:** Soll jede Statusänderung – einschließlich Schließen, Sammeländerung und automatischer Wechsel – mit altem Status, neuem Status, Zeitpunkt und auslösendem Benutzer in der Historie erfasst werden?

---

## REGEL-11

- **Regel:** Wird aus einer Meldung eine Aufgabe erstellt, wechselt die Meldung von `NEW` oder `IN_REVIEW` auf `IN_PROGRESS`. Bei anderen Meldungsstatus bleibt der Status unverändert.
- **Bereich:** Meldungen/Aufgaben
- **Fundstellen:**
  - `src/Service/IssueService.php::createTaskFromIssue()`
- **Gegenbeobachtung:** Der automatische Statuswechsel erzeugt an dieser Stelle keinen Statusverlaufseintrag.
- **Status:** zu klären
- **Offene Frage:** Soll der automatische Statuswechsel ebenfalls in der Historie protokolliert werden?

---

## REGEL-12

- **Regel:** Für Meldungen der Kategorien Heizung, Sanitär, Elektro und Aufzug wird jeweils ein Dienstleister mit passendem Gewerk gesucht. Wird einer gefunden, werden Dienstleister und Kontaktperson übernommen und der Aufgabenstatus auf `ASSIGNED` gesetzt.
- **Bereich:** Meldungen/Aufgaben
- **Fundstellen:**
  - `src/Service/IssueService.php::createTaskFromIssue()`
  - `src/Entity/Issue.php::CATEGORIES`
- **Gegenbeobachtung:** Für Fenster, Schimmel, Beschwerden und Sonstiges gibt es keine Zuordnung in der Abbildung. Wird kein passender Dienstleister gefunden, setzt dieser Code weder Dienstleister noch Aufgabenstatus.
- **Status:** zu klären
- **Offene Frage:** Soll es auch für die übrigen Kategorien eine Dienstleisterzuordnung geben?

---

## REGEL-13

- **Regel:** Die Meldungsliste zeigt standardmäßig offene Meldungen. „Offen“ bedeutet dort: Status ist weder `CLOSED` noch `REJECTED`. Der Filter „alle“ schränkt den Status nicht ein; ein Statusfilter zeigt genau diesen Status.
- **Bereich:** Meldungen
- **Fundstellen:**
  - `src/Controller/IssueController.php::index()`
  - `src/Repository/IssueRepository.php::findByStatusFilter()`
- **Gegenbeobachtung:** `RESOLVED` zählt in dieser Listenfilterung weiterhin als offen.
- **Status:** zu klären
- **Offene Frage:** Soll „offen“ auch erledigte (`RESOLVED`) Meldungen ausschließen?

---

## REGEL-14

- **Regel:** Die Zählmethode für offene Meldungen zählt nur Meldungen, deren Status weder `RESOLVED`, `CLOSED` noch `REJECTED` ist.
- **Bereich:** Meldungen
- **Fundstellen:**
  - `src/Repository/IssueRepository.php::countOpen()`
  - `src/Repository/IssueRepository.php::findByStatusFilter()`
- **Gegenbeobachtung:** Das weicht vom Listenfilter „offen“ ab, der `RESOLVED` nicht ausschließt.
- **Status:** widersprüchlich
- **Offene Frage:** Welche Definition von „offen“ ist fachlich maßgeblich?

---

## REGEL-15

- **Regel:** Die Laufzeiten zweier Mietverhältnisse derselben Mieteinheit dürfen sich nicht überschneiden; Entwürfe zählen dabei nicht mit.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-05 Mietverhältnis anlegen
- **Vorbedingung:** Die Laufzeit des neuen Mietverhältnisses überschneidet sich mit keiner Laufzeit eines anderen Mietverhältnisses derselben Mieteinheit, das nicht Entwurf ist. Ein fehlendes Mietende gilt als »unbegrenzt«.
- **Nachbedingung:** –
- **Invariante:** Für jede Mieteinheit und jeden Tag gibt es höchstens ein Mietverhältnis (außer Entwürfen), dessen Laufzeit diesen Tag enthält.
- **Betroffene Objekte:** mehrere Mietverhältnisse, Mieteinheit (nur Einheitsnummer)
- **Aggregat:** mehrere Mietverhältnisse → Anwendungsschicht (Domänendienst »Belegung prüfen«), Vergleich über die Operation »überschneidet sich mit« des Wertobjekts Zeitraum
- **Fundstellen:**
  - `src/Service/TenancyService.php::createTenancy()` – Fehlermeldung »Der Vertragszeitraum überschneidet sich …«
  - `src/Repository/TenancyRepository.php::findOverlapping()` – Entwürfe ausgenommen; Ende leer oder Ende ≥ neuer Beginn, und Beginn ≤ neues Ende
  - `src/Service/TenancyService.php::createTenancy()` – zusätzlich: kein laufendes Mietverhältnis der Einheit (`findActiveForUnit()`)
- **Gegenbeobachtung:** (1) Geprüft wird nur beim Anlegen; Kündigung, Aufhebung und Auszug ändern das Mietende ohne erneute Prüfung. (2) Weil Entwürfe nicht zählen, sind zwei Entwürfe für dieselbe Einheit möglich (die Einheit ist nach dem ersten »reserviert«, und reservierte Einheiten sind zugelassen, REGEL-01). (3) Die zweite Prüfung »kein laufendes Mietverhältnis« verbietet einen Nachmieter-Vertrag während der Kündigungsfrist, auch wenn sich die Laufzeiten nicht überschneiden.
- **Status:** widersprüchlich
- **Entscheidung:** Maßgeblich ist allein die Überschneidung der Laufzeiten; die Zusatzprüfung »kein laufendes Mietverhältnis« entfällt. Beim Aktivieren wird die Überschneidung erneut geprüft, damit von zwei Entwürfen nur einer wirksam werden kann.
- **Offene Frage:** F-12 – Nachmieter während der Kündigungsfrist?

---

## REGEL-16

- **Regel:** Das Mietende liegt nie vor dem Mietbeginn.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-05 anlegen, AF-08 kündigen, AF-09 aufheben, AF-10 Auszug protokollieren
- **Vorbedingung:** –
- **Nachbedingung:** –
- **Invariante:** Ist ein Mietende gesetzt, gilt Mietende ≥ Mietbeginn. (Regel des Wertobjekts Zeitraum – jede Änderung der Laufzeit muss sie einhalten.)
- **Betroffene Objekte:** Mietverhältnis (Laufzeit)
- **Aggregat:** Mietverhältnis
- **Fundstellen:**
  - `src/Service/TenancyService.php::createTenancy()` – Fehlermeldung »Vertragsende liegt vor Vertragsbeginn.«
- **Gegenbeobachtung:** Nur beim Anlegen geprüft. Die Aufhebung setzt ein beliebiges Mietende (Standard: heute) – wird ein Entwurf mit Mietbeginn im nächsten Monat heute aufgehoben, liegt das Ende vor dem Beginn (`terminateImmediately()`). Ebenso kann beim Auszug ein Übergabedatum vor dem Mietbeginn das Mietende werden (`recordHandover()`).
- **Status:** widersprüchlich
- **Entscheidung:** Invariante des Wertobjekts Zeitraum; gilt für jeden Befehl, der die Laufzeit ändert.
- **Offene Frage:** –

---

## REGEL-17

- **Regel:** Jedes Mietverhältnis erhält beim Anlegen eine eindeutige Vertragsnummer im Format »MV-« und fünf Ziffern; sie ändert sich nie.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-05 Mietverhältnis anlegen
- **Vorbedingung:** –
- **Nachbedingung:** Vertragsnummer = »MV-« + (1000 + Anzahl vorhandener Mietverhältnisse + 1), fünfstellig mit führenden Nullen.
- **Invariante:** Keine zwei Mietverhältnisse haben dieselbe Vertragsnummer; die Vertragsnummer eines Mietverhältnisses ändert sich nicht.
- **Betroffene Objekte:** alle Mietverhältnisse
- **Aggregat:** keines – Aufgabe der Ablage (Nummernvergabe)
- **Fundstellen:**
  - `src/Service/TenancyService.php::createTenancy()`
  - `src/Repository/TenancyRepository.php::nextContractNumber()`
  - `src/Entity/Tenancy.php` – Vertragsnummer eindeutig in der Datenbank
- **Gegenbeobachtung:** Wie REGEL-07 bei Meldungen: Die Nummer hängt von der Anzahl ab, nicht von einer fortlaufenden Folge. Bei gleichzeitigem Anlegen entsteht dieselbe Nummer (die Datenbank lehnt das zweite ab). Altdaten mit kleineren Nummern (z. B. MV-00987 in den Beispieldaten) passen nicht ins Schema »ab 1001«.
- **Status:** zu klären
- **Entscheidung:** Im Modell nur: »eindeutig, unveränderlich, Format MV- + 5 Ziffern«. Das Verfahren der Vergabe ist Sache der Ablage.
- **Offene Frage:** Muss die Vertragsnummer lückenlos fortlaufend sein (z. B. für die Buchhaltung)?

---

## REGEL-18

- **Regel:** Werden beim Anlegen Kaltmiete, Nebenkostenvorauszahlung oder Kaution nicht angegeben, werden sie vorbelegt: Kaltmiete und Nebenkostenvorauszahlung aus dem Angebot der Mieteinheit, Kaution mit dem Dreifachen der Kaltmiete.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-05 Mietverhältnis anlegen
- **Vorbedingung:** Ist keine Kaltmiete angegeben, hat die Mieteinheit eine Angebotsmiete (sonst kann nicht angelegt werden).
- **Nachbedingung:** Kaltmiete = angegebener Wert, sonst Angebotsmiete. Nebenkostenvorauszahlung = angegebener Wert, sonst Nebenkostenvorauszahlung (Angebot) der Einheit. Kaution = angegebener Wert, sonst 3 × Kaltmiete (auf Cent gerundet).
- **Invariante:** Kaltmiete, Nebenkostenvorauszahlung und Kaution sind ≥ 0. Spätere Änderungen der Angebotsmiete ändern die Kaltmiete des Mietverhältnisses nicht.
- **Betroffene Objekte:** Mietverhältnis; Mieteinheit (Angebotsmiete, nur gelesen)
- **Aggregat:** Mietverhältnis (die Angebotswerte werden beim Befehl »anlegen« als Werte übergeben)
- **Fundstellen:**
  - `src/Service/TenancyService.php::createTenancy()` – Vorbelegung, Kaution `× 3`
  - `src/Controller/TenancyController.php::new()` – füllt das Formular schon mit den Angebotswerten
  - `src/DataFixtures/AppFixtures.php` – Angebotsmiete später erhöht, »der Vertrag behält den alten Wert«
- **Gegenbeobachtung:** Ein Betrag von 0 gilt im Code als »nicht angegeben« und wird überschrieben. Die Angebotsmiete der Einheit ist optional – fehlt sie, scheitert das Speichern, weil die Kaltmiete Pflicht ist. Eine Obergrenze für die Kaution wird nicht geprüft.
- **Status:** zu klären
- **Entscheidung:** Vorbelegung bleibt als Nachbedingung des Befehls »anlegen«; 0 ist ein gültiger Wert (nur fehlende Werte werden vorbelegt).
- **Offene Frage:** F-15 – Darf die Kaution höher sein als drei Kaltmieten (gesetzliche Obergrenze für Wohnraum)? Gilt das auch für Gewerbe?

---

## REGEL-19

- **Regel:** Der Zustand der Mieteinheit folgt dem Mietverhältnis: angelegt → reserviert, aktiviert → vermietet, gekündigt oder aufgehoben → gekündigt, beendet → frei bzw. Renovierung bei Übergabemängeln.
- **Bereich:** Vermietung → Bestand
- **Anwendungsfall:** AF-03, AF-05, AF-07, AF-08, AF-09, AF-10
- **Vorbedingung:** –
- **Nachbedingung:** nach jedem Ereignis des Mietverhältnisses hat die Mieteinheit den zugehörigen Zustand (Tabelle in `verhalten.md`, Abschnitt 4).
- **Invariante:** –
- **Betroffene Objekte:** Mietverhältnis, Mieteinheit
- **Aggregat:** mehrere → die Mieteinheit reagiert auf die Ereignisse des Mietverhältnisses (E-17)
- **Fundstellen:**
  - `src/Service/TenancyService.php::createTenancy()`, `activate()`, `terminateImmediately()`, `recordHandover()`
  - `src/Controller/TenancyController.php::terminate()`
  - `src/Service/RentalService.php::acceptProspect()`
- **Gegenbeobachtung:** Derselbe Zustand wird an sechs Stellen direkt gesetzt, ohne den bisherigen Zustand der Einheit zu prüfen (z. B. eine gesperrte Einheit wird beim Aktivieren »vermietet«). Zusätzlich ist der Zustand im Bestand frei wählbar (`RentalUnitType`), sodass er dem Mietverhältnis widersprechen kann.
- **Status:** widersprüchlich
- **Entscheidung:** Alternative B aus VL 4: getrennte Aggregate, Abstimmung über Ereignisse. Im Bestand sind reserviert/vermietet/gekündigt nicht mehr von Hand wählbar.
- **Offene Frage:** –

---

## REGEL-20

- **Regel:** Nur ein Entwurf mit mindestens einem Mieter kann aktiviert werden; danach ist das Mietverhältnis aktiv, der Einzug ist geplant und die erste Miete wird gefordert.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-07 Mietverhältnis aktivieren
- **Vorbedingung:** Zustand = Entwurf. Mindestens ein Mieter ist eingetragen. Keine Überschneidung mit einem anderen nicht-Entwurf-Mietverhältnis der Einheit (REGEL-15).
- **Nachbedingung:** Zustand = aktiv. Ereignis »Mietverhältnis aktiviert«. Darauf: Mieteinheit = vermietet; Übergabetermin (Einzug) am Mietbeginn um 10:00 Uhr (1 Stunde); Sollstellungen für Kaltmiete und Nebenkostenvorauszahlung für den Monat des Mietbeginns, fällig am 3. des Monats.
- **Invariante:** –
- **Betroffene Objekte:** Mietverhältnis, Mieterliste; über Ereignis: Mieteinheit, Termin, Sollstellung
- **Aggregat:** Mietverhältnis (Folgen über Ereignis)
- **Fundstellen:**
  - `src/Service/TenancyService.php::activate()`
  - `src/Service/AppointmentService.php::createHandover()` – Termin 10:00, 1 Stunde
  - `src/Service/TenancyService.php::createChargesForMonth()` – fällig am 3.
  - `templates/tenancy/show.html.twig` – Button nur bei Entwurf
- **Gegenbeobachtung:** Code und Oberfläche stimmen überein. Aber: Der Zustand der Einheit wird nicht geprüft; die Vermietung erzeugt selbst Sollstellungen (Wissen der Abrechnung).
- **Status:** bestätigt
- **Entscheidung:** Termin und Sollstellungen sind keine Aufgabe des Mietverhältnisses – andere Kontexte reagieren auf »Mietverhältnis aktiviert« (`kontexte.md`).
- **Offene Frage:** –

---

## REGEL-21

- **Regel:** Ein laufendes (aktives oder gekündigtes) Mietverhältnis hat immer mindestens einen Mieter.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-06 Mieter eines Mietverhältnisses ändern
- **Vorbedingung:** (für »Mieter entfernen«) Ist das Mietverhältnis laufend, bleibt nach dem Entfernen mindestens ein Mieter.
- **Nachbedingung:** –
- **Invariante:** Zustand aktiv oder gekündigt ⇒ Anzahl Mieter ≥ 1.
- **Betroffene Objekte:** Mietverhältnis, Mieterliste
- **Aggregat:** Mietverhältnis – nur die Wurzel ändert die Mieterliste (Beispiel VL 4)
- **Fundstellen:**
  - `src/Service/TenancyService.php::removeTenant()` – »Der letzte Mieter eines aktiven Vertrags kann nicht entfernt werden.«
  - `src/Service/TenancyService.php::activate()` – mindestens ein Mieter
- **Gegenbeobachtung:** Geprüft wird nur der Zustand aktiv. Bei einem **gekündigten** Mietverhältnis kann der letzte Mieter entfernt werden – es läuft dann ohne Vertragspartner weiter.
- **Status:** widersprüchlich
- **Entscheidung:** Die Regel gilt für »laufend« (aktiv und gekündigt), nicht nur für aktiv (E-24).
- **Offene Frage:** F-10 (bestätigen lassen)

---

## REGEL-22

- **Regel:** Mieter können nur bei einem Entwurf, einem aktiven oder einem gekündigten Mietverhältnis aufgenommen oder entfernt werden; jeder Mieter steht höchstens einmal in einem Mietverhältnis.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-06 Mieter eines Mietverhältnisses ändern
- **Vorbedingung:** Zustand = Entwurf, aktiv oder gekündigt. Beim Aufnehmen: der Mieter ist noch nicht eingetragen. Beim Entfernen: REGEL-21.
- **Nachbedingung:** Mieterliste enthält den Mieter (aufnehmen) bzw. nicht mehr (entfernen).
- **Invariante:** Ein Mieter steht höchstens einmal in der Mieterliste eines Mietverhältnisses.
- **Betroffene Objekte:** Mietverhältnis, Mieterliste (Mieternummern)
- **Aggregat:** Mietverhältnis
- **Fundstellen:**
  - `src/Service/TenancyService.php::addTenant()`, `removeTenant()`
  - `src/Entity/Tenancy.php::addTenant()` – doppelter Mieter wird stillschweigend ignoriert
  - `templates/tenancy/show.html.twig` – Buttons »entfernen« und »Mieter hinzufügen« in jedem Zustand
- **Gegenbeobachtung:** Das Altsystem erlaubt Änderungen der Mieterliste in jedem Zustand, auch nach Aufhebung oder Ende.
- **Status:** widersprüchlich
- **Entscheidung:** Nach Aufhebung und Ende ist die Mieterliste unveränderlich – sie dokumentiert, wer Vertragspartner war.
- **Offene Frage:** –

---

## REGEL-23

- **Regel:** Nur ein aktives Mietverhältnis kann gekündigt werden; das Mietende liegt dann drei Monate nach dem Kündigungsdatum, und die Rückgabe wird geplant.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-08 Mietverhältnis kündigen
- **Vorbedingung:** Zustand = aktiv. Ein Kündigungsdatum ist angegeben.
- **Nachbedingung:** Zustand = gekündigt. Kündigungsdatum gesetzt. Mietende = Kündigungsdatum + Kündigungsfrist (3 Monate). Ereignis »Mietverhältnis gekündigt«. Darauf: Mieteinheit = gekündigt; Übergabetermin (Auszug) am Mietende um 10:00 Uhr.
- **Invariante:** REGEL-16 (Mietende ≥ Mietbeginn).
- **Betroffene Objekte:** Mietverhältnis; über Ereignis: Mieteinheit, Übergabetermin
- **Aggregat:** Mietverhältnis (Folgen über Ereignis)
- **Fundstellen:**
  - `src/Controller/TenancyController.php::terminate()` – Fachlogik im Controller, `+3 months`
  - `config/services.yaml` – Parameter `app.notice_period_months: 3`, wird nirgends benutzt
  - `templates/tenancy/show.html.twig` – Button nur bei aktiv **und** Merker `noticeGiven` = nein
- **Gegenbeobachtung:** Die Frist von drei Monaten steht fest im Code – nirgends in der Oberfläche oder im Vertrag. Fehlt das Kündigungsdatum, gilt »heute«; ein Datum in der Zukunft oder vor dem Mietbeginn wird nicht abgelehnt. Bei einem befristeten Mietverhältnis überschreibt die Kündigung das Mietende, auch wenn es früher lag (B-08). Der Merker `noticeGiven` wird nicht gesetzt (B-05).
- **Status:** widersprüchlich
- **Entscheidung:** Die Frist gehört ins Modell, nicht in den Controller: benannter Wert **Kündigungsfrist** (heute 3 Monate). Der ungenutzte Parameter zeigt, dass sie einmal einstellbar sein sollte (E-23). Eine Kündigung verlängert ein befristetes Mietverhältnis nicht: Mietende = das frühere von bisherigem Mietende und Kündigungsdatum + Frist (Annahme, F-17). Der Merker entfällt (E-14).
- **Offene Frage:** F-06 – Gilt die Frist immer (lange Mietdauer, Gewerbe, Kündigung durch die Hausverwaltung)? F-17 – befristetes Mietverhältnis kündigen?

---

## REGEL-24

- **Regel:** Nur die Administration kann ein aktives oder gekündigtes Mietverhältnis aufheben; es endet dann ohne Kündigungsfrist zum gewählten Datum, und die Rückgabe wird geplant.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-09 Mietverhältnis aufheben
- **Vorbedingung:** Zustand = aktiv oder gekündigt. Akteur = Administration. Gewähltes Mietende ≥ Mietbeginn (REGEL-16).
- **Nachbedingung:** Zustand = aufgehoben. Mietende = gewähltes Datum (Vorschlag: heute). Ereignis »Mietverhältnis aufgehoben«. Darauf: Mieteinheit = gekündigt; Übergabetermin (Auszug) am Mietende um 10:00 Uhr.
- **Invariante:** REGEL-16.
- **Betroffene Objekte:** Mietverhältnis; über Ereignis: Mieteinheit, Übergabetermin
- **Aggregat:** Mietverhältnis (Folgen über Ereignis)
- **Fundstellen:**
  - `src/Service/TenancyService.php::terminateImmediately()`
  - `src/Controller/TenancyController.php::terminateImmediately()` – Standard »heute«
  - `templates/tenancy/show.html.twig` – Button nur bei aktiv/gekündigt und `ROLE_ADMIN`
- **Gegenbeobachtung:** Weder Zustand noch Rolle werden im Code geprüft – nur das Template blendet den Button aus. Über einen direkten Aufruf kann jeder angemeldete Nutzer auch Entwürfe und beendete Mietverhältnisse aufheben (B-02). Zusätzlich wird der Merker `noticeGiven` gesetzt.
- **Status:** widersprüchlich
- **Entscheidung:** Alternative B aus VL 4: Rolle und Zustand stehen im Modell (Vorbedingung) – die neue Schnittstelle erzwingt sie (E-22). Der Merker entfällt (E-14).
- **Offene Frage:** F-07 – Sind Aufhebung (einvernehmlich) und fristlose Kündigung ein Vorgang? F-13 – Gilt ein aufgehobenes Mietverhältnis bis zum Auszug noch als »laufend«?

---

## REGEL-25

- **Regel:** Ein Einzug kann für ein aktives oder gekündigtes Mietverhältnis genau einmal protokolliert werden; der Zustand ändert sich dadurch nicht.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-10 Übergabe protokollieren (Einzug)
- **Vorbedingung:** Zustand = aktiv oder gekündigt. Es gibt noch keine Übergabe der Art Einzug.
- **Nachbedingung:** Übergabe (Einzug) mit Übergabedatum, Zählerständen, Schlüsselanzahl, Übergabemängeln und Bemerkung ist Teil des Mietverhältnisses. Zustand unverändert. Ereignis »Einzug protokolliert«.
- **Invariante:** Höchstens eine Übergabe je Art (Einzug, Auszug) pro Mietverhältnis.
- **Betroffene Objekte:** Mietverhältnis, Übergabe
- **Aggregat:** Mietverhältnis
- **Fundstellen:**
  - `src/Service/TenancyService.php::recordHandover()`
  - `src/Controller/TenancyController.php::handover()` – Art vorbelegt: Auszug bei gekündigt/aufgehoben, sonst Einzug
  - `templates/tenancy/show.html.twig` – Button bei aktiv, gekündigt, aufgehoben
- **Gegenbeobachtung:** Beliebig viele Einzüge, in jedem Zustand (B-06).
- **Status:** widersprüchlich
- **Entscheidung:** Höchstens ein Einzug je Mietverhältnis (E-15); der Einzug kann nachgeholt werden, solange das Mietverhältnis läuft.
- **Offene Frage:** –

---

## REGEL-26

- **Regel:** Ein Auszug beendet ein gekündigtes oder aufgehobenes Mietverhältnis (bei befristetem Mietverhältnis auch ein aktives nach Ablauf); die Mieteinheit wird danach frei oder bei Übergabemängeln renoviert.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-10 Übergabe protokollieren (Auszug)
- **Vorbedingung:** Zustand = gekündigt oder aufgehoben – **oder** Zustand = aktiv, das Mietverhältnis ist befristet und das Mietende ist erreicht. Es gibt noch keine Übergabe der Art Auszug.
- **Nachbedingung:** Übergabe (Auszug) ist Teil des Mietverhältnisses. Zustand = beendet. Mietende = Übergabedatum, falls bisher keines gesetzt war. Ereignis »Mietverhältnis beendet« (mit »Übergabemängel ja/nein«). Darauf: Mieteinheit = Renovierung, wenn Übergabemängel eingetragen sind, sonst frei.
- **Invariante:** REGEL-16; höchstens ein Auszug (REGEL-25).
- **Betroffene Objekte:** Mietverhältnis, Übergabe; über Ereignis: Mieteinheit
- **Aggregat:** Mietverhältnis (Folgen über Ereignis)
- **Fundstellen:**
  - `src/Service/TenancyService.php::recordHandover()`
  - `templates/tenancy/show.html.twig` – Button bei aktiv, gekündigt, aufgehoben
- **Gegenbeobachtung:** Der Zustand wird nicht geprüft: Auszug beendet auch ein nie gekündigtes aktives (B-01) oder einen Entwurf (B-03).
- **Status:** widersprüchlich
- **Entscheidung:** Die Kante aktiv → beendet bleibt nur für befristete Mietverhältnisse nach Ablauf (E-21). Ein unbefristetes Mietverhältnis muss vorher gekündigt oder aufgehoben werden.
- **Offene Frage:** –

---

## REGEL-27

- **Regel:** Einem Interessenten kann nur einmal zugesagt werden, und nur solange er weder zugesagt noch abgesagt ist; aus ihm wird dann ein Mieter, und seine gewünschte Einheit wird für ihn reserviert, wenn sie frei ist.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-03 Zusage erteilen
- **Vorbedingung:** Zustand des Interessenten = neu, Besichtigung geplant oder Bewerbung eingegangen.
- **Nachbedingung:** Zustand = zugesagt. Ereignis »Interessent zugesagt«. Darauf: ein Mieter mit Name und Kontakt des Interessenten und Herkunft = Interessentennummer ist angelegt; ist die gewünschte Einheit frei, ist sie für diesen Mieter reserviert (sonst bleibt sie unverändert).
- **Invariante:** Aus einem Interessenten entsteht höchstens ein Mieter.
- **Betroffene Objekte:** Interessent; über Ereignis: Mieter, Mieteinheit
- **Aggregat:** Interessent (Folgen über Ereignis)
- **Fundstellen:**
  - `src/Service/RentalService.php::acceptProspect()`
  - `src/Controller/LettingController.php::accept()` – Weiterleitung zur Vertragsanlage
  - `templates/letting/prospects.html.twig` Z. 20 – Button nur bei neu, Besichtigung geplant, Bewerbung eingegangen
- **Gegenbeobachtung:** Der Zustand wird nur im Template geprüft; eine zweite Zusage legt einen zweiten Mieter an (F-03). Der Name wird am letzten Leerzeichen in Vor- und Nachname geteilt. Die Herkunft steht nur als Freitext in der Notiz des Mieters. Ist die Einheit nicht frei, wird das nicht gemeldet.
- **Status:** widersprüchlich
- **Entscheidung:** Zustandsprüfung im Modell; Name wird schon beim Interessenten als Personenname erfasst (kein Teilen mehr); Herkunft als Verweis (E-18). Die Reservierung merkt sich den Mieter (E-20).
- **Offene Frage:** F-03 (bestätigen lassen)

---

## REGEL-28

- **Regel:** Für einen Interessenten, dem weder zugesagt noch abgesagt wurde, kann eine Besichtigung einer Mieteinheit geplant werden; ein neuer Interessent steht danach auf »Besichtigung geplant«.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-02 Besichtigung planen
- **Vorbedingung:** Zustand des Interessenten = neu, Besichtigung geplant oder Bewerbung eingegangen. Mieteinheit und Besichtigungszeitpunkt sind angegeben.
- **Nachbedingung:** Eine Besichtigung (Zustand geplant) ist Teil des Interessenten. War der Interessent neu, ist er jetzt »Besichtigung geplant«; sonst bleibt sein Zustand. Ereignis »Besichtigung geplant«. Darauf: Termin »Besichtigung« zum Besichtigungszeitpunkt, 30 Minuten.
- **Invariante:** –
- **Betroffene Objekte:** Interessent, Besichtigung; über Ereignis: Termin
- **Aggregat:** Interessent
- **Fundstellen:**
  - `src/Service/RentalService.php::planViewing()`
  - `src/Controller/LettingController.php::newViewing()` – Vorschlag morgen 17:00, Mitarbeiter = angemeldeter Benutzer (nur Vorschläge der Oberfläche, keine Regel)
  - `templates/letting/prospects.html.twig` Z. 20 – Button nur bei neu, Besichtigung geplant, Bewerbung eingegangen
- **Gegenbeobachtung:** Der Code setzt den Interessenten immer auf »Besichtigung geplant« – auch aus »Bewerbung eingegangen«, »zugesagt« oder »abgesagt« (B-10).
- **Status:** widersprüchlich
- **Entscheidung:** Eine Besichtigung setzt den Zustand nicht zurück; zugesagte und abgesagte Interessenten können keine Besichtigung mehr bekommen (E-25).
- **Offene Frage:** F-04 – Wie wird eine Besichtigung durchgeführt oder abgesagt?

---

## REGEL-29

- **Regel:** Der Zustand eines Interessenten ändert sich nur in der festgelegten Folge (neu → Besichtigung geplant → Bewerbung eingegangen → zugesagt oder abgesagt); zugesagt und abgesagt sind endgültig.
- **Bereich:** Vermietung
- **Anwendungsfall:** AF-01 Interessent erfassen und pflegen
- **Vorbedingung:** Jeder Zustandswechsel ist ein Übergang aus `verhalten.md`, Abschnitt 2.
- **Nachbedingung:** –
- **Invariante:** Ein zugesagter oder abgesagter Interessent ändert seinen Zustand nicht mehr.
- **Betroffene Objekte:** Interessent
- **Aggregat:** Interessent
- **Fundstellen:**
  - `src/Form/ProspectType.php` – Feld `status` frei wählbar
  - `src/Controller/LettingController.php::editProspect()`, `handleProspectForm()`
- **Gegenbeobachtung:** Der Zustand ist im Formular frei wählbar, z. B. von »zugesagt« zurück auf »neu« (B-09). »Bewerbung eingegangen« und »Absage« haben keine eigene Aktion (B-12).
- **Status:** widersprüchlich
- **Entscheidung:** Der Zustand ist kein Formularfeld mehr; eigene Befehle »Bewerbung erfassen« und »absagen« (E-25). E-04 (»Absage als Teil von AF-01«) wird damit für das Zielsystem überholt.
- **Offene Frage:** F-05 – Was genau ist eine Bewerbung?

---

## REGEL-30

- **Regel:** Jeder Eigentümer hat eine eindeutige Eigentümernummer im Format »EI-« und vier Ziffern.
- **Bereich:** Bestand
- **Anwendungsfall:** AF-11 Eigentümer pflegen *(Vorschlag aus `docs/legacy_funcs.md`, noch nicht in `anwendungsfaelle.md`)*
- **Vorbedingung:** –
- **Nachbedingung:** Beim Anlegen ist die Eigentümernummer vorbelegt mit »EI-« + (Anzahl vorhandener Eigentümer + 1), vierstellig mit führenden Nullen.
- **Invariante:** Keine zwei Eigentümer haben dieselbe Eigentümernummer.
- **Betroffene Objekte:** alle Eigentümer
- **Aggregat:** keines – Aufgabe der Ablage (Nummernvergabe, wie REGEL-17)
- **Fundstellen:**
  - `src/Controller/OwnerController.php::new()` (Z. 32) – `sprintf('EI-%04d', count(...) + 1)`
  - `src/Entity/Owner.php` (Z. 28) – `unique=true`; `migrations/Version20190301120000.php` (Z. 64) – eindeutiger Index
- **Gegenbeobachtung:** Die Nummer ist nur ein Vorschlag im Formular (`src/Form/OwnerType.php`, Feld `ownerNumber`) und kann beim Anlegen und Bearbeiten von Hand geändert werden. Vergabe über die Anzahl wie bei REGEL-07 und REGEL-17 (N-01).
- **Status:** zu klären
- **Entscheidung:** offen – Vorschlag: wie REGEL-17 und ADR-010 (eindeutig, unveränderlich; Vergabe in der Ablage).
- **Offene Frage:** Darf eine Eigentümernummer nachträglich geändert werden?

---

## REGEL-31

- **Regel:** Jedes Objekt hat eine eindeutige Objektnummer im Format »OB-« und vier Ziffern.
- **Bereich:** Bestand
- **Anwendungsfall:** AF-12 Objekt anlegen/pflegen *(Vorschlag)*
- **Vorbedingung:** –
- **Nachbedingung:** Beim Anlegen ist die Objektnummer vorbelegt mit »OB-« + (Anzahl vorhandener Objekte + 101), vierstellig.
- **Invariante:** Keine zwei Objekte haben dieselbe Objektnummer.
- **Betroffene Objekte:** alle Objekte
- **Aggregat:** keines – Aufgabe der Ablage
- **Fundstellen:**
  - `src/Service/PropertyService.php::nextPropertyNumber()` (Z. 20)
  - `src/Controller/PropertyController.php::new()` (Z. 38)
  - `src/Entity/Property.php` (Z. 25) – `unique=true`; Migration (Z. 69)
- **Gegenbeobachtung:** Wie REGEL-30: im Formular änderbar (`PropertyType`, Feld `propertyNumber`), Vergabe über die Anzahl (N-01). Wird die Objektnummer geändert, behalten die Gebäude die alte Nummer als Vorsilbe (REGEL-32).
- **Status:** zu klären
- **Entscheidung:** offen – Vorschlag: wie REGEL-30.
- **Offene Frage:** –

---

## REGEL-32

- **Regel:** Die Gebäudenummer setzt sich aus der Objektnummer, »-G« und einer laufenden Nummer innerhalb des Objekts zusammen; die Anschrift des Gebäudes wird aus dem Objekt vorbelegt.
- **Bereich:** Bestand
- **Anwendungsfall:** AF-13 Gebäude pflegen *(Vorschlag)*
- **Vorbedingung:** Das Objekt existiert.
- **Nachbedingung:** Gebäudenummer = Objektnummer + »-G« + (Anzahl Gebäude des Objekts + 1), z. B. »OB-0101-G2«. Anschrift = Straße und Hausnummer des Objekts.
- **Invariante:** Innerhalb eines Objekts haben keine zwei Gebäude dieselbe Nummer. *(Annahme – im Code nicht abgesichert)*
- **Betroffene Objekte:** Objekt, seine Gebäude
- **Aggregat:** Objekt (Gebäude als Entität im Objekt, Vorschlag aus `docs/glossar.md`)
- **Fundstellen:**
  - `src/Controller/PropertyController.php::newBuilding()` (Z. 70–71)
  - `src/Entity/Building.php` (Z. 24) – Spalte ohne `unique`; Migration (Z. 49) – kein eindeutiger Index
- **Gegenbeobachtung:** Keine Eindeutigkeit in der Datenbank. Die Nummer ist im Formular änderbar (`BuildingType`). Die laufende Nummer hängt von der Anzahl ab (N-01). In den Beispieldaten gibt es keine Dubletten (Abfrage am 12.12.2026).
- **Status:** zu klären
- **Entscheidung:** offen
- **Offene Frage:** Braucht ein Gebäude überhaupt eine eigene Nummer, oder genügt die Bezeichnung innerhalb des Objekts?

---

## REGEL-33

- **Regel:** Jede Mieteinheit hat eine Einheitsnummer; sie ist nur innerhalb ihres Gebäudes eindeutig.
- **Bereich:** Bestand
- **Anwendungsfall:** AF-14 Mieteinheit anlegen/pflegen *(Vorschlag)*
- **Vorbedingung:** Die Einheitsnummer ist nicht leer.
- **Nachbedingung:** –
- **Invariante:** Innerhalb eines Gebäudes haben keine zwei Mieteinheiten dieselbe Einheitsnummer. *(Annahme – nur in den Beispieldaten erfüllt, im Code nicht abgesichert)*
- **Betroffene Objekte:** Mieteinheit, Gebäude
- **Aggregat:** Mieteinheit (Prüfung über mehrere Einheiten → Anwendungsschicht oder Ablage)
- **Fundstellen:**
  - `src/Entity/RentalUnit.php` (Z. 40–41) – `unitNumber`, nur `@Assert\NotBlank`, kein `unique`
  - `migrations/Version20190301120000.php` (Z. 73) – kein eindeutiger Index auf `unit_number`
  - `src/Form/RentalUnitType.php` (Z. 23) – Nummer wird von Hand eingegeben, keine Vorbelegung
  - `src/DataFixtures/AppFixtures.php` (Z. 136) – Schema »WE 03 links« / »GE 01 …«
- **Gegenbeobachtung:** Die Einheitsnummer ist **systemweit nicht eindeutig**: In den Beispieldaten kommt z. B. »WE 03 links« viermal vor, in verschiedenen Gebäuden (Datenbankabfrage am 12.12.2026). Innerhalb eines Gebäudes gab es keine Dublette, das ist aber nirgends geprüft. ADR-010 und `verhalten.md` (Ereignisse) verweisen auf andere Aggregate über die »Einheitsnummer«, als wäre sie eindeutig.
- **Status:** widersprüchlich
- **Entscheidung:** offen – muss vor dem PIM entschieden werden (ADR-010 betroffen). Vorschlag: eine systemweit eindeutige Einheitsnummer (z. B. Gebäudenummer + Einheitsnummer, »OB-0101-G1-WE 03 links«, oder ein eigener Nummernkreis); die heutige Nummer bleibt als Bezeichnung (»Lage«) erhalten.
- **Offene Frage:** Wie nennt der Fachbereich eine Einheit eindeutig (z. B. am Telefon)?

---

## REGEL-34

- **Regel:** Jedes Objekt gehört genau einem Eigentümer, jedes Gebäude genau einem Objekt und jede Mieteinheit genau einem Gebäude.
- **Bereich:** Bestand
- **Anwendungsfall:** AF-12, AF-13, AF-14 *(Vorschlag)*
- **Vorbedingung:** Beim Anlegen ist die übergeordnete Einheit angegeben (Eigentümer beim Objekt, Objekt beim Gebäude, Gebäude bei der Mieteinheit).
- **Nachbedingung:** –
- **Invariante:** Die Zuordnung ist nie leer.
- **Betroffene Objekte:** Eigentümer, Objekt, Gebäude, Mieteinheit
- **Aggregat:** Objekt (Eigentümer nur über Eigentümernummer); Mieteinheit (Gebäude nur über Nummer, ADR-010)
- **Fundstellen:**
  - `src/Entity/Property.php` (Z. 57–58), `src/Entity/Building.php` (Z. 49–50), `src/Entity/RentalUnit.php` (Z. 46–47) – jeweils `JoinColumn(nullable=false)`
  - `src/Controller/PropertyController.php::newBuilding()` (Z. 69), `src/Controller/RentalUnitController.php::new()` (Z. 44)
- **Gegenbeobachtung:** Die Zuordnung ist jederzeit änderbar, ohne Prüfung: Beim Objekt kann der Eigentümer gewechselt werden (`PropertyType`, Feld `owner`), bei der Mieteinheit das Gebäude (`RentalUnitType`, Feld `building`) – auch wenn die Einheit vermietet ist. Frühere Buchungen behalten den alten Eigentümer (LF-08). Ein inaktiver Eigentümer wird im Formular weiterhin angeboten (REGEL-37).
- **Status:** zu klären
- **Entscheidung:** offen
- **Offene Frage:** Ist ein Eigentümerwechsel ein eigener Vorgang (mit Stichtag, z. B. Verkauf)? Darf eine Mieteinheit das Gebäude wechseln, oder ist das nur eine Fehlerkorrektur?

---

## REGEL-35

- **Regel:** Im Bestand kann der Zustand einer Mieteinheit von Hand auf jeden Wert gesetzt werden.
- **Bereich:** Bestand
- **Anwendungsfall:** AF-14 Mieteinheit anlegen/pflegen *(Vorschlag)*
- **Vorbedingung:** – (Befund: keine)
- **Nachbedingung:** Eine neue Mieteinheit ist »frei«, wenn nichts anderes gewählt wird.
- **Invariante:** –
- **Betroffene Objekte:** Mieteinheit
- **Aggregat:** Mieteinheit
- **Fundstellen:**
  - `src/Entity/RentalUnit.php` (Z. 83) – Standard `AVAILABLE`
  - `src/Form/RentalUnitType.php` (Z. 30) – alle sechs Zustände wählbar
  - `src/Controller/RentalUnitController.php::handleForm()` (Z. 79–92) – speichert ohne Prüfung
- **Gegenbeobachtung:** Der Zustand kann dem Mietverhältnis widersprechen (z. B. »vermietet« ohne Mietverhältnis, S-4). Für »gesperrt« und »Renovierung« gibt es keinen eigenen Befehl und keine Bedingung; in den Beispieldaten ist je eine Einheit gesperrt und in Renovierung.
- **Status:** widersprüchlich
- **Entscheidung:** teilweise entschieden: reserviert, vermietet und gekündigt nur über Ereignisse der Vermietung (REGEL-19, E-17). Für die übrigen Wechsel – Vorschlag: eigene Befehle »sperren« und »entsperren« (nur aus bzw. nach frei) und »Renovierung beginnen« und »Renovierung beenden« (nach frei). Noch als E-xx in `log.md` festzuhalten.
- **Offene Frage:** Darf eine vermietete Einheit gesperrt werden (z. B. Wasserschaden)? Wer darf sperren?

---

## REGEL-36

- **Regel:** Die Leerstandsquote eines Objekts ist der Anteil der freien Mieteinheiten an allen Mieteinheiten des Objekts; als vermietet zählen vermietete und gekündigte Einheiten.
- **Bereich:** Bestand (Auswertung)
- **Anwendungsfall:** – (Ansicht: Objekt anzeigen, Leerstandsbericht, LF-07, LF-60)
- **Vorbedingung:** –
- **Nachbedingung:** Leerstand in % = 100 × freie Einheiten / alle Einheiten, auf eine Stelle gerundet; 0, wenn das Objekt keine Einheiten hat. Mietsumme = Summe der Kaltmieten der aktuellen Mietverhältnisse der vermieteten und gekündigten Einheiten.
- **Invariante:** –
- **Betroffene Objekte:** Objekt, Gebäude, Mieteinheiten, Mietverhältnisse (nur gelesen)
- **Aggregat:** keines – Lesemodell
- **Fundstellen:**
  - `src/Service/PropertyService.php::getStatistics()` (Z. 26–47)
  - `src/Controller/ReportController.php::vacancy()` (Z. 17–25), `src/Controller/PropertyController.php::show()` (Z. 50)
  - `src/Entity/RentalUnit.php::getCurrentTenancy()` (Z. 284–293) – nur aktiv oder gekündigt
- **Gegenbeobachtung:** (1) Reservierte, gesperrte Einheiten und Einheiten in Renovierung zählen weder als frei noch als vermietet, sondern als »sonstige« (N-03). (2) In der Liste ausgeblendete Einheiten zählen mit (N-04). (3) Nach einer Aufhebung ist die Einheit »gekündigt«, das Mietverhältnis aber »aufgehoben«; `getCurrentTenancy()` findet es nicht, die Einheit zählt als vermietet, aber mit Kaltmiete 0.
- **Status:** widersprüchlich
- **Entscheidung:** offen – Vorschlag: Lesemodell im Zielsystem mit derselben Formel; »aufgehoben« zählt wie »gekündigt« (aktuelles Mietverhältnis bis zum Auszug).
- **Offene Frage:** Zählen reservierte Einheiten zum Leerstand (sie bringen noch keine Miete)?

---

## REGEL-37

- **Regel:** Ein Eigentümer kann inaktiv und ein Objekt »Verwaltung beendet« sein; im Altsystem hat das keine Folge.
- **Bereich:** Bestand
- **Anwendungsfall:** AF-11, AF-12 *(Vorschlag)*
- **Vorbedingung:** – (Befund: keine)
- **Nachbedingung:** –
- **Invariante:** –
- **Betroffene Objekte:** Eigentümer, Objekt
- **Aggregat:** Eigentümer; Objekt
- **Fundstellen:**
  - `src/Entity/Owner.php` (Z. 17–18, 65), `src/Form/OwnerType.php` (Z. 25)
  - `src/Entity/Property.php` (Z. 75), `src/Form/PropertyType.php` (Z. 30) – »aktiv« / »Verwaltung beendet«
  - Gegenprobe: außer der Anzeige in `templates/owner/show.html.twig` (Z. 15) liest keine Stelle in `src/` den Status von Eigentümer oder Objekt
- **Gegenbeobachtung:** Für ein Objekt mit beendeter Verwaltung können weiter Mieteinheiten, Mietverhältnisse, Meldungen und Buchungen angelegt werden; ein inaktiver Eigentümer kann neuen Objekten zugeordnet werden (N-02). Es gibt im ganzen Bestand keine Aktion zum Löschen.
- **Status:** zu klären
- **Entscheidung:** offen
- **Offene Frage:** Was darf mit einem Objekt nach Ende der Verwaltung noch geschehen (nur lesen)? Darf ein inaktiver Eigentümer neue Objekte bekommen?

---

## REGEL-38

- **Regel:** Zu jedem Mietverhältnis wird beim Aktivieren ein Übergabetermin für den Einzug und bei Kündigung oder Aufhebung ein Übergabetermin für den Auszug angelegt, jeweils 10:00 bis 11:00 Uhr.
- **Bereich:** Termine (Vermietung → Meldungen/Aufgaben)
- **Anwendungsfall:** AF-07 aktivieren, AF-08 kündigen, AF-09 aufheben
- **Vorbedingung:** –
- **Nachbedingung:** Ein Termin der Art »Wohnungsübergabe« mit Bezug auf das Mietverhältnis existiert: Einzug am Mietbeginn, Auszug am Mietende, Titel mit Einheitsnummer, Beschreibung mit den Namen der Mieter. Fehlt das Datum, liegt der Termin 14 Tage nach heute.
- **Invariante:** –
- **Betroffene Objekte:** Mietverhältnis (nur gelesen), Termin
- **Aggregat:** mehrere → der Termin entsteht als Reaktion auf die Ereignisse »Mietverhältnis aktiviert / gekündigt / aufgehoben« (ADR-006)
- **Fundstellen:**
  - `src/Service/AppointmentService.php::createHandover()` (Z. 26–47) – Datum (Z. 28–31), 10:00 (Z. 33), +1 Stunde (Z. 40), Bezug `TENANCY` (Z. 41–42)
  - `src/Service/TenancyService.php::activate()` (Z. 105) – Einzug
  - `src/Controller/TenancyController.php::terminate()` (Z. 160), `src/Service/TenancyService.php::terminateImmediately()` (Z. 160) – Auszug
- **Gegenbeobachtung:** (1) Ein vorhandener Termin wird nie verschoben oder abgesagt: Kündigung und danach Aufhebung ergeben zwei Auszugstermine mit verschiedenen Daten (N-12). (2) Beim Auszug ohne vorherige Kündigung (`recordHandover()`) entsteht kein Termin. (3) Weil die Aufhebung den Zustand nicht prüft (REGEL-24), bekommt auch ein Entwurf einen Auszugstermin. (4) Der Ersatz »heute + 14 Tage« wird praktisch nie erreicht, weil Mietbeginn immer und Mietende bei Kündigung/Aufhebung immer gesetzt ist *(Annahme nach Lesen des Codes)*. (5) Fällt das Mietende auf ein Wochenende, liegt der Termin trotzdem dort.
- **Status:** widersprüchlich
- **Entscheidung:** offen – Vorschlag: Termin reagiert auf Ereignisse; ändert sich das Mietende erneut, wird der vorhandene Auszugstermin verschoben statt ein zweiter angelegt.
- **Offene Frage:** Gilt 10:00 Uhr fest, oder plant die Sachbearbeitung den Übergabetermin selbst?

---

## REGEL-39

- **Regel:** Ein Termin hat eine Art, einen Titel und einen Beginn und bezieht sich auf den gesamten Bestand oder auf genau ein Objekt, Gebäude, eine Mieteinheit, ein Mietverhältnis, eine Meldung oder eine Aufgabe.
- **Bereich:** Termine (Meldungen/Aufgaben)
- **Anwendungsfall:** AF-25 Termin planen *(Vorschlag)*
- **Vorbedingung:** Titel nicht leer, Beginn gesetzt; die Art ist eine der neun Terminarten.
- **Nachbedingung:** Ein neuer Termin beginnt standardmäßig morgen um 09:00 Uhr.
- **Invariante:** Ist ein Ende gesetzt, liegt es nicht vor dem Beginn. Der Bezug verweist auf etwas, das existiert. *(beides Annahme – im Code nicht geprüft)*
- **Betroffene Objekte:** Termin; das Bezugsobjekt (nur über die Nummer)
- **Aggregat:** Termin
- **Fundstellen:**
  - `src/Entity/Appointment.php` (Z. 19–39) – `TYPES`, `REF_TYPES`; Titel `@Assert\NotBlank` (Z. 49–50)
  - `src/Form/AppointmentType.php` (Z. 20–26) – Ende optional, »ID des Bezugs« als freie Zahl
  - `src/Controller/AppointmentController.php::new()` (Z. 36–41) – Beginn »tomorrow 09:00«, Bezug aus der Adresse übernommen
- **Gegenbeobachtung:** Weder das Ende noch der Bezug werden geprüft: Das Ende kann vor dem Beginn liegen, die ID kann auf nichts zeigen oder bei »gesamter Bestand« trotzdem gesetzt sein (S-9). Der Bezug ist eine technische ID, keine fachliche Nummer.
- **Status:** zu klären
- **Entscheidung:** offen – Vorschlag: typisierter Bezug über die fachliche Nummer (ADR-010), Ende ≥ Beginn als Invariante des Wertobjekts Zeitraum (wie REGEL-16).
- **Offene Frage:** Wird ein Termin abgesagt oder durchgeführt (Zustand), oder ist er nur ein Kalendereintrag?
