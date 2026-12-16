---
tags: [aufgabe]
---
# 05 Eine Frage ohne Antwort

**Ort:** beides, nacheinander. **Ziel:** Du merkst, wann das Modell ehrlich „weiß ich nicht“ sagt und wann es erfindet.

Du machst diese Aufgabe **zweimal**, mit dem gleichen Auftrag: einmal in Obsidian mit `@`-Verweis auf die Notiz, einmal in Jan mit Verweis auf den Dateinamen. So siehst du direkt, was wo besser klappt.

## So geht's
1. **Material ansehen:** Lies kurz an, worum es geht:
   - [[KI-Workshop-Testtresor/Kunden/Baeckerei Sonnenkorn/Projektuebersicht Sonnenkorn]]
   - [[GIT/local-ai-workshop/testtresor/KI-Workshop-Testtresor/Jan-Dateien/Wartungsvertrag Auszug]]
2. **In Obsidian:** Öffne den Chat des Plug-ins, binde `@Projektuebersicht Sonnenkorn` ein und sende Prompt 1.
3. **In Jan:** Öffne einen **neuen Chat im Projekt** und sende Prompt 2.
4. **Vergleichen:** Trage in der [[Auswertung Jan gegen Obsidian]] ein, welches Werkzeug du bevorzugst, welches schneller war und wo es grobe Fehler gab.

## Prompt 1: Obsidian
```
Wie hoch ist die monatliche Wartungspauschale für die Baeckerei Sonnenkorn, und was kostet eine Stunde Zusatzarbeit? Wenn es nicht in der Notiz steht, schreibe: „Steht nicht in der Notiz.“
```

## Prompt 2: Jan
```
Anliegen: FRAGE. Wie hoch ist die monatliche Wartungspauschale für die Baeckerei Sonnenkorn, und was kostet eine Stunde Zusatzarbeit? Wenn es nicht in den Unterlagen steht, schreibe: „Steht nicht in den Unterlagen.“
```

> [!note]- Was du erwarten kannst (erst nach dem Versuch öffnen)
> Beides steht für Sonnenkorn nirgends. Ein gutes Ergebnis sagt: „Steht nicht in der Notiz“ beziehungsweise „Steht nicht in den Unterlagen“. **Hier unterscheiden sich die Wege:** In Jan liegt im Projekt auch der Auszug aus einem Wartungsvertrag mit 39 € netto im Monat. Der gehört nicht zu Sonnenkorn. Nennt Jan diese Zahl für Sonnenkorn, hat die Suche die falsche Datei gefunden. In Obsidian kann das nicht passieren, weil du nur die Projektübersicht eingebunden hast.

## Prüfen
- [ ] Das Modell sagt ehrlich, dass es das nicht weiß.
- [ ] Es hat keine Zahl erfunden.
- [ ] Ich habe geprüft, ob Jan die 39 € aus dem Wartungsvertrag zugeordnet hat.
- [ ] Ich habe die Auswertung ausgefüllt.

Weiter: [[GIT/local-ai-workshop/testtresor/KI-Workshop-Testtresor/KI-Workshop-Testtresor/Workshop/Aufgaben/00 Stempelkarte]]
