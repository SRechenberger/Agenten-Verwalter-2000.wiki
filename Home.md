*Agenten-Verwalter 2000 · Fork SRechenberger*

# Verwalter-Wiki ab 0.46

Alles, was von v0.46.0 bis v0.58.0 dazukam. Schwerpunkt sind die Funktionen, die Agenten selbst aufrufen oder beachten müssen, und was davon in Skills gehört.

Stand 5. November 2026 · Repository `main` bei `9777b03` (v0.58.0) · Quellen: ADR 038 und 046 bis 057, archivierte Pläne, Code unter `src-tauri/src`

## Das Wichtigste für Agenten

- `v0.50.0` **„Weiter:“ und „Zurück an …“ sind normaler Text.** Der Verwalter erkennt diese Zeilen nicht mehr: kein Knopf, kein Countdown, kein automatisches Senden. Übergaben zwischen Sessions laufen über Werkzeuge. [Einstiegszeilen](Einstiegszeilen)
- `v0.48.0` **Sessions sprechen über vier Werkzeuge miteinander.** Liste, Nachricht, TL;DR und neue Session, nur in der Betriebsart Claude. Außer der Liste fragt jeder Aufruf den Nutzer im Kasten, es sei denn, die Selbstfreigabe des Vorhabens ist an. [Session-Werkzeuge](Session-Werkzeuge)
- `v0.52.0` **Mehrphasige Pläne führt der Verwalter selbst.** `implementation_create` legt Phasen und Stationen an. Jede Station ist eine frische Session und meldet sich mit `implementation_complete_station` fertig; erst dann startet die nächste. [Umsetzung](Umsetzung)
- `alle` **Die Werkzeuge sind aufgeschoben geladen.** Ein Skill lädt sie per `ToolSearch` mit `select:mcp__verwalter__…`, bevor er sie aufruft. Fehlen sie (Terminal, Codex, andere Betriebsart, alte App), fällt er auf die Textzeile zurück. [MCP-Zugang](MCP-Zugang)
- `v0.49.0` **Eine Session kann nach dem Kontingent von selbst weiterlaufen.** Sie bekommt dann nur den Satz „Das Kontingent ist zurückgesetzt. Mach bitte dort weiter, wo du aufgehört hast.“ Der Arbeitsstand muss also in Dateien stehen, nicht nur im Kontext. [Kontingent](Kontingent)
- `v0.54.0` **Die Vorhaben-Retro liefert mehr an den Skill `session-review`.** Hook-Sperren mit Grund, aufgerufene Skills und die Rubrik „Regel hat gewirkt“ zeigen, welche Regeln tragen. [Retro und Regel-Spuren](Retro-und-Regel-Spuren)

> **Für Skill-Autoren:** Skills, die Sessions mit „Weiter:“ oder „Zurück an …“ verketten, laufen im Verwalter seit v0.50.0 ins Leere: Die Zeilen sind nur noch Text, der Nutzer muss sie von Hand kopieren. Was stattdessen gilt und wie man umstellt, steht unter [Skills anpassen](Skills-anpassen).

## Alle Features im Überblick

| Feature | Seit | Für Agenten | Seite |
| --- | --- | --- | --- |
| Rücksetzzeit aus dem Text der Kontingent-Meldung lesen | `v0.46.0` | **Core** | [Kontingent](Kontingent) |
| Kontingent aufgebraucht: Pause mit Begründung statt Fehler | `v0.47.0` | **Agent beachtet** | [Kontingent](Kontingent) |
| Session-Werkzeuge mit Kasten, Selbstfreigabe und Kettenbremse | `v0.48.0` | **Agent ruft auf** | [Session-Werkzeuge](Session-Werkzeuge) |
| `SendMessage` und `ListAgents` gesperrt, MCP-Schlüssel nur in der Umgebung | `v0.48.0` | **Agent beachtet** | [MCP-Zugang](MCP-Zugang#gesperrte-werkzeuge-von-claude-code) |
| Automatisch fortsetzen nach dem Kontingent | `v0.49.0` | **Agent beachtet** | [Kontingent](Kontingent) |
| Einstiegszeilen „Weiter:“ und „Zurück an …“ entfernt | `v0.50.0` | **Skill anpassen** | [Einstiegszeilen](Einstiegszeilen) |
| Umsetzung: Phasen, Stationen, Fix-Runden, Wellen, Plan-Änderung, Rückfragen | `v0.52.0` | **Agent ruft auf** | [Umsetzung](Umsetzung) |
| Nebenfrage darf die Umsetzung nur lesen | `v0.52.0` | **Agent beachtet** | [MCP-Zugang](MCP-Zugang#nebenfragen-dürfen-nur-lesen) |
| Kontingent-Warnkarte mit Schalter „Automatisch fortsetzen“ | `v0.52.0` | **Oberfläche** | [Kontingent](Kontingent) |
| Denkaufwand im Modell-Menü | `v0.53.0` | **Oberfläche** | [Oberfläche](Oberfläche-und-Einstellungen#denkaufwand-im-modell-menü-v0530) |
| Übergabe bei kaltem Cache | `v0.54.0` | **Agent beachtet** | [Übergabe](Übergabe-bei-kaltem-Cache) |
| Regel-Spuren und Mini-Retro mit „Regel hat gewirkt“ | `v0.54.0` | **Skill anpassen** | [Retro](Retro-und-Regel-Spuren) |
| Umsetzung startet nicht von selbst, Zustand „wartet auf Skript“, Umbenennen, Rückfrage und Lagebericht in der Leiste | `v0.54.0` | **Agent beachtet** | [Umsetzung](Umsetzung#regeln-auf-die-sich-stationen-verlassen) |
| Gruppen für Vorhaben | `v0.55.0` | **Oberfläche** | [Oberfläche](Oberfläche-und-Einstellungen#gruppen-für-vorhaben-v0550) |
| Terminal-Dock je Vorhaben (Kern schon in v0.54.0) | `v0.57.0` | **Oberfläche** | [Oberfläche](Oberfläche-und-Einstellungen#terminal-je-vorhaben-v0570) |
| Verschiebbare Leisten | `v0.57.0` | **Oberfläche** | [Oberfläche](Oberfläche-und-Einstellungen#verschiebbare-leisten-v0570) |
| Einstellungen in vier Kategorien, mit Suche | `v0.57.0` | **Oberfläche** | [Oberfläche](Oberfläche-und-Einstellungen#einstellungen-in-vier-kategorien-v0570) |
| Umgebung: Verknüpfungen prüfen, Skills aus einem Master-Ordner spiegeln | `v0.57.0` | **Skills verteilen** | [Oberfläche](Oberfläche-und-Einstellungen#umgebung-skills-aus-einem-master-ordner-v0570) |
| Eingabefeld wächst mit langem Text | `v0.57.0` | **Oberfläche** | [Oberfläche](Oberfläche-und-Einstellungen#kleinere-änderungen) |
| Fix-Runde nach dem Gesamt-Review übernimmt das Modell der Abschluss-Station | `v0.57.0` | **Agent beachtet** | [Umsetzung](Umsetzung#fix-runden) |
| Release nur noch über einen gepushten Tag | `v0.58.0` | **Betrieb** | [Versionen](Versionen#releases-und-updates) |

## So liest du dieses Wiki

- Die Marken sagen, wen ein Feature betrifft: **Agent ruft auf** ein Werkzeug, das Agenten selbst benutzen. **Agent beachtet** Verhalten, auf das sich Agenten und Skills einstellen müssen. **Skill anpassen** etwas, das bestehende Skills bricht oder verbessert. **Oberfläche** nur für dich in der App. **Grundlage** älter als v0.46.0, aber nötig, um den Rest zu verstehen.
- Alle Versionsnummern sind die des Forks `SRechenberger/Agenten-Verwalter-2000`. Upstream `Aalphones` zählt eigene Nummern: Dessen v0.46.0 ist das Terminal, die v0.46.0 des Forks die Rücksetzzeit des Kontingents. Die Zuordnung steht unter [Versionen](Versionen#upstream-nummern).
- Agenten sehen die Werkzeuge als `mcp__verwalter__` plus Name, etwa `mcp__verwalter__verwalter_open_session`. In Tabellen fehlt der Präfix.
- Die Seitenleiste führt zu allen Seiten des Wikis.
