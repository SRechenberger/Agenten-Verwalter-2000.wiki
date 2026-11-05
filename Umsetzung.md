*Werkzeuge für Agenten · v0.52.0*

Der Verwalter führt einen freigegebenen Plan selbst aus: Phasen mit Stationen wie Test, Umsetzung und Review. Jede Station ist eine frische Session; die nächste startet erst, wenn die vorige sich fertig gemeldet hat.

**Agent ruft auf** · **Skill anpassen** · `Claude · LM Studio · Autark` · `ADR 048`

## Ablauf

1. **Anlegen** — Nach der Freigabe ruft die Planungs-Session `implementation_create`. Die Umsetzung steht als Zeile unter dem Vorhaben.
2. **Starten** — Die erste Station steht bereit (▶). Wann es losgeht, entscheidet der Nutzer (seit v0.54.0).
3. **Station** — Frische Session „Phase &lt;key&gt; · &lt;Stufe&gt;“ mit dem Modell der Station und fester erster Nachricht.
4. **Melden** — Die Station ruft `implementation_complete_station` mit einer Zeile Ergebnis.
5. **Weiter** — Nach 10 s Countdown startet die nächste Station, solange die Automatik an ist.

## Die fünf Werkzeuge

Alle wirken im Vorhaben der aufrufenden Session: auf die Umsetzung, zu der die Session als Station gehört, sonst auf die neueste des Vorhabens. Ohne Umsetzung antworten sie „In diesem Vorhaben gibt es keine Umsetzung.“ Keines hat einen Kasten; die Kontrolle liegt bei Automatik, ▶ und der Karte „Plan ändern?“.

### `mcp__verwalter__implementation_create`

*kein Kasten · Planungs-Session*

Legt nach der Freigabe eines Plans die Umsetzung an. Liefert den Lagebericht als Text und die ganze Ansicht als `structuredContent`. Je Vorhaben gibt es höchstens eine unfertige Umsetzung, sonst: „Im Vorhaben läuft schon die Umsetzung „&lt;Name&gt;“.“

| Parameter | Typ | Regel |
| --- | --- | --- |
| `name` | string, 1–80 | Pflicht. Meist der Plan-Titel |
| `source` | string, ≤ 300 | Woher der Plan stammt: Plan-Ordner relativ zum Repository oder Ticket-Schlüssel. Ist es ein Ordner mit `README.md`, liest der Lagebericht daraus die Zeile „Ziel“. |
| `phases` | PhaseInput[], ≥ 1 | Pflicht, in Plan-Reihenfolge |

#### PhaseInput

| Feld | Typ | Regel |
| --- | --- | --- |
| `key` | string, 1–12 | Pflicht, eindeutig, z. B. `"3"` oder `"3a"`. Der Verwalter nummeriert nie um. |
| `title` | string, 1–80 | Pflicht |
| `description` | string, ≤ 500 | erscheint als Zeile „Phase:“ in der ersten Nachricht jeder Station |
| `wave` | integer ≥ 1 | aufeinanderfolgende Phasen derselben Welle laufen parallel |
| `stations` | StationInput[], ≥ 1 | Pflicht; laufen innerhalb der Phase nacheinander |

#### StationInput

| Feld | Typ | Regel |
| --- | --- | --- |
| `stage` | string, 1–40 | Pflicht, z. B. Test, Umsetzung, Review. „Umsetzung“ und „Abschluss“ bestimmen Modell und Skill von Fix-Runden. |
| `model` | `fable` · `opusplan` · `opus` · `sonnet` · `haiku` | ohne Angabe das Modell, mit dem der Verwalter eine neue Session anlegt |
| `by` | `"agent"` · `"you"` | `"you"`: der Nutzer erledigt die Station selbst und hakt sie mit „Erledigt“ ab |
| `skill` | string, 1–40, ohne „/“ | steht als `/<skill>` allein in der ersten Zeile der ersten Nachricht |
| `brief` | string, ≤ 1000 | erscheint als Zeile „Auftrag:“ |

### `mcp__verwalter__implementation_get`

*kein Kasten · Nebenfrage erlaubt*

Eingabe `{}`. Liefert den [Lagebericht](#lagebericht): Stand, was läuft, was fertig ist, was offen ist; dazu die Ansicht als `structuredContent`.

### `mcp__verwalter__implementation_set_phases`

*Karte „Plan ändern?“*

Schlägt die vollständige Liste der kommenden Phasen vor, also aller Phasen ohne gestartete Station. Vor dem ersten Start gilt sie sofort („Übernommen.“). Danach erscheint die Karte „Plan ändern?“ mit neu, vorgezogen und entfallen, und erst „Übernehmen“ ändert die Linie. Ein zweiter Vorschlag ersetzt einen offenen.

```
Eingabe:  {"phases": [PhaseInput, …]}
Ergebnis: "Vorgeschlagen: neu …, vorgezogen …, entfallen …; wartet auf Übernehmen."
Fehler:   "Phase <key> hat schon begonnen."   (die Liste enthält eine begonnene Phase)
```

### `mcp__verwalter__implementation_describe_phase`

*kein Kasten*

Ändert Titel und/oder Beschreibung einer Phase, auch einer fertigen.

```
Eingabe:  {"key": "3", "title": "…", "description": "…"}   (title 1–80, description ≤ 500, beide optional)
Ergebnis: "Phase 3 beschrieben."
```

### `mcp__verwalter__implementation_complete_station`

*startet die nächste Station*

Meldet die Station der aufrufenden Session fertig. Die Station findet der Verwalter über die Session, nie über ein Argument; aus einer anderen Session kommt „Diese Session ist keine Station.“

| Parameter | Typ | Regel |
| --- | --- | --- |
| `result` | string, 1–200 | Pflicht, eine Zeile. Erscheint bei allen späteren Stationen unter „Vorgänger:“. |
| `fix_needed` | boolean | bei einem Review mit Befund; hängt eine [Fix-Runde](#fix-runden) an |

Ergebnis ist ein Satz, der sagt, was als Nächstes startet oder dass die Umsetzung auf den Benutzer wartet.

## Die erste Nachricht einer Station

Der Verwalter setzt sie aus der Umsetzung zusammen. Zeilen in eckigen Klammern fehlen, wenn der Wert leer ist:

```
[/<skill>]
Station: Phase <key> „<Titel>“ · <Stufe>
Umsetzung: <Name>[ — Quelle: <source>]
[Phase: <description>]
[Auftrag: <brief>]
[Vorgänger:
- Phase <key> · <Stufe> (#<n>): <Ergebnis>]

Melde diese Station mit dem Werkzeug implementation_complete_station fertig, mit einer Zeile
Ergebnis. Endet deine Antwort ohne diese Meldung, wartet die Umsetzung auf den Benutzer. Gib keine
Einstiegszeile aus.
```

Die Session heißt „Phase &lt;key&gt; · &lt;Stufe&gt;“ und läuft mit dem Modell der Station. „Vorgänger“ listet alle fertigen Stationen der Umsetzung in Plan-Reihenfolge, nicht nur die direkt davor.

> **Für Skills:** Ein Skill erkennt seinen Start als Station an der Zeile `Station:`. Plan und Phase stehen in der Nachricht, eine Plan-Auswahl entfällt. Ob Claude Code die Zeilen nach `/<skill>` als Argument des Skills oder als Folgetext übergibt, ist im Projekt nicht gemessen; der Skill sucht sie deshalb in beidem.

## Regeln, auf die sich Stationen verlassen

- **Fertig heißt gemeldet.** Endet eine Antwort ohne Fertigmeldung, steht die Station auf „wartet auf dich“, und nichts startet. Eine spätere Meldung aus derselben Session setzt die Kette fort.
- **Nur die Fertigmeldung startet die nächste Station.** `verwalter_open_session` aus einer Station legt eine gewöhnliche Session an, die nicht zur Umsetzung gehört. Eine „Weiter:“-Zeile ist nur Text.
- **Hintergrund-Befehle:** Ist die Antwort fertig, aber ein Befehl läuft noch im Hintergrund, etwa ein Testlauf, steht die Station auf „wartet auf Skript“ statt „wartet auf dich“ (seit v0.54.0).
- **Fehler halten die Kette an.** Steht die Session einer Station auf Fehler oder abgebrochen, startet nichts von selbst, und der Verwalter startet die Station nicht neu.
- **Rückfragen an den Nutzer** (AskUserQuestion) zeigt die Karte als „fragt dich“ mit dem Text der ersten Frage. Beantwortet wird bisher im Chat der Station.
- **Neustart der App:** Eine Station startet danach nicht von selbst, außer ihr wartet eine Nachricht aus den Session-Werkzeugen.

## Fix-Runden

- `fix_needed: true` hängt hinter der meldenden Station zwei Stationen in dieselbe Phase: „Fix-Runde“ mit dem Auftrag „Behebe die Befunde der vorigen Review-Station (siehe Vorgänger).“ und eine Wiederholung der meldenden Station mit deren Stufe, Auftrag, Modell und Skill.
- Modell und Skill der Fix-Runde stammen von der letzten Station mit Stufe „Umsetzung“ in der Phase, sonst von der letzten mit Stufe „Abschluss“, sonst `sonnet` mit Skill `implement`. Nie von einer Review-Stufe (seit v0.57.0; vorher bekam eine Fix-Runde nach dem Gesamt-Review dessen Modell und Skill).
- Höchstens zwei Fix-Runden je Phase. Die dritte Meldung mit `fix_needed` gilt als fertig, und der Agent bekommt den Hinweis „Zwei Fix-Runden sind durch; frag den Benutzer (🔴).“

> **Für Skills:** Die Stufennamen sind nicht frei. Wer Bau-Stationen anders nennt als „Umsetzung“, bekommt Fix-Runden auf `sonnet` mit dem Skill `implement`. Gibt es keinen Skill dieses Namens, beginnt die Fix-Runde mit einem Aufruf, den Claude Code nicht kennt.

## Wellen und Reihenfolge

- Phasen laufen in der Reihenfolge des Aufrufs. Aufeinanderfolgende Phasen mit derselben `wave` bilden eine Gruppe und laufen parallel; eine Phase ohne `wave` ist eine eigene Gruppe.
- Eine Station darf starten, wenn alle Stationen aller vorigen Gruppen und alle vorigen Stationen ihrer Phase fertig sind.
- Parallele Stationen teilen den Workspace. Wer wohin schreibt, regelt der Skill. Upstream: Jede Spur schreibt nur ihre Phasen-Datei; `STATE.md` und Commits schreibt die erste Station nach dem Zusammenlauf.

## Plan ändern

- `implementation_set_phases` bekommt immer die vollständige Liste der kommenden Phasen, nicht nur die Änderung. Fehlt eine kommende Phase, gilt sie als entfallen.
- Die Freigabe holt der Verwalter über die Karte „Plan ändern?“. Ein 🔴 im Chat ist dafür nicht nötig.
- Neue Phasen tragen die Marke „neu“, vorgezogene „vorgezogen“, bis ihre erste Station startet; auf der Linie steht „Plan geändert“.
- Reihenfolge nach Upstream: erst `implementation_set_phases`, danach Plan-Dateien bzw. Tracker nachziehen.

## Bedienung in der App

- Die Umsetzung ist eine Zeile unter ihrem Vorhaben, mit Fortschritt („6/16“) und dem Symbol der dringendsten Station. Stationen haben keine eigene Session-Zeile; man öffnet sie über die Ansicht der Umsetzung.
- Ansicht: Zeitleiste links, Kartei rechts, Reiter „Ablauf“ und „Changes“. Die Pfeiltasten blättern.
- Automatik an oder aus, „Anhalten nach dieser Session“, ▶ startet sofort, Countdown abbrechen, „Erledigt“ für Stationen des Nutzers.
- „Neue Rückfrage“ legt eine normale Session an, deren Entwurf den Lagebericht als Anhang `lagebericht-<HHMM>.md` trägt. Ändert sich der Stand bis zum Senden, hängt der Verwalter den neuen Bericht an. Eine Rückfrage liest, erklärt und plant um, sie ändert keinen Code.
- Umbenennen per Doppelklick, F2 oder Kontextmenü (v0.54.0). Terminal-Knopf in der Kopfzeile (v0.57.0). Die Changes-Kachel einer Station zeigt nur deren Session (v0.57.0).

## Lagebericht

Ein Text, gleich für Agent und Oberfläche. Zeilen in eckigen Klammern erscheinen nur, wenn sie zutreffen:

```
Lage: Umsetzung <Name> — Stand <HH:MM>
[Diese Session ist eine Rückfrage: lesen, erklären, umplanen; keinen Code ändern.]
[Quelle: <source>]
[Ziel: <erste Zeile der README im Plan-Ordner>]
Stand: Phase <k> von <n> · <fertig> von <gesamt> Sessions fertig
Jetzt:
  Phase 3 · Umsetzung (#12) läuft
  Phase 4 · Test (#13) fragt dich:
    <Text der ersten offenen Frage>
Fertig:
  Phase 1 · Umsetzung #9 — <Ergebnis>
Offen: Phase 4 Review · Phase 5–7 · Abschluss
Plan-Änderungen: keine
[Geänderte Dateien: <Zahl>]
```

Leere Abschnitte lauten „Jetzt: nichts läuft“, „Fertig: noch nichts“, „Offen: nichts“.

## Vorlage: Stationen je Einstufung

So hat Upstream (Aalphones) seine Planungs-Skills auf die Umsetzung umgestellt, beschrieben in Phase 7 des Plans „Umsetzung“. Als Vorlage für eigene Skills:

| Einstufung der Phase | Stationen | Modell |
| --- | --- | --- |
| mechanisch | Umsetzung | `sonnet` |
| standard | Test · Umsetzung · Review | `sonnet` |
| heikel | Test · Umsetzung · Review | `opus` |
| letzte Phase „Abschluss“ | Gesamt-Review (Skill `review`) · Merge (`by: "you"`) | `fable` |
| privates Profil | je Phase nur Umsetzung; am Ende Abnahme (`by: "you"`) | `sonnet`, heikel `opusplan` |

Alle Bau-Stationen tragen `skill: "implement"` und einen `brief` aus Rolle und Phase, etwa „Tester für Phase 3: AK-Tests schreiben, rot belegen“. Die Planungs-Session endet mit „Umsetzung angelegt: &lt;n&gt; Phasen, &lt;m&gt; Stationen“ statt mit einer Startzeile. Die Review-Station meldet grün erst nach dem Commit, bei Mängeln mit `fix_needed`, und nach zwei Fix-Runden gar nicht mehr, sondern mit 🔴 an den Nutzer.

## Ausblick

Geplant, im Fork noch nicht begonnen (Plan „Rückfrage auf der Karte“, ADR 058 reserviert): Rückfragen und Rechte-Abfragen einer Station direkt auf ihrer Karte beantworten, mit demselben Kasten wie im Chat.
