# ADR-006 · Abstimmung zwischen Aggregaten: Transaktionen und Domänenereignisse

| Feld | Wert |
|---|---|
| Status | angenommen (Gruppenentscheidung) |
| Datum | 2026-12-14 |
| Betrifft | Vermietung ↔ Bestand ↔ Vorgänge ↔ Abrechnung |

## Kontext

Im Altsystem setzt die Vermietung an sechs Stellen direkt den Zustand der Mieteinheit; Aktivierung erzeugt direkt Termine
und Sollstellungen (`model/kontexte.md`, Beobachtungen; REGEL-19, REGEL-20). Die Gruppe hat entschieden, Mieteinheit und
Mietverhältnis als getrennte Aggregate zu führen (E-17). Manche Änderungen müssen dennoch unmittelbar und atomar
zusammenwirken; optionale Folgearbeiten können nach dem fachlichen Vorgang stattfinden.

## Entscheidung

- Für Änderungen, die sofort und **gemeinsam oder gar nicht** erfolgen müssen, koordiniert ein Anwendungsservice über
  Anwendungsservice-Schnittstellen die betroffenen Aggregate innerhalb **derselben Datenbanktransaktion** (ADR-004/005).
  Beispiel: Mietverhältnis kündigen und Zustand der zugehörigen Mieteinheit ändern.
- Domänenereignisse dienen der **nachgelagerten Folgearbeit**, die nicht Teil dieser atomaren Änderung sein muss, etwa
  einen Termin anzulegen oder eine Benachrichtigung zu versenden. Ereignisklassen liegen im `kern` des auslösenden
  Kontexts und sind reine Java-Records.
- Ein In-Process-Spring-Event kann bei einem Prozessabbruch verloren gehen. Für Ereignisse, die zuverlässig verarbeitet
  werden müssen, wird ein **Transactional Outbox** eingesetzt: Ereignis und fachliche Änderung werden gemeinsam
  gespeichert; die Verarbeitung kann anschließend wiederholt werden.
- Die Ereignisverarbeitung nutzt Spring `ApplicationEventPublisher` und `@TransactionalEventListener(AFTER_COMMIT)` nur
  für Folgearbeiten, für die kein dauerhafter Zustellnachweis erforderlich ist.
- Typische Folgearbeiten: **Vorgänge** legt einen Übergabetermin an bzw. verschiebt ihn (LF-48, behebt N-12);
  **Abrechnung** kann später Sollstellungen erzeugen; Benachrichtigungen werden versandt.
- Die Zustände reserviert/vermietet/gekündigt der Mieteinheit sind **nicht** mehr von Hand setzbar; von Hand bleiben nur
  »sperren / entsperren« und »Renovierung beginnen / beenden«.

## Betrachtete Alternativen

- **Mieteinheit im Aggregat Mietverhältnis** (verworfen, E-17): Aggregat würde bei jeder Renovierung berührt.
- **Alle Änderungen asynchron über Ereignisse koordinieren** (verworfen): notwendige Sofortänderungen wären weder atomar
  noch vor Verlust durch Prozessabbruch geschützt.
- **Message Broker (Kafka, RabbitMQ)** (verworfen): unnötig in einem Monolithen.

## Konsequenzen

- Unmittelbar gekoppelte Änderungen bleiben konsistent, da sie in einer Transaktion gespeichert werden.
- Nachgelagerte Folgearbeiten können später abgeschlossen werden. Für verlustkritische Ereignisse ist die Outbox nötig;
  In-Process-Events allein bieten keine dauerhafte Zustellgarantie.

## Prüfung

- Integrationstest: Kündigen ändert Mietverhältnis und Mieteinheit atomar; ein Fehler beim Speichern rollt beide Änderungen zurück.
- Folgearbeiten und Outbox-Verarbeitung werden auf zuverlässige Wiederholung geprüft, sofern sie als verlustkritisch festgelegt sind.

## Quellen

`model/kontexte.md`, `model/verhalten.md` Abschnitt 4 und 5, `model/log.md` E-17, REGEL-19/20.
