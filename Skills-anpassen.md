*Für Skill-Autoren*

Was aus den neuen Funktionen in Skills gehört: welche Arten von Skills betroffen sind, eine Prüfliste, Bausteine zum Einfügen und die Fallen, die man erst im Verwalter bemerkt.

**Skill anpassen**

## Welche Skills betroffen sind

Die Änderungen seit v0.46.0 treffen Skills, die Arbeit an andere Sessions geben, Pläne in Phasen umsetzen oder sich auf Textzeilen verlassen, die der Verwalter früher erkannt hat.

| Art von Skill | Bis v0.49.0 | Jetzt |
| --- | --- | --- |
| Orchestrator, der Arbeit an andere Sessions gibt | Schreibt einen Brief und eine Startzeile „Weiter: …“; der Nutzer startet die Session per Knopf. | Öffnet die Session selbst mit `verwalter_open_session`. Der Nutzer entscheidet im Kasten oder per Selbstfreigabe. |
| Lane, Worker oder Reviewer in einer eigenen Session | Endet mit „Zurück an &lt;Name&gt;: …“; der Verwalter setzt den Text in den Entwurf der Eltern-Session. | Meldet mit `verwalter_send_message_to` an die ID aus der ersten Zeile. Eine Eltern-Session gibt es nicht mehr. |
| Review-Runden und Nachfragen an eine laufende Lane | Der Nutzer kopiert den Text in die Lane. | `verwalter_send_message_to` an die `sessionId` der Lane; eingereiht, solange sie arbeitet. |
| Planung, die Phasen vorbereitet | Endet mit einer Startzeile für Phase 1. | Legt nach der Freigabe eine Umsetzung an (`implementation_create`) und endet ohne Startzeile. |
| Umsetzung einer Phase | Endet mit „Weiter: …“ für die nächste Phase, oft mit Modell. | Meldet die Station mit `implementation_complete_station`; die nächste startet der Verwalter. |
| Retrospektive | Sucht ihre Eingabe selbst zusammen. | Der Knopf „Retro“ liefert `befunde.md` mit Hook-Sperren, Skills und „Regel hat gewirkt“ an `/session-review vorhaben <Ordner>`. |
| Skills, die Subagenten über mehrere Runden führen | Setzen einen Subagenten mit `SendMessage` fort. | `SendMessage` ist im Verwalter gesperrt; jede Runde startet den Subagenten frisch. |

Betroffene Stellen findet eine Suche über die eigenen Skills und Befehle, dazu die Ordner eigener Plugins:

```
grep -rnE "Weiter:|Zurück an|Automatisch weiter|Eltern-Session|In neuer Session weiter|SendMessage|ListAgents" ~/.claude/skills ~/.claude/commands
```

## Prüfliste

| Regel | Warum | Seit |
| --- | --- | --- |
| Den Verwalter am Werkzeug erkennen: `ToolSearch` mit `select:mcp__verwalter__…`; ohne Schema gilt der Rückfall auf Text. | Die Werkzeuge sind aufgeschoben geladen und fehlen im Terminal, in Codex und in anderen Betriebsarten. | v0.48.0 |
| Lanes mit `verwalter_open_session` starten, nicht mit „Weiter:“. | Die Zeile ist nur noch Text. | v0.50.0 |
| Ergebnisse mit `verwalter_send_message_to` an die Absender-ID melden, nicht mit „Zurück an …“. | Eine Eltern-Session gibt es nicht mehr. | v0.50.0 |
| Die Absender-ID aus der ersten Zeile lesen und merken. | Sie ist die einzige Quelle. | v0.48.0 |
| Das Ergebnis jedes Aufrufs auswerten: `denied`, `edited`, `queued`, `undeliverable`. | Der Nutzer kann ablehnen und ändern; Ziele können unerreichbar sein. | v0.48.0 |
| Keine Subagenten über mehrere Runden führen wollen. | `SendMessage` ist gesperrt. | v0.48.0 |
| Mehrphasige Pläne als Umsetzung anlegen und die Bau-Stufe genau „Umsetzung“ nennen. | Der Verwalter startet die Stationen; Fix-Runden suchen diesen Namen. | v0.52.0 |
| Als Station mit `implementation_complete_station` enden; bei 🔴 nicht melden; keine Einstiegszeile; die nächste Station nicht selbst öffnen. | Fertig heißt gemeldet. | v0.52.0 |
| Plan-Änderungen mit `implementation_set_phases` und der vollständigen Liste der kommenden Phasen. | Die Karte „Plan ändern?“ holt die Freigabe. | v0.52.0 |
| Den Arbeitsstand laufend in Dateien halten. | Das Fortsetzen nach dem Kontingent und die Übergabe bei kaltem Cache tragen keine Werkzeug-Ausgaben. | v0.49.0, v0.54.0 |
| Arbeitsdateien in den Scratchpad, Ansehbares als Artefakt mit `artifact_show`. | Vorgabe des Systemprompts; der Nutzer sieht nur diese Orte. | Grundlage |
| Ein Retro-Skill versteht `vorhaben <Ordner>` und die Rubriken Hook-Sperren, Skills und „Regel hat gewirkt“. | Neue Felder der Retro. | v0.54.0 |

## Bausteine zum Einfügen

Auf Englisch, weil Skill-Texte meist englisch sind, und als Anweisungen formuliert. Werkzeugnamen und die Kopfzeile des Verwalters bleiben wörtlich, Platzhalter stehen in spitzen Klammern.

### Verwalter erkennen

```
**In the Agenten-Verwalter.** Before the first hand-off, load the Verwalter's tools with
ToolSearch, query `select:mcp__verwalter__verwalter_open_session,mcp__verwalter__verwalter_send_message_to,mcp__verwalter__verwalter_get_sessions`.
When their schemas come back, hand work to other sessions and report back only through these
tools. When they do not (terminal, Codex, another mode, an older Verwalter), write the start line
or the return line as text; the user copies it.
```

### Lane öffnen

```
**Open each lane yourself** with `verwalter_open_session`:
- `model`: the lane's model (`fable`, `opus`, `opusplan`, `sonnet`, `haiku`); omit it to keep
  this session's model.
- `message`: the whole assignment: role, brief file with its absolute path, the expected result,
  and "Report back with verwalter_send_message_to to the ID in the first line of this message."
Read the result before you go on. `allowed`, `edited` or `auto`: the lane runs; note its
`sessionId`. `denied`: the lane is not handed over; tell the user the reason from `denyReason`.
The user may change text, model and effort in the box; the result names the model and effort
the lane started with.
```

### Runden an eine Lane

```
**Send review rounds and failing checks to the lane yourself** with `verwalter_send_message_to`,
`session_ids: [<the lane's sessionId>]`. `queued` is fine: the lane gets the message after its
current answer. `undeliverable` (the lane was cancelled or failed): open a fresh lane that names
the report and the open findings.
```

### Lane: erkennen und zurückmelden

```
**You are a lane** when your first message starts with
`[Nachricht von Session <n> „<title>“, ID <uuid>]` and hands you an assignment. That ID is the
sender's session; keep it.
**Report back** at the end with `verwalter_send_message_to`: `session_ids: [<that ID>]`, and in
`message` the state, the result and the report path in a few lines. When the result is `denied`
or `undeliverable`, end your answer with the same text instead, so the user can pass it on.
```

### Planung: Umsetzung anlegen

```
**After the user approves the plan**, create the Umsetzung with `implementation_create`:
- `name`: the plan's title; `source`: the plan folder relative to the repository, or the ticket key.
- one entry in `phases` per plan phase, in plan order: `key` (the phase number, e.g. "3" or "3a"),
  `title`, a one- or two-sentence `description`, `wave` for phases that may run in parallel, and
  `stations`.
- per station: `stage` (`Test`, `Umsetzung`, `Review`; name build stations exactly `Umsetzung`),
  `model`, `skill` without "/", and a `brief` naming role and phase. A station the user handles
  gets `by: "you"`.
End the answer with "Umsetzung angelegt: <n> Phasen, <m> Stationen" and write no start line.
When the plan changes later, first call `implementation_set_phases` with the complete list of the
coming phases, then update the plan files.
```

Ein Aufruf mit zwei parallelen Phasen und einem Abschluss sieht so aus:

```
{
  "name": "CSV-Export überarbeiten",
  "source": "docs/planning/2026-11-06_csv-export",
  "phases": [
    { "key": "1", "title": "Parser", "wave": 1,
      "stations": [{ "stage": "Umsetzung", "model": "sonnet", "skill": "implement", "brief": "Entwickler für Phase 1" }] },
    { "key": "2", "title": "Oberfläche", "wave": 1,
      "stations": [{ "stage": "Umsetzung", "model": "sonnet", "skill": "implement", "brief": "Entwickler für Phase 2" }] },
    { "key": "3", "title": "Abschluss",
      "stations": [{ "stage": "Review", "model": "opus", "skill": "review", "brief": "Gesamt-Review aller Phasen" },
                   { "stage": "Merge", "by": "you" }] }
  ]
}
```

### Als Station einer Umsetzung

```
**You are a station** when your first message has a line
`Station: Phase <key> „<title>“ · <stage>`; plan and phase are in that message. Finish with
`implementation_complete_station`: one line of result, at most 200 characters; `fix_needed: true`
for a review with findings. On 🔴 do not report: the Umsetzung then waits for the user. Write no
start line and do not open the next station with `verwalter_open_session`.
```

### Retro-Skill: Vorhaben-Retro

```
**Vorhaben-Retro.** When invoked with `vorhaben <folder>` (the Verwalter's Retro button drafts
`/session-review vorhaben <folder>`), read `<folder>/befunde.md` and open `session-<N>.md` only
where a finding needs its context. Rate each session's corrections, failures, unbacked claims,
facts and open items. Treat `Hook-Sperren` and `Regel hat gewirkt` as evidence that a rule
carried: keep that rule. Use the `Skills:` line to see which skills actually ran.
```

### Eigenes Transkript im Vorhaben

```
**Own transcript.** In the Verwalter, all sessions of a Vorhaben share one transcript folder, so
the newest file may belong to a sibling session. Take this session's file by ID: the last segment
of the scratchpad path in the system prompt is the session ID, and the transcript is
`~/.claude/projects/<encoded workspace path>/<session-id>.jsonl`.
```

Der Verwalter startet Claude Code mit `--session-id` gleich seiner eigenen Session-ID; dieselbe ID steht im Scratchpad-Pfad und im Namen der MCP-Konfiguration.

## Fallen

- **Plugin-Skills kennt der Verwalter nicht.** Er liest Skills nur aus `~\.claude\skills\<name>\SKILL.md` und den `.claude\skills` der Repositories. Plugin-Skills fehlen in seinem `/`-Menü, einen getippten Aufruf wie `/plugin:skill` erkennt er nicht als Skill-Aufruf, und die Umgebung spiegelt sie nicht.
- **Die Retro ruft `/session-review` auf.** Retro-Sessions nimmt der Verwalter nur dann aus späteren Retros heraus, wenn ihre erste Nachricht einen ihm bekannten Skill namens genau `session-review` aufruft. Liegt der Retro-Skill nur in einem Plugin oder heißt er anders, zählen Retro-Sessions in der nächsten Retro mit. Gibt es mehrere Skills dieses Namens, ist offen, welcher startet; dann den Entwurf vor dem Senden auf den vollen Namen ändern.
- **Das Arbeitsverzeichnis ist der Workspace, kein Repository.** Skills, die den Git-Toplevel, eine `.env` oder `.claude/skills` im Arbeitsverzeichnis suchen, finden dort nichts. Die Repositories hängen per `--add-dir` an.
- **Ein Transkript-Ordner je Vorhaben.** Alle Sessions eines Vorhabens schreiben in denselben Ordner unter `~\.claude\projects\`; „das neueste Transkript“ kann einer anderen Session gehören.
- **Auto-Memory je Workspace.** Das Memory von Claude Code hängt am Arbeitsverzeichnis, im Verwalter also am Workspace des Vorhabens. Notizen aus Sessions, die direkt im Repository liefen, sieht der Agent dort nicht.
- **Ticket-Worktrees heißen `<repo>-wt-*`.** Darüber ordnet der Verwalter Worktrees in den Changes zu (ADR 010). Worktrees unter anderem Namen, etwa in einem Unterordner des Repositorys, bleiben beschreibbar, erscheinen aber vermutlich nicht als eigener Eintrag (nicht geprüft).
- **Stufennamen der Umsetzung haben Bedeutung.** Fix-Runden übernehmen Modell und Skill der Stufe „Umsetzung“, sonst „Abschluss“, sonst `sonnet` mit dem Skill `implement`. Wer keinen Skill dieses Namens hat, nennt Bau-Stationen genau „Umsetzung“.
- **Der Skill einer Station steht als `/<skill>` allein in der ersten Zeile.** Er muss unter diesem Namen aufrufbar sein, bei Plugin-Skills also mit vollem Namen.

## Skills verteilen

- Benutzer-Skills unter `~\.claude\skills`, Befehle, Ausgabestile und `CLAUDE.md` lassen sich mit der [Umgebung](Oberfläche-und-Einstellungen#umgebung-skills-aus-einem-master-ordner-v0570) aus einem Master-Ordner spiegeln. Sie kopiert nur, was im Master neuer ist, und löscht nie.
- Plugin-Skills verteilt das Plugin selbst; die Umgebung fasst sie nicht an.
