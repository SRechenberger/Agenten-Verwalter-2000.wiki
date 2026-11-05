*Verhalten · v0.46.0 bis v0.52.0*

Eine Antwort, die am aufgebrauchten Kontingent endet, ist kein Fehler mehr. Die Session pausiert mit Begründung und kann sich zur Rücksetzzeit selbst fortsetzen.

**Agent beachtet** · `nur Claude-Prozess` · `ADR 051`

## Ablauf

1. **Erkennen** — Eines von drei Signalen: `rate_limit_event` „rejected“, eine synthetische Zeile mit `rate_limit` oder der Ergebnistext „You've hit your … limit“.
2. **Pausieren** — Laufende Werkzeuge und offene Rückfragen werden abgeschlossen; die Session steht auf „Pausiert · Kontingent“ statt Fehler.
3. **Warnkarte** — „Kontingent aufgebraucht.“ im Verlauf, mit Rücksetzzeit, soweit bekannt.
4. **Schalter** — „Automatisch fortsetzen“ auf der jüngsten Karte, nur mit bekannter Rücksetzzeit. Standard aus.
5. **Fortsetzen** — 30 s nach der Rücksetzzeit schickt der Verwalter den Fortsetz-Text als Nachricht des Nutzers.

## Der Fortsetz-Text

```
Das Kontingent ist zurückgesetzt. Mach bitte dort weiter, wo du aufgehört hast.
```

> **Für Skills:** Mehr bekommt der Agent nicht. Der Verlauf ist noch da, der Prompt-Cache nach Stunden aber kalt. Ein Skill, der seinen Stand laufend in Dateien hält (`STATE.md`, Phasen-Datei, Scratchpad), setzt sicher fort. Eine Station, die danach fertig wird, meldet sich wie sonst mit `implementation_complete_station`.

## Rücksetzzeit

- Ein strukturiertes `resetsAt` hat Vorrang. Fehlt es, liest der Verwalter die Zeit aus dem Text, etwa „You've hit your session limit · resets 6:30pm (Europe/Berlin)“: 12-Stunden-Uhr in der genannten Zone, Sommerzeit eingerechnet (v0.46.0).
- Das Textformat des Wochen-Fensters ist unbekannt. Ohne strukturierte Zeit gibt es dann Warnung und Pause, aber keinen Schalter.

## Wechselwirkungen

- Nachrichten anderer Sessions an eine pausierte Session warten bis zur nächsten vollständigen Antwort. Sie setzen nicht fort.
- „Automatisch fortsetzen“ setzt die Kettenbremse der Session-Werkzeuge auf 0. Je Kontingent-Grenze sind damit höchstens sechs weitere selbst freigegebene Aufrufe möglich.
- Schalter und Zeitgeber leben nur im Speicher. Nach einem App-Neustart steht die Session auf „Pausiert“ ohne Begründung; eine Nachricht des Nutzers setzt sie fort.
- Eine zweite Kontingent-Antwort nach dem Fortsetzen beginnt wieder mit ausgeschaltetem Schalter. Eine Schleife entsteht nicht.
- Scheitert das Senden, steht „Automatisches Fortsetzen fehlgeschlagen“ im Verlauf, und der Schalter ist aus.
- Der Zeitgeber prüft die Wanduhr in Schritten von höchstens 15 s und übersteht so den Ruhezustand des Rechners.
- Nur im Claude-Prozess. In LM Studio, Autark und Codex bleibt ein solcher Text eine Fehlerkarte.
- Fehlalarm möglich: Eine Antwort, die selbst mit „You've hit your … limit“ beginnt, gilt als Kontingent-Fall. Die nächste Nachricht setzt normal fort.

## Anzeige

Sidebar „wartet auf Kontingent“, Kopfzeile „Pausiert · Kontingent“, eigener Platzhalter in der Eingabeleiste, die frei bleibt. Die Warnkarte ist gelb, nicht rot. Prüfprogramme: `reset-text-probe --selftest` und `quota-probe --selftest`.
