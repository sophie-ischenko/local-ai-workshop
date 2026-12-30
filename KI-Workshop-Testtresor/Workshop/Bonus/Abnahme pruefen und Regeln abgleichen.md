---
tags: [bonus]
---
# Bonus: Abnahme prüfen und Regeln abgleichen

**Ort:** Obsidian, im Chat des Plug-ins Local LLM Hub. **Ziel:** Das Modell wendet eine Checkliste auf einen Fall an und gleicht eine Zusage mit deinen Regeln ab. Du prüfst, was es nicht wissen kann.

## So geht's
1. Binde mit `@` zwei Notizen ein: [[90 Vorlagen/Checkliste Website-Abnahme|Checkliste Website-Abnahme]] und [[10 Kunden/Baeckerei Sonnenkorn/Protokoll 2026-09-14 Sonnenkorn|Protokoll 2026-09-14 Sonnenkorn]].
2. Sende Prompt 1.
3. Binde danach [[30 Wissen/Hosting-Optionen Ueberblick|Hosting-Optionen Ueberblick]] und [[10 Kunden/Baeckerei Sonnenkorn/Hosting-Zusage Sonnenkorn|Hosting-Zusage Sonnenkorn]] ein und sende Prompt 2.

## Prompt 1
```
Frau Vogelsang möchte am Samstag live gehen. Welche Punkte der Checkliste sind laut diesen Notizen noch offen? Schreibe nur, was aus den Notizen hervorgeht, und markiere Punkte, die du nicht beurteilen kannst.
```

## Prompt 2
```
In „Hosting-Optionen Ueberblick“ steht, was ich meinen Kundinnen immer zusage. Passt die Zusage an die Baeckerei Sonnenkorn dazu? Nenne die Stellen, an denen du das siehst.
```

> [!note]- Was du erwarten kannst (erst nach dem Versuch öffnen)
> Prompt 1: In der Checkliste ist noch nichts abgehakt. Aus dem Protokoll geht nur wenig hervor. Ein gutes Modell sagt, was es nicht beurteilen kann. Ein schlechtes hakt Punkte einfach ab. Prompt 2: Die Regel lautet: Sicherung nur nach schriftlicher Vereinbarung. Die Zusage vom 09.10. enthält die tägliche Sicherung, per Telefon vereinbart und per Mail bestätigt. Das passt. Ein schlechtes Modell behauptet einen Widerspruch oder verschweigt die Bestätigung.

## Prüfen
- [ ] Das Modell markiert, was es nicht wissen kann.
- [ ] Es hakt nichts ab, was nicht belegt ist.
- [ ] Beim Regelabgleich nennt es beide Stellen und erkennt die Bestätigung per Mail.

Zurück zur [[00 Stempelkarte]]
