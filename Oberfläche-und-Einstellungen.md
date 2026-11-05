*Bedienung · nur in der App*

Neuerungen, die du in der App bedienst. Agenten haben darauf keinen Zugriff. Für Skills zählt hier vor allem die Umgebung, weil sie Skills aus einem Master-Ordner verteilt.

## Umgebung: Skills aus einem Master-Ordner (v0.57.0)

Einstellungen › Skills & Umgebung › Umgebung (ADR 038).

- **Verknüpfungen:** Der Verwalter prüft Junctions und symbolische Links direkt unter `~\.claude` und eine Ebene darunter und meldet kaputte mit ihrem Ziel.
- **Master-Ordner:** frei wählbar, gespeichert in der lokalen Datenbank. Gültig, wenn er existiert, nicht `~\.claude` selbst ist und `skills`, `commands`, `output-styles` oder `CLAUDE.md` enthält.
- **Abgleich** Datei für Datei nach Inhalt: Skills (Unterordner von `skills` mit `SKILL.md`), Befehle (`*.md` in `commands`), Ausgabestile (`*.md` in `output-styles`) und `CLAUDE.md`. Zustände: nur im Master, Master neuer, lokal neuer (bleibt), nur lokal (bleibt).
- **Spiegeln** kopiert, was lokal fehlt oder im Master neuer ist. Es löscht nie, kopiert nie zurück und schreibt nicht durch Links. `settings.json` bleibt draußen.
- Konfliktkopien eines Sync-Laufwerks („ (1)“, „(Kopie)“, „konflikt“, „conflict“) zählen nicht mit. Das trifft auch echte Dateien mit diesen Wörtern im Namen: Die werden nie abgeglichen.
- Geprüft wird beim App-Start und beim Öffnen der Einstellungen, nie im Hintergrund. Abweichungen meldet ein Hinweis in der Sidebar.

> **Für Skills:** Plugin-Skills sind nicht Teil des Abgleichs. Der Verwalter listet nur Skills aus `~\.claude\skills` und den `.claude\skills` der Repositories: Plugin-Skills fehlen in seinem `/`-Menü und unter „Benutzer-Skills“, und einen getippten Aufruf wie `/plugin:skill` erkennt er nicht als Skill-Aufruf.

## Terminal je Vorhaben (v0.57.0)

- Dock unten oder rechts (xterm.js), geöffnet mit <kbd>Strg</kbd>+<kbd>Ö</kbd> oder dem Knopf in der Kopfzeile, auch in der Umsetzung. Den Kern gibt es seit v0.54.0, das Dock seit v0.57.0 (ADR 055).
- Terminals gehören dem Vorhaben: Alle Sessions teilen sie. Höchstens 8 je Vorhaben, nummeriert ab 1.
- Start im Worktree bzw. Ordner des ersten Repositorys des Vorhabens; Shell unter Windows aus `ComSpec`, sonst `cmd.exe`.
- Nur im Speicher: Ein Terminal endet mit „×“, beim Archivieren des Vorhabens und beim App-Ende. Puffer 1 MiB. Platz und Größe des Docks merkt sich der Verwalter (Einstellungen › Allgemein › Darstellung).
- Agenten sehen die Terminals nicht und haben kein Werkzeug dafür.

## Gruppen für Vorhaben (v0.55.0)

- Gruppenköpfe in der Seitenleiste; Vorhaben ohne Gruppe stehen oben.
- Zuweisen über das Menü eines Vorhabens („In Gruppe verschieben ▸“, „Neue Gruppe …“) oder per Ziehen auf einen Kopf; beim Ziehen erscheint „Ohne Gruppe“ als Ziel.
- Auf der Seite „Neues Vorhaben“ lässt sich eine Gruppe wählen, sobald es eine gibt.
- Der Ein-/Ausklapp-Zustand überlebt den Neustart. Eingeklappt zeigt der Kopf den dringendsten Status seiner Vorhaben.
- „Gruppe löschen“ setzt ihre Vorhaben auf „ohne Gruppe“, auch archivierte (Migration 020).

## Denkaufwand im Modell-Menü (v0.53.0)

Das Modell-Menü der Eingabeleiste und von „Neue Session“ zeigt unter den Modellen die Stufen des Denkaufwands. Ein Klick ändert sie, das Menü bleibt offen. Bei Codex stehen nur die Stufen des gewählten Modells da.

## Einstellungen in vier Kategorien (v0.57.0)

| Kategorie | Inhalt |
| --- | --- |
| Allgemein | Claude-Konto, Codex-Konto, Farbschema, Terminal |
| Agent | Betriebsart, lokales Modell, Standardmodell, Standard-Modus, Angaben ohne Fundstelle, Claude-Version; Selbstfreigabe für Nachrichten, TL;DR und neue Sessions, Modell des TL;DR |
| Skills & Umgebung | Benutzer-Skills, Projekt-Skills, Verknüpfungen, Master-Ordner, Abgleich |
| App | Version, Ordner der Workspaces, Dateizugriff |

Die Suche oben filtert bei jedem Tastendruck: Jedes Wort muss im Zeilennamen oder im ⓘ-Text stehen. Treffer bleiben nach Kategorie und Abschnitt gruppiert, die Leiste zeigt je Kategorie die Trefferzahl (ADR 057).

## Verschiebbare Leisten (v0.57.0)

Seitenleiste, Dateibaum der Changes, Liste der Artefakte und Hintergrund-Leiste haben einen Griff an der Kante. Doppelklick stellt die Standardbreite her. Gespeichert wird beim Loslassen, in der Datenbank; eine Leiste wird nie breiter als das Fenster (ADR 056).

## Kleinere Änderungen

- Das Eingabefeld wächst mit langem Text mit, bis 50 % der Fensterhöhe bei „Neue Session“ und 40 % im Chat; darüber scrollt es (v0.57.0).
- Der Hinweis auf Sessions im selben Schreib-Ordner lässt sich dauerhaft je Vorhaben ausblenden (v0.52.0).
- Releases nur noch über Tags (v0.58.0), siehe [Versionen](Versionen#releases-und-updates).
