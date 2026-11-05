*Nachschlagen*

Die Begriffe des Verwalters, so wie Code, ADRs und Oberfläche sie benutzen.

| Begriff | Bedeutung |
| --- | --- |
| Vorhaben | Eine Aufgabe über beliebig viele Repositories mit einem Workspace, den alle ihre Sessions teilen. Sicherheitsgrenze aller Werkzeuge. |
| Session | Ein Agenten-Verlauf im Vorhaben, mit eigener Nummer, eigenem Titel und eigenem Scratchpad. |
| Betriebsart | Claude, Claude + LM Studio, Autark oder Codex. Die Session-Werkzeuge gibt es nur in Claude. |
| Kasten | Bestätigung im Chat der aufrufenden Session: Erlauben, Ablehnen oder Ändern. Derselbe Baustein beantwortet Rückfragen des Agenten. |
| Selbstfreigabe | Drei Schalter je Vorhaben, mit denen Nachrichten, TL;DR-Abfragen und neue Sessions ohne Kasten durchgehen. |
| Kettenbremse | Nach sechs selbst freigegebenen Aufrufen in Folge erscheint der Kasten wieder. |
| Lane | Eine von einer anderen Session geöffnete Session mit einem Teilauftrag. Die ADRs nennen die öffnende Session oft Architekt. |
| Umsetzung | Der vom Verwalter geführte Ablauf eines Plans aus Phasen und Stationen. |
| Phase | Abschnitt einer Umsetzung mit Schlüssel, Titel, Beschreibung und optional einer Welle. |
| Station | Schritt einer Phase mit einer Stufe wie Test, Umsetzung oder Review. Läuft als frische Session ohne eigene Zeile in der Sidebar. |
| Welle | Aufeinanderfolgende Phasen mit gleicher `wave`, die parallel laufen. |
| Fertigmeldung | `implementation_complete_station`. Der einzige Auslöser für die nächste Station. |
| Fix-Runde | Vom Verwalter eingefügte Station nach einem Review mit `fix_needed`; höchstens zwei je Phase. |
| Lagebericht | Text zum Stand einer Umsetzung, gleich für Agent und Oberfläche. |
| Rückfrage (Umsetzung) | Normale Session mit dem Lagebericht als Anhang. Liest, erklärt und plant um, ändert keinen Code. |
| Rückfrage (Chat) | Frage des Agenten an den Nutzer (AskUserQuestion), beantwortet im Kasten des Chats. |
| Nebenfrage | Frage zur laufenden Session auf einem Fork, ohne Eintrag im Chat. Darf Werkzeuge nur lesend nutzen. |
| Einstiegszeile | Textzeile einer Antwort, die der Verwalter erkennt. Seit v0.50.0 nur noch „Neues Vorhaben …“. |
| TL;DR | Kurzfassung einer Session, sichtbar in der Übersicht und lesbar über `verwalter_get_session_tldr`. |
| Übergabe | Entwurf einer Folgesession aus einer Zusammenfassung, wenn der Cache kalt ist. |
| Artefakt | Datei oder Ordner in `.artefakte`, angezeigt im Reiter „Artefakte“. |
| Scratchpad | Ordner einer Session für Arbeitsdateien. |
| Mini-Retro | Einmal-Aufruf je Session, der Rohbefunde für die Vorhaben-Retro sammelt. |
| Hook-Sperre | Werkzeug-Aufruf, den ein PreToolUse-Hook abgelehnt hat; in der Retro eine Regel, die gegriffen hat. |
| Master-Ordner | Quelle, aus der „Umgebung“ Skills, Befehle, Ausgabestile und `CLAUDE.md` nach `~\.claude` spiegelt. |
