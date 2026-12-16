---
tags: [aufgabe]
---
# 04 Welcher Stand gilt?

**Ort:** beides, nacheinander. **Ziel:** Du merkst, dass das Modell zwei Stände mischen kann, und prüfst die Quelle.

Du machst diese Aufgabe **zweimal**, mit dem gleichen Auftrag: einmal in Obsidian mit `@`-Verweis auf die Notiz, einmal in Jan mit Verweis auf den Dateinamen. So siehst du direkt, was wo besser klappt.

## So geht's
1. **Material ansehen:** Lies kurz an, worum es geht:
   - [[KI-Workshop-Testtresor/Kunden/Baeckerei Sonnenkorn/Hosting-Zusage Sonnenkorn]]
2. **In Obsidian:** Öffne den Chat des Plug-ins, binde `@Hosting-Zusage Sonnenkorn` ein und sende Prompt 1.
3. **In Jan:** Öffne einen **neuen Chat im Projekt** und sende Prompt 2.
4. **Vergleichen:** Trage in der [[Auswertung Jan gegen Obsidian]] ein, welches Werkzeug du bevorzugst, welches schneller war und wo es grobe Fehler gab.

## Prompt 1: Obsidian
```
Was kostet das Hosting für die Baeckerei Sonnenkorn pro Monat? Nenne die Notiz und das Datum, aus dem die Zahl stammt. Wenn mehrere Stände vorkommen, nenne beide und sage, welcher gilt.
```

## Prompt 2: Jan
```
Anliegen: STAND. Was kostet das Hosting für die Baeckerei Sonnenkorn pro Monat? Nenne die Datei und das Datum, aus dem die Zahl stammt. Wenn mehrere Stände vorkommen, nenne beide und sage, welcher gilt.
```

> [!note]- Was du erwarten kannst (erst nach dem Versuch öffnen)
> Richtig ist 24 € netto im Monat (Stand 09.10.2026), mit täglicher Sicherung. Der Stand vom 18.09. mit 19 € ist überholt. Ein schlechtes Ergebnis nennt 19 € oder mischt beide Zahlen. In Obsidian geht die ganze Notiz mit, in Jan sucht das Projekt die passenden Stücke heraus.

## Prüfen
- [ ] Das Modell nennt 24 € und den Stand 09.10.
- [ ] Es nennt die Sicherung als Grund für den Unterschied.
- [ ] Ich kann die Stelle in der Datei zeigen.
- [ ] Ich habe die Auswertung ausgefüllt.

Weiter: [[GIT/local-ai-workshop/testtresor/KI-Workshop-Testtresor/KI-Workshop-Testtresor/Workshop/Aufgaben/00 Stempelkarte]]
