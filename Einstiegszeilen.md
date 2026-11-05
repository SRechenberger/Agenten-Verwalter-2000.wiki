*Verhalten · v0.50.0*

Seit v0.50.0 erkennt der Verwalter nur noch eine Art Einstiegszeile: „Neues Vorhaben …“. „Weiter:“ und „Zurück an …“ sind in allen Betriebsarten normaler Text.

**Skill anpassen** · `ADR 052 löst 050 ab, 027 und 040 teilweise`

## Was entfallen ist

| Zeile | Bis v0.49.0 | Seit v0.50.0 |
| --- | --- | --- |
| „Weiter: … Modell sonnet …“ | Knopf „In neuer Session weiter“, Modell aus der Zeile, Countdown bei „Automatisch weiter“, Sidebar „wartet auf Wiedereinstieg“ | Text. Kein Knopf, kein Countdown, kein Status. |
| „Zurück an &lt;Name&gt;: …“ | Knopf in die Eltern-Session, automatisches Senden nach 10 s | Text. Eine Eltern-Session gibt es nicht mehr. |
| Schalter „Automatisch weiter“ je Vorhaben | startete Folgesessions ohne Klick | ersetzt durch die Selbstfreigabe der Session-Werkzeuge |

Gespeicherte alte Zeilen fallen beim Laden still weg. Die Spalten `projects.auto_handoff` und `sessions.parent_session_id` bleiben ungenutzt stehen.

## Was an ihre Stelle tritt

| Absicht | Im Verwalter, Betriebsart Claude | Ohne Werkzeuge |
| --- | --- | --- |
| Nächste Session mit Auftrag starten | `verwalter_open_session({message, model})` | Startzeile als Text, Nutzer kopiert |
| Ergebnis an die auftraggebende Session | `verwalter_send_message_to` an die ID aus der ersten Zeile | Zeile als Text, Nutzer kopiert |
| Nächste Phase eines Plans | Umsetzung: `implementation_create`, dann `implementation_complete_station` je Station | Startzeile als Text |
| Ohne Klick weiterlaufen | Selbstfreigabe des Vorhabens, gebremst nach 6 Aufrufen | – |

## „Neues Vorhaben …“ bleibt

Für Arbeit, die in ein eigenes Vorhaben gehört. Die Session-Werkzeuge öffnen nur Sessions im selben Vorhaben, deshalb gibt es diese Zeile weiter.

```
Neues Vorhaben Export-Fehler: Fehler im CSV-Export von reporting-api beheben, Modell sonnet
```

- Die Zeile beginnt mit „Neues Vorhaben“, danach ein optionaler Zusatz bis 80 Zeichen ohne Doppelpunkt, dann „:“ und ein nicht leerer Text.
- Erkannt in den letzten fünf nicht leeren Zeilen der Antwort und weiter oben, solange sie nicht in einem Code-Zaun steht. Zitatzeichen `>`, Fettdruck und Backticks um die Zeile stören nicht.
- `Modell <fable|opusplan|opus|sonnet|haiku>` irgendwo in der Zeile wählt das Modell.
- Repositories, deren Name als ganzes Wort in der Zeile steht, sind vorausgewählt; die Auswahl trifft der Nutzer.
- Der Knopf unter der Zeile öffnet „Neues Vorhaben“ mit dem Text als Auftrag. Er startet nie selbst und wird nach dem Klick grau. Bis dahin zeigt die Sidebar „wartet auf Wiedereinstieg“.

Stationen einer Umsetzung geben keine Einstiegszeile aus, das sagt ihnen ihre erste Nachricht. Welche Zeilen der Core erkennt, zeigt `cargo run --example handoff-probe -- <Textdatei>`.
