*Verhalten · v0.54.0*

Ist der Prompt-Cache einer Session abgelaufen, legt „In neuer Session weiter“ eine neue Session an, deren Entwurf eine Zusammenfassung des bisherigen Gesprächs ist. Der lange Verlauf muss dann nicht neu in den Cache.

**Agent beachtet** · `ADR 054`

## Ablauf

- Der Hinweis über dem Eingabefeld warnt bei abgelaufenem Cache, mit der Menge, die neu geschrieben würde (etwa 384k Token auf Opus), und bietet „In neuer Session weiter“.
- Haiku fasst das Gesprächs-Transkript zusammen, bis rund 107 000 Token Eingabe. Werkzeug-Ausgaben und Gedankengang sind nicht darin.
- Die neue Session bekommt die Zusammenfassung als Entwurf. Gesendet wird erst, wenn der Nutzer abschickt; gespeichert wird nichts.
- Scheitert Haiku (Kontingent, Netz, Zeitlimit 90 s), wird der Entwurf ein Auszug aus erster Nachricht und letzten Beiträgen, mit dem Grund im Kopf.
- Die Übergabe enthält keine Einstiegszeile. Ihr Schlusssatz sagt der neuen Session, Dateien und Repository-Stand selbst nachzulesen.

> **Für Skills:** Was nur in Werkzeug-Ausgaben stand, also Testergebnisse, gelesene Dateien und Diffs, kennt die Folgesession nicht. Entscheidungen, Fundstellen und offene Punkte gehören deshalb in den Text der Antworten oder in Dateien. Ein Skill, der mit einer Zusammenfassung startet, liest zuerst `STATE.md` bzw. die Plan-Datei und prüft den Git-Stand.

## Abgrenzung

| Weg | Was die neue Session bekommt | Wann |
| --- | --- | --- |
| Übergabe bei kaltem Cache | Haiku-Zusammenfassung als Entwurf | Cache abgelaufen, Nutzer klickt |
| `verwalter_open_session` | Nachricht des Agenten, sofort gesendet | Agent übergibt bewusst |
| Station einer Umsetzung | feste erste Nachricht mit allen Vorgängern | nach der Fertigmeldung der vorigen Station |
| Nebenfrage | keine neue Session; Antwort nur im Seitenfeld | Frage zur Session bei warmem Cache |
