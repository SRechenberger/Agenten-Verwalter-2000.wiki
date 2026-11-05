*Werkzeuge für Agenten · Grundlage*

Zwei Ablagen gibt der Verwalter jedem Agenten im Systemprompt vor: den Scratchpad der Session für Arbeitsdateien und den Artefakte-Ordner des Vorhabens für alles, was der Nutzer ansehen soll.

**Grundlage seit v0.45.0** · **Agent ruft auf** · `ADR 022, 026, 047`

## Ablageorte

| Ablage | Ort | Wofür | Sichtbar in |
| --- | --- | --- | --- |
| Scratchpad | `<Workspace>\.scratchpad\<Session-ID>` | Entwürfe, Logs, Testausgaben, Hilfsskripte, Commit-Nachrichten, Briefs | Reiter „Scratchpad“ der Session |
| Artefakte | `<Workspace>\.artefakte` | Seiten, Berichte, Diagramme, Daten zum Ansehen | Reiter „Artefakte“, gruppiert nach anlegender Session |
| Retro | `<Workspace>\.retro\lauf-<ms>` | Ausgabe der Vorhaben-Retro | Entwurf der Retro-Session |

Alle Sessions eines Vorhabens teilen den Workspace. Eine Lane kann also den Scratchpad ihres Architekten lesen, wenn sie den absoluten Pfad bekommt.

## Werkzeuge

### `mcp__verwalter__artifact_list`

*kein Kasten*

Listet die Artefakte des Vorhabens mit Titel, Typ, letzter Änderung und anlegender Session.

```
Eingabe:  {}
Text:     „<Titel>“ (<datei>, <Typ>, #<N> <Session>)        je Artefakt eine Zeile
          Keine Artefakte in <Ordner>.                       wenn leer
Struktur: {"dir": "…", "items": [{"file", "title", "kind", "modifiedAt",
                                  "sessionNumber", "sessionName", "isOwnSession"}]}
```

### `mcp__verwalter__artifact_show`

*kein Kasten*

Wählt ein Artefakt im Reiter „Artefakte“ aus. Sieht der Nutzer gerade diese Session, springt die Ansicht dorthin. Erlaubt sind nur Namen aus der Liste, Groß- und Kleinschreibung egal.

```
Eingabe:  {"file": "bericht-lane-a.html"}     Datei oder Ordner direkt in .artefakte
Ergebnis: „<Titel>“ im Reiter Artefakte ausgewählt.
Fehler:   Kein Artefakt: <file>
```

## Regeln für Artefakte

- Direkt in den Ordner, Dateiname in Kleinbuchstaben mit Bindestrichen; HTML mit sprechendem `<title>`.
- Zubehör wie Bilder, Skripte und Stylesheets in einen Unterordner, dessen Name mit `_` beginnt, relativ eingebunden.
- Zum Überarbeiten dieselbe Datei ändern; der Verwalter lädt nach jedem Speichern neu.
- Seiten dürfen über https nachladen, aber nicht auf Dateien außerhalb des Ordners zugreifen. Nichts anderes in den Ordner legen.
- Betrachter gibt es für HTML, Markdown, Bilder, Mermaid, PDF, Video, Ton, JSON, JSON Lines, YAML, TOML, INI, `.env`, XML, CSV, Text, Code, Log, Diff und Ordner. Ausführbares öffnet der Verwalter nicht.
- In HTML-Seiten fügt der Verwalter vor `</body>` ein Skript für Kommentare ein. Eine Seite braucht also ein echtes `</body>`.
- Veröffentlichen auf claude.ai geht nur im Claude-Betrieb mit Anthropic-Modell; dann die Datei aus diesem Ordner veröffentlichen.

> **Für Skills:** Berichte, Entwürfe zum Ansehen und Diagramme als Artefakt ablegen und danach `artifact_show` aufrufen, damit der Nutzer direkt hinspringt. Briefs für Lanes gehören in den eigenen Scratchpad und kommen mit absolutem Pfad in die Nachricht von `verwalter_open_session`.
