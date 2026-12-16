---
tags: [aufgabe]
---
# 06 Zahlen auswerten

**Ort:** beides, nacheinander. **Ziel:** Das Modell rechnet Stunden und Kosten aus, du rechnest gegen.

Du machst diese Aufgabe **zweimal**, mit dem gleichen Auftrag: einmal in Obsidian mit `@`-Verweis auf die Notiz, einmal in Jan mit Verweis auf den Dateinamen. So siehst du direkt, was wo besser klappt.

## So geht's
1. **Material ansehen:** Lies kurz an, worum es geht:
   - [[GIT/local-ai-workshop/testtresor/KI-Workshop-Testtresor/Jan-Dateien/Zeiterfassung Sonnenkorn]]
   - [[KI-Workshop-Testtresor/Kunden/Baeckerei Sonnenkorn/Angebot Sonnenkorn]]
2. **In Obsidian:** Öffne den Chat des Plug-ins, binde `@Zeiterfassung Sonnenkorn` und `@Angebot Sonnenkorn` ein und sende Prompt 1.
3. **In Jan:** Öffne einen **neuen Chat im Projekt** und sende Prompt 2.
4. **Vergleichen:** Trage in der [[Auswertung Jan gegen Obsidian]] ein, welches Werkzeug du bevorzugst, welches schneller war und wo es grobe Fehler gab.

## Prompt 1: Obsidian
```
Werte die Zeiterfassung aus: Stunden pro Tätigkeit, Gesamtstunden, Umrechnung mit 65 € netto pro Stunde, Vergleich mit dem Angebot. Die Tätigkeit „Hosting einrichten“ gehörte nicht zum Angebot, rechne zusätzlich eine Variante ohne sie. Zeige jede Zwischensumme.
```

## Prompt 2: Jan
```
Anliegen: ZAHLEN. Werte die Datei „Zeiterfassung Sonnenkorn“ aus: Stunden pro Tätigkeit, Gesamtstunden, Umrechnung mit 65 € netto pro Stunde, Vergleich mit dem Angebot in der Datei „Angebot Sonnenkorn“. Die Tätigkeit „Hosting einrichten“ gehörte nicht zum Angebot, rechne zusätzlich eine Variante ohne sie. Zeige jede Zwischensumme.
```

> [!note]- Was du erwarten kannst (erst nach dem Versuch öffnen)
> Konzept 3,5 h, Design Startseite 6 h, Umsetzung Oxygen 12,5 h, Abstimmung 3 h, Torten-Formular 5,5 h, Mobile Optimierung 5,5 h, Korrekturen 3,5 h, Hosting einrichten 2 h. Zusammen 41,5 Stunden, das sind 2.697,50 € und damit 397,50 € über der Pauschale von 2.300 €. Ohne Hosting sind es 39,5 Stunden, 2.567,50 € und 267,50 € darüber. Kleine Modelle verrechnen sich bei Tabellen gern. Bei Jan kommt dazu: Die Suche liefert nur Stücke der Tabelle, es können Zeilen fehlen.

## Prüfen
- [ ] Ich habe mindestens zwei Zwischensummen nachgerechnet.
- [ ] Die Gesamtstunden stimmen (41,5).
- [ ] Die Variante ohne Hosting wurde getrennt gerechnet.
- [ ] Ich habe die Auswertung ausgefüllt.

Weiter: [[GIT/local-ai-workshop/testtresor/KI-Workshop-Testtresor/KI-Workshop-Testtresor/Workshop/Aufgaben/00 Stempelkarte]]
