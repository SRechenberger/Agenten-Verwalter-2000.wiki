*Nachschlagen*

Alle Werkzeuge, Grenzen und Fehlersätze auf einer Seite.

## Werkzeuge

| Werkzeug | Eingabe | Ergebnis | Kasten | Seit |
| --- | --- | --- | --- | --- |
| [`artifact_list`](Artefakte-und-Scratchpad#mcp__verwalter__artifact_list) | `{}` | Liste; `dir`, `items` | nein | v0.45.0 |
| [`artifact_show`](Artefakte-und-Scratchpad#mcp__verwalter__artifact_show) | `{file}` | Auswahl im Reiter | nein | v0.45.0 |
| [`verwalter_get_sessions`](Session-Werkzeuge#mcp__verwalter__verwalter_get_sessions) | `{}` | `sessions[{id, title}]` | nein | v0.48.0 |
| [`verwalter_send_message_to`](Session-Werkzeuge#mcp__verwalter__verwalter_send_message_to) | `{session_ids[], message}` | `decision`, `recipients[{id, title, status, reason?}]`, `sentText?` | ja¹ | v0.48.0 |
| [`verwalter_get_session_tldr`](Session-Werkzeuge#mcp__verwalter__verwalter_get_session_tldr) | `{session_id}` | `decision`, `tldr`, `reused` | ja¹ | v0.48.0 |
| [`verwalter_open_session`](Session-Werkzeuge#mcp__verwalter__verwalter_open_session) | `{message, model?}` | `decision`, `sessionId`, `model`, `effort` | ja¹ | v0.48.0 |
| [`implementation_create`](Umsetzung#mcp__verwalter__implementation_create) | `{name, source?, phases[]}` | Lagebericht und Ansicht | nein | v0.52.0 |
| [`implementation_get`](Umsetzung#mcp__verwalter__implementation_get) | `{}` | Lagebericht und Ansicht | nein | v0.52.0 |
| [`implementation_set_phases`](Umsetzung#mcp__verwalter__implementation_set_phases) | `{phases[]}` | Vorschlag, Karte „Plan ändern?“ | Karte | v0.52.0 |
| [`implementation_describe_phase`](Umsetzung#mcp__verwalter__implementation_describe_phase) | `{key, title?, description?}` | „Phase … beschrieben.“ | nein | v0.52.0 |
| [`implementation_complete_station`](Umsetzung#mcp__verwalter__implementation_complete_station) | `{result, fix_needed?}` | nächste Station oder Warten | nein | v0.52.0 |

¹ Entfällt mit der passenden Selbstfreigabe des Vorhabens, bis die Kettenbremse greift. v0.45.0 ist der Stand, mit dem der MCP-Zugang in den Fork kam.

## Grenzen und Konstanten

| Wert | Grenze |
| --- | --- |
| Name der Umsetzung · Quelle | 1–80 · ≤ 300 Zeichen |
| Phase: `key` · `title` · `description` | 1–12 · 1–80 · ≤ 500 |
| Station: `stage` · `skill` · `brief` | 1–40 · 1–40 · ≤ 1000 |
| Ergebnis der Fertigmeldung | 1–200 Zeichen, eine Zeile |
| Fix-Runden je Phase | 2 |
| Countdown vor einer Station | 10 s |
| Unfertige Umsetzungen je Vorhaben | 1 |
| Kettenbremse | 6 selbst freigegebene Aufrufe in Folge |
| Lebenszeichen blockierender Werkzeuge | alle 30 s |
| Fortsetzen nach dem Kontingent | Rücksetzzeit + 30 s |
| Zeitlimit der Übergabe-Zusammenfassung | 90 s |
| Mini-Retro | Sonnet, 3 gleichzeitig, 300 s |
| Nebenfragen | 20 je Session, 3 gleichzeitig, 120 s (LM Studio 300 s) |
| Ruhenden Agenten beenden | 1800 s, `VERWALTER_IDLE_SECONDS` |
| Terminals je Vorhaben | 8, Puffer 1 MiB |
| Größe einer MCP-Anfrage | ≤ 1 MiB |

## Fehlersätze

| Satz | Werkzeug | Was tun |
| --- | --- | --- |
| „Der Verwalter startet noch.“ | alle | später erneut |
| „Die Liste der Empfänger ist leer.“ | send_message_to | IDs angeben |
| „Die Nachricht ist leer.“ | send_message_to, open_session | Text angeben |
| „Das ist die eigene Session.“ | send_message_to, get_session_tldr | andere ID |
| „Unbekannte Session: &lt;id&gt;“ | Session-Werkzeuge | ID mit `verwalter_get_sessions` prüfen |
| „Die Session &lt;id&gt; gehört zu einem anderen Vorhaben.“ | Session-Werkzeuge | nur Sessions des eigenen Vorhabens |
| „Unbekanntes Modell: &lt;name&gt;“ | open_session | `fable`, `opus`, `opusplan`, `sonnet`, `haiku` |
| „Eine Nebenfrage darf dieses Werkzeug nicht benutzen.“ | Session-Werkzeuge außer get_sessions | nur im Hauptprozess |
| „Eine Nebenfrage darf die Umsetzung nur lesen.“ | implementation\_\* außer get | nur im Hauptprozess |
| „Dieser Aufruf lief schon einmal und wird nicht wiederholt.“ | Session-Werkzeuge | neu aufrufen, wenn noch nötig |
| „Der Kasten wurde geschlossen, ohne dass der Nutzer entschieden hat.“ | Session-Werkzeuge | Nutzer fragen |
| „Im Vorhaben läuft schon die Umsetzung „&lt;Name&gt;“.“ | implementation_create | `implementation_set_phases` oder Nutzer fragen |
| „In diesem Vorhaben gibt es keine Umsetzung.“ | get, set_phases, describe_phase | erst anlegen |
| „Diese Session ist keine Station.“ | complete_station | nur aus Stationen melden |
| „Phase &lt;key&gt; hat schon begonnen.“ | set_phases | nur kommende Phasen übergeben |
| „Eingabe nicht lesbar: …“ | implementation\_\* | Schema prüfen; der Satz nennt das Feld |
| „Kein Artefakt: &lt;file&gt;“ | artifact_show | Namen aus `artifact_list` nehmen |

## Prüfprogramme

Alle laufen mit `cargo run --manifest-path src-tauri/Cargo.toml --example <Name> -- …` im Repository, gegen eine Kopie der Datenbank, nie gegen `%USERPROFILE%\.verwalter\verwalter.db`.

| Probe | Zeigt |
| --- | --- |
| `mcp-probe` | spricht gegen den MCP-Zugang der laufenden App: `tools/list`, `tools/call`, Fehlfälle mit `--negative` |
| `implementation-probe` | legt eine Umsetzung aus einer JSON-Datei an, zeigt sie, druckt den Lagebericht, meldet Stationen fertig, spielt Plan-Änderungen ein |
| `handoff-probe` | welche Zeilen „Neues Vorhaben …“ der Core in einem Text erkennt |
| `quota-probe`, `reset-text-probe` | Erkennung des Kontingents und Rücksetzzeit aus dem Meldungstext; `--selftest` |
| `retro-probe` | `session-<N>.md` wie die Retro sie schreibt, mit Hook-Sperren und Grund |
| `artifacts-probe` | Artefakt-Liste eines Vorhabens wie im Reiter |
| `project-group-probe` | Gruppen für Vorhaben in einer eigenen temporären Datenbank |

## Quellen

- ADRs in `docs/decisions/`: 038, 046, 048, 050 (abgelöst), 051, 052, 053, 054, 055, 056, 057.
- Pläne in `docs/archive/2026-11/`: `2026-10-30_umsetzung` (mit Phase 7 „Skills“), `2026-10-22_umgebung`, `2026-11-03_regel-spuren.md`, `2026-11-03_uebergabe.md`, `2026-11-04_terminal`; aktiv: `docs/planning/2026-11-05_rueckfrage-auf-der-karte`.
- Code in `src-tauri/src/`: `mcp_access/`, `session_tools/tools.rs`, `sessions/registry/session_tools.rs`, `implementation/`, `artifacts/tools.rs`, `agents/claude/process.rs`, `sessions/handoff.rs`, `sessions/auto_resume.rs`, `retro/`.
- Commits `v0.45.0..v0.58.0` auf `main`.
