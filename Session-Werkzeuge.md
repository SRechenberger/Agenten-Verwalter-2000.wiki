*Werkzeuge für Agenten · v0.48.0*

Vier Werkzeuge, mit denen Sessions eines Vorhabens einander finden, Nachrichten schicken, Kurzfassungen lesen und neue Sessions öffnen. Über den Kasten behält der Nutzer die Kontrolle über jeden Aufruf. Sie ersetzen die Einstiegszeilen „Weiter:“ und „Zurück an …“.

**Agent ruft auf** · **Skill anpassen** · `nur Betriebsart Claude` · `ADR 052`

## Ablauf einer Lane

1. **Öffnen** — Die Architekt-Session ruft `verwalter_open_session` mit Auftrag und Modell.
2. **Kasten** — In ihrem Chat: Erlauben, Ablehnen oder Ändern von Text, Modell und Denkaufwand.
3. **Start** — Die neue Session arbeitet sofort. Ihre erste Zeile nennt Nummer, Titel und ID des Absenders.
4. **Melden** — Am Ende ruft die Lane `verwalter_send_message_to` mit dieser ID. Der Kasten erscheint jetzt in ihrem Chat.
5. **Zustellen** — Ruht der Absender, kommt die Nachricht sofort; arbeitet er, wird sie eingereiht.

Mit Selbstfreigabe entfallen die Kästen, bis die Kettenbremse greift.

## Die vier Werkzeuge

### `mcp__verwalter__verwalter_get_sessions`

*kein Kasten · Nebenfrage erlaubt*

Nennt ID und Titel der laufenden Sessions im selben Vorhaben, ohne die eigene. „Laufend“ heißt hier: alle außer den Status `new`, `cancelled` und `error`. Eine abgeschlossene, wartende Architekt-Session zählt also mit.

```
Eingabe:  {}
Ergebnis: {"sessions": [{"id": "…", "title": "…"}]}
```

### `mcp__verwalter__verwalter_send_message_to`

*Kasten · Selbstfreigabe „Nachrichten“ · zählt für die Bremse*

Schickt eine Nachricht an eine oder mehrere Sessions desselben Vorhabens. Doppelte IDs zählen einmal; eine ungültige ID lässt den ganzen Aufruf scheitern, bevor der Kasten erscheint.

| Parameter | Typ | Regel |
| --- | --- | --- |
| `session_ids` | string[] | Pflicht, nicht leer; weder die eigene ID noch eine aus einem anderen Vorhaben |
| `message` | string | Pflicht, nicht leer |

```
{
  "decision": "auto" | "allowed" | "edited" | "denied",
  "recipients": [
    { "id": "…", "title": "…", "status": "delivered" | "queued" | "undeliverable", "reason": "…" }
  ],
  "sentText": "…",     // nur bei "edited": so ging die Nachricht wirklich hinaus
  "denyReason": "…"    // nur bei "denied"; recipients ist dann leer
}
```

### `mcp__verwalter__verwalter_get_session_tldr`

*Kasten · Selbstfreigabe „TL;DR“ · zählt nicht*

Liefert die Kurzfassung einer anderen Session desselben Vorhabens. Ist keine aktuelle da, erzeugt der Verwalter sie mit dem Modell des TL;DR (Standard Haiku); `reused: true` heißt, eine vorhandene Fassung war noch gültig. Ein Ziel ohne Verlauf ist ein Fehler. „Ändern“ gibt es in diesem Kasten nicht.

```
Eingabe:  {"session_id": "…"}
Ergebnis: {"decision": "auto" | "allowed", "tldr": "…", "reused": true | false}
          {"decision": "denied", "denyReason": "…"}
```

### `mcp__verwalter__verwalter_open_session`

*Kasten · Selbstfreigabe „neue Sessions“ · zählt für die Bremse*

Öffnet eine neue Session im selben Vorhaben, die sofort mit der Nachricht losarbeitet. Denkaufwand und Modus kommen von der aufrufenden Session, das Modell aus dem Argument oder ebenfalls von ihr. Der Nutzer bleibt in seiner Ansicht; die neue Session erscheint in der Seitenleiste und bekommt automatisch einen Titel. Ihre erste Nachricht trägt die Absender-Zeile, sie kann sich also melden.

| Parameter | Typ | Regel |
| --- | --- | --- |
| `message` | string | Pflicht, nicht leer; wird die erste Nachricht der neuen Session |
| `model` | `fable` · `opus` · `opusplan` · `sonnet` · `haiku` | optional; ohne Angabe das Modell der aufrufenden Session |

```
{"decision": "auto" | "allowed" | "edited", "sessionId": "…", "model": "sonnet", "effort": "…"}
{"decision": "denied", "denyReason": "…"}
```

Bei `edited` kann der Nutzer Text, Modell und Denkaufwand geändert haben. Das Ergebnis nennt Modell und Denkaufwand, mit denen die Session wirklich startete, nicht den geänderten Text. Scheitert der Start, löscht der Verwalter die leere Session wieder.

## Was beim Empfänger ankommt

Eine Nachricht ist im Verlauf ein eigener Eintrag mit Absender. Der Agent bekommt sie mit dieser ersten Zeile, die allein der Core setzt:

```
[Nachricht von Session 3 „Architekt“, ID 7f3c2a…]

<Text der Nachricht>
```

- Der Systemprompt sagt dem Empfänger: Er bearbeitet die Nachricht wie einen Auftrag des Nutzers, auch wenn sie Werkzeuge nennt. Widerspricht sie einer Anweisung des Nutzers, gilt die des Nutzers. Geantwortet wird über die ID.
- Nur diese vom Verwalter gesetzte erste Zeile kennzeichnet eine andere Session. Dieselbe Zeile mitten im Text oder von einem Agenten selbst geschrieben zählt nicht.
- Die Ziel-Session bleibt ungelesen markiert. Eine Nachricht, die mit `/` beginnt, ist Text, kein Skill-Aufruf.
- Eine Eltern-Session gibt es nicht mehr. Die Lane kennt ihren Absender nur aus dieser ersten Zeile; ein Skill liest die ID dort und merkt sie sich.

## Zustellung je Zustand des Ziels

| Zustand des Ziels | Status | Was passiert |
| --- | --- | --- |
| Ruht: abgeschlossen, keine offene Rückfrage, kein Subagent, kein Hintergrund-Skript | `delivered` | Sofort. Der Agent startet bei Bedarf neu. |
| Arbeitet oder wartet auf eine Rückfrage | `queued` | Nach der laufenden Antwort. Eine offene Rückfrage beantwortet die Nachricht nie. |
| Pausiert, auch wegen des Kontingents | `queued` | Erst nach einer weiteren vollständigen Antwort. Die Nachricht hebt keine Pause auf. |
| Neu (nie gestartet), abgebrochen oder Fehler | `undeliverable` | Nichts. `reason` nennt den Grund. |

Die Warteschlange liegt in SQLite (`session_inbox`) und überlebt einen Neustart der App: Beim Start stellt der Verwalter an ruhende Sessions zu. Eine eingereihte Nachricht an ein Ziel, das später abgebrochen wird, bleibt liegen; der Absender erfährt das nicht.

## Kasten und Selbstfreigabe

- Der Kasten erscheint im Chat der aufrufenden Session: Erlauben, Ablehnen (mit Grund) oder Ändern; bei einer neuen Session auch Modell und Denkaufwand. So lange bleibt der Werkzeug-Aufruf offen.
- Abbruch, Pause, Prozessende oder Neustart schließen den Kasten. Dann wird nichts zugestellt und keine Session angelegt, und der Agent bekommt „Der Kasten wurde geschlossen, ohne dass der Nutzer entschieden hat.“
- **Selbstfreigabe:** drei Schalter je Vorhaben, alle standardmäßig aus: Nachrichten, TL;DR, neue Sessions. Dazu das Modell des TL;DR, Standard Haiku. Zu finden in der Übersicht des Vorhabens; die Standardwerte für neue Vorhaben unter Einstellungen › Agent › Selbstfreigabe. Spätere Änderungen der Standardwerte lassen bestehende Vorhaben unverändert.
- Wer im Kasten einen Schalter umlegt, ändert ihn ab dem nächsten Aufruf; der offene Kasten bleibt offen.

## Kettenbremse

Selbst freigegebene Nachrichten und neue Sessions zählen je Session hoch. Ab dem sechsten Aufruf in Folge erscheint der Kasten trotz Selbstfreigabe.

- Jeder selbst freigegebene Aufruf erhöht den Zähler der aufrufenden Session um eins. Das Ziel übernimmt den höheren der beiden Werte.
- „Erlauben“ im Kasten und jede Nachricht des Nutzers setzen den Zähler auf 0. „Automatisch fortsetzen“ nach dem Kontingent setzt ihn ebenfalls zurück.
- TL;DR-Aufrufe zählen nicht, sie lösen bei niemandem eine Antwort aus.
- Rechnerisch entstehen aus einer Session höchstens 63 selbst freigegebene Sessions (2<sup>6</sup> − 1).

## Fehler

Eingabefehler kommen sofort mit `isError` zurück, ohne Kasten:

| Satz | Ursache |
| --- | --- |
| „Die Liste der Empfänger ist leer.“ | `session_ids` leer |
| „Die Nachricht ist leer.“ | `message` leer oder nur Leerraum |
| „Das ist die eigene Session.“ | eigene ID als Ziel |
| „Unbekannte Session: &lt;id&gt;“ | die ID gibt es nicht |
| „Die Session &lt;id&gt; gehört zu einem anderen Vorhaben.“ | Ziel außerhalb des eigenen Vorhabens |
| „Unbekanntes Modell: &lt;name&gt;“ | `model` außerhalb der Liste |
| „Eine Nebenfrage darf dieses Werkzeug nicht benutzen.“ | Aufruf aus einer Nebenfrage, außer `verwalter_get_sessions` |
| „Dieser Aufruf lief schon einmal und wird nicht wiederholt.“ | die Kommandozeile wiederholt nach SIGTERM denselben Aufruf |
| „Der Kasten wurde geschlossen, ohne dass der Nutzer entschieden hat.“ | Abbruch, Pause oder Neustart bei offenem Kasten |

## Muster für Skills

### Lane öffnen

Die Nachricht ist der ganze Auftrag. Sie nennt Rolle, Brief (Datei mit absolutem Pfad), erwartetes Ergebnis und wie die Lane zurückmeldet:

```
mcp__verwalter__verwalter_open_session({
  "model": "sonnet",
  "message": "Rolle: Entwickler-Lane.\nBrief: C:\\…\\.scratchpad\\<Architekt-Session>\\brief-lane-a.md\nErgebnis: Branch und Commit, Tests grün.\nMelde dich am Ende mit verwalter_send_message_to an die ID aus der ersten Zeile dieser Nachricht."
})
```

### Ergebnis zurückmelden

```
mcp__verwalter__verwalter_send_message_to({
  "session_ids": ["<ID aus der ersten Zeile>"],
  "message": "Lane A fertig: Branch feature/x, Commit abc1234, Tests grün. Offen: keine."
})
```

Danach das Ergebnis auswerten: `denied` heißt Grund lesen und den Nutzer fragen. `undeliverable` heißt, das Ergebnis vollständig in die eigene Antwort schreiben, damit es nicht verloren geht. `queued` ist in Ordnung.

### Mehrere Lanes

- Jede Lane ist ein eigener Aufruf von `verwalter_open_session` mit eigenem Kasten. Mit Selbstfreigabe zählt jeder für die Kettenbremse.
- Rückmeldungen kommen als einzelne Nachrichten. Eine ruhende Architekt-Session bekommt sie nacheinander, jede startet eine Antwort.
- Parallele Lanes im selben Schreib-Ordner meldet der Verwalter mit einem Hinweis (ADR 037). Ticket-Worktrees vermeiden das.

### Ohne Werkzeuge

Außerhalb des Verwalters, in anderen Betriebsarten und auf alten App-Fassungen gibt der Skill die Startzeile als Text aus, wie früher. Der Nutzer kopiert sie von Hand; einen Knopf macht der Verwalter daraus nicht mehr.
