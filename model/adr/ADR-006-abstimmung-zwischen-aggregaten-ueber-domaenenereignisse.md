# ADR-006 · Abstimmung zwischen Aggregaten über Domänenereignisse

| Feld | Wert |
|---|---|
| Status | vorgeschlagen (von der Gruppe zu bestätigen) |
| Datum | 2026-12-12 |
| Betrifft | Vermietung ↔ Bestand ↔ Vorgänge ↔ Abrechnung |

## Kontext

Im Altsystem setzt die Vermietung an sechs Stellen direkt den Zustand der Mieteinheit; Aktivierung erzeugt direkt Termine
und Sollstellungen (`model/kontexte.md`, Beobachtungen; REGEL-19, REGEL-20). Die Gruppe hat entschieden, Mieteinheit und
Mietverhältnis als getrennte Aggregate zu führen (E-17).

## Entscheidung

- Aggregate veröffentlichen **Domänenereignisse** (z. B. `MietverhaeltnisAngelegt`, `…Aktiviert`, `…Gekuendigt`,
  `…Aufgehoben`, `…Beendet`, `InteressentZugesagt`, `MeldungErfasst`).
- Andere Kontexte reagieren darauf:
  - **Bestand**: Mieteinheit wird reserviert / vermietet / gekündigt / frei / Renovierung (REGEL-19).
  - **Vorgänge**: Übergabetermin anlegen bzw. verschieben (LF-48, behebt N-12).
  - **Abrechnung** (später): Sollstellungen erzeugen.
- Technik: Spring `ApplicationEventPublisher`, Verarbeitung mit `@TransactionalEventListener(AFTER_COMMIT)`;
  die Ereignisklassen liegen im `kern` des auslösenden Kontexts und sind reine Java-Records.
- Die Zustände reserviert/vermietet/gekündigt der Mieteinheit sind **nicht** mehr von Hand setzbar; von Hand bleiben nur
  »sperren / entsperren« und »Renovierung beginnen / beenden«.

## Betrachtete Alternativen

- **Mieteinheit im Aggregat Mietverhältnis** (verworfen, E-17): Aggregat würde bei jeder Renovierung berührt.
- **Anwendungsservice ändert beide Aggregate in einer Transaktion**: einfacher, aber koppelt die Kontexte; als Rückfallebene
  zulässig, wenn die Ereignisverarbeitung im Semester zu aufwendig wird (dann in `progress.md` vermerken).
- **Message Broker (Kafka, RabbitMQ)** (verworfen): unnötig in einem Monolithen.

## Konsequenzen

- Kurzes Zeitfenster, in dem Mietverhältnis und Einheit nicht übereinstimmen (von der Gruppe als unkritisch bewertet, E-17).
- Ereignisse fehlen bei Absturz zwischen Commit und Listener; für das Projekt akzeptiert. Robustere Lösung (Outbox) als offene Option.

## Prüfung

- Integrationstest: Kündigen → Einheit hat danach den Zustand »gekündigt«, genau ein Auszugstermin existiert.

## Quellen

`model/kontexte.md`, `model/verhalten.md` Abschnitt 4 und 5, `model/log.md` E-17, REGEL-19/20.
