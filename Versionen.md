*Einstieg*

Dreizehn Versionsnummern in drei Tagen: fünf eigene Features am 3. November, drei Übernahmen von Upstream, dazu Gruppen, Denkaufwand und der neue Release-Weg über Tags.

## Fork-Versionen

| Version | Datum | Inhalt | Herkunft | ADR |
| --- | --- | --- | --- | --- |
| `v0.46.0` | 3.11. | Rücksetzzeit aus dem Text der Kontingent-Meldung lesen (`usage::reset_text`, Zeitzonen über die neue Abhängigkeit `jiff`); noch an keine Session angeschlossen | PR #13 | 051 |
| `v0.47.0` | 3.11. | Aufgebrauchtes Kontingent als Warnung, Session pausiert mit Begründung | PR #14 | 051 |
| `v0.48.0` | 3.11. | Session-Werkzeuge mit Kasten und Selbstfreigabe, Warteschlange (Migration 018), `SendMessage`/`ListAgents` gesperrt, Schlüssel in der Umgebung | PR #16 | 052, 046 |
| `v0.49.0` | 3.11. | Automatisch fortsetzen nach dem Kontingent (Core, Befehl `session_set_auto_resume`) | PR #15 | 051 |
| `v0.50.0` | 3.11. | Einstiegszeilen „Weiter:“ und „Zurück an …“ entfernt | PR #17 | 052 löst 050 ab |
| `v0.51.0` | 4.11. | Upstream-Abgleich: Umsetzung (Migration 19), Nebenfrage darf die Umsetzung nur lesen, Hinweis „gleicher Schreib-Ordner“ dauerhaft ausblendbar. Ohne Tag, erstes Release v0.52.0. | PR #20 | 048 |
| `v0.52.0` | 4.11. | Kontingent-Warnkarte mit Schalter „Automatisch fortsetzen“; Pause-Begründung in Sidebar, Kopfzeile und Eingabeleiste | PR #19 | 051 |
| `v0.53.0` | 4.11. | Denkaufwand im Modell-Menü | PR #21 | – |
| `v0.54.0` | 4.11. | Upstream-Abgleich: Übergabe bei kaltem Cache, Regel-Spuren, Mini-Retro mit „Regel hat gewirkt“; Umsetzung startet nicht von selbst, Zustand „wartet auf Skript“, Umbenennen, Rückfrage und Lagebericht in der Leiste; Terminal im Core (noch ohne Dock) | PR #22 | 053, 054 |
| `v0.55.0` | 4.11. | Gruppen für Vorhaben (Migration 020) | PR #23 | – |
| `v0.56.0` `v0.57.0` | 5.11. | Upstream-Abgleich: Terminal-Dock, verschiebbare Leisten, Einstellungen in Kategorien mit Suche, Umgebung, Eingabefeld wächst mit, Fix-Runde mit Modell der Abschluss-Station, Changes-Kachel der Station, Terminal-Knopf in der Umsetzung. Ohne Tag, erstes Release v0.58.0. | PR #25 | 038, 055–057 |
| `v0.58.0` | 5.11. | Release nur noch über einen gepushten Tag | PR #24 | – |

## Upstream-Nummern

Der Fork übernimmt `Aalphones/main` in eigenen PRs und vergibt dabei eigene Nummern. Wer im Upstream-Repository oder in dessen ADRs liest, braucht diese Zuordnung. Auch die ADR-Nummern weichen ab: Upstreams ADR 050 bis 054 heißen im Fork 053 bis 057.

| Upstream | Inhalt | Im Fork ab |
| --- | --- | --- |
| `v0.43.0` | Umsetzung fertig | v0.51.0 (Release v0.52.0) |
| `v0.44.0` | Übergabe bei kaltem Cache | v0.54.0 |
| `v0.45.0` | Regel-Spuren, Mini-Retro | v0.54.0 |
| `v0.46.0` `v0.46.1` | Terminal-Dock; Knopf in der Umsetzung, Start im Repository | v0.57.0 (Release v0.58.0) |
| `v0.47.0` | Verschiebbare Leisten | v0.57.0 |
| `v0.48.0` | Eingabefeld wächst mit | v0.57.0 |
| `v0.49.0` | Einstellungen gliedern und durchsuchen | v0.57.0 |
| `v0.50.0` | Umgebung | v0.57.0 |
| `v0.50.1` | Fix-Runde übernimmt Modell der Abschluss-Station | v0.57.0 |

## Releases und Updates

- Seit v0.58.0 entsteht ein Release nur durch einen gepushten Tag `v<Version>`. Das Tor prüft, dass der Tag zur Version auf seinem Commit passt. Vorher baute jeder Merge auf `main` mit neuer Version ein Release, und laufende Verwalter boten es sofort als Update an.
- Jeder PR hebt die Version weiter in seinem eigenen Diff (`pnpm bump <X.Y.Z>`), damit sich jeder Stand von `main` ohne weiteren Commit taggen lässt.
- v0.51.0, v0.56.0 und v0.57.0 gibt es deshalb nur als Stand im Repository, nicht als Release. Updates bietet der Verwalter aus den Releases des Forks an.
