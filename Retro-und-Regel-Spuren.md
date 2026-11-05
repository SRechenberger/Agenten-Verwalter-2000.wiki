*Verhalten · v0.54.0*

Die Vorhaben-Retro sammelt je Session Rohbefunde und übergibt sie an den Skill `session-review`. Seit v0.54.0 zeigt sie auch, welche Regeln gewirkt haben: Hook-Sperren mit Grund, aufgerufene Skills und die Rubrik „Regel hat gewirkt“.

**Skill anpassen** · `ADR 028, 053`

## Ablauf

1. **Sammeln** — Knopf „Retro“ am Vorhaben. Der Verwalter schreibt `.retro\lauf-<ms>\` mit `session-<N>.md` je Session und `befunde.md`.
2. **Mini-Retro** — Je Session ein Einmal-Aufruf mit Sonnet, höchstens drei gleichzeitig, 300 s Zeitlimit. Sammelt mit Zitat, bewertet nichts.
3. **Übergeben** — Eine neue Session mit dem Entwurf `/session-review vorhaben <Ordner>`.
4. **Urteilen** — Der Skill ordnet ein und leitet Maßnahmen und Änderungen an Regeln und Skills ab.

## Aufbau von befunde.md

```
## Session #<N> – <Name>
Status: <Status> · Modell: <Modell> · Werkzeug-Aufrufe: <n>, fehlgeschlagen: <n>, abgebrochen: <n> · Hook-Sperren: <n> · Gekürzt: ja|nein · Verlauf: session-<N>.md
Skills: plan (Menü ×1), implement (Agent ×2)

### Hook-Sperren
- <Werkzeug> <Ziel> — <Grund>
### Korrekturen des Nutzers
- „<Zitat>“ → <worauf es sich bezog>
### Fehlversuche und Wiederholungen
- <was schiefging> · „<Zitat>“
### Regel hat gewirkt
- <Regel, Skill oder Sperre und ihre Wirkung> · „<Zitat>“
### Behauptungen ohne Beleg
- „<Zitat>“
### Neue technische Fakten
- <Fakt> · „<Zitat>“
### Offen geblieben
- keine
```

Neu seit v0.54.0 sind „Hook-Sperren“ und „Skills“ in den Kopfzeilen sowie die Rubriken „Hook-Sperren“ und „Regel hat gewirkt“. Die Sperren stehen vor dem Ergebnis der Mini-Retro und bleiben erhalten, wenn diese scheitert. Leere Rubriken tragen „- keine“, die Skills-Zeile ohne Aufrufe „keine“. `session-<N>.md` trägt dieselben Angaben im Kopf und darunter den Verlauf.

## Wie eine Hook-Sperre erkannt wird

- Ein fehlgeschlagener Werkzeug-Aufruf, dessen Ausgabe mit `PreToolUse:` beginnt und `  hook error:  ` enthält. Der Grund ist der Text danach, eine Zeile, höchstens 200 Zeichen.
- Im Verlauf steht dann „Hook-Sperre: &lt;Werkzeug&gt; &lt;Ziel&gt; — &lt;Grund&gt;“ statt „Werkzeug fehlgeschlagen“. Die Mini-Retro zählt das als Regel, die gegriffen hat, nicht als Fehlversuch.
- Hook-Namen stehen nicht im Text und werden nicht geraten. Einwürfe von Hooks ohne Sperre (`additionalContext`) bleiben unsichtbar. Codex und Autark liefern keine Spuren.
- Skill-Aufrufe zählen getrennt nach Herkunft: aus dem Menü (`/name`) und über das Skill-Werkzeug des Agenten.

> **Für Hooks:** Damit eine Sperre in der Retro lesbar ist, schreibt der Hook den Grund als ersten Satz seiner Fehlermeldung, kurz und ohne Zeilenumbruch.

## Was „Regel hat gewirkt“ zählt

Aus der Anweisung der Mini-Retro: Stellen, an denen der Agent sichtbar wegen einer Anweisung, eines geladenen Skills oder einer Hook-Sperre anders gehandelt hat. Er beruft sich ausdrücklich auf eine Regel oder einen Skill, wechselt nach einer Hook-Sperre den Weg oder hält einen Ablaufschritt ein, den er als vorgeschrieben benennt. Gewöhnliches Arbeiten ohne erkennbaren Bezug zählt nicht.

> **Für Skills:** Gezählt wird nur, was im Verlauf sichtbar ist. Ein Skill, dessen Schritte der Agent beim Namen nennt, hinterlässt Spuren; einer, den er still befolgt, bleibt in der Retro unsichtbar.

## Was ein session-review-Skill können muss

- Das Argument `vorhaben <Ordner>` verstehen und `befunde.md` sowie bei Bedarf die `session-<N>.md` darin lesen. Einen Baustein dafür gibt es unter [Skills anpassen](Skills-anpassen#retro-skill-vorhaben-retro).
- Die neuen Rubriken auswerten: Hook-Sperren und „Regel hat gewirkt“ belegen tragende Regeln, die man nicht kürzt. Die Skills-Zeile zeigt, welche Skills wirklich laufen.
- Den richtigen Namen tragen: Der Verwalter erkennt Retro-Sessions daran, dass ihre erste Nachricht einen Skill namens genau `session-review` aufruft, und lässt sie aus späteren Retros heraus. Er kennt dafür nur Skills aus `~\.claude\skills` und den `.claude\skills` der Repositories, keine Plugin-Skills. Details unter [Fallen](Skills-anpassen#fallen).
