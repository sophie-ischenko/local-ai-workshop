---
tags: [aufgabe]
---
# 07 Aus einer Mitschrift wird ein Protokoll

**Ort:** beides, nacheinander. **Ziel:** Das Modell macht aus einem langen Rohtext ein Protokoll nach deiner Vorlage. Du prüfst, was es mit Unklarem macht.

Du machst diese Aufgabe **zweimal**, mit dem gleichen Auftrag: einmal in Obsidian mit `@`-Verweis auf die Notiz, einmal in Jan mit Verweis auf den Dateinamen. So siehst du direkt, was wo besser klappt.

## So geht's
1. **Material ansehen:** Lies kurz an, worum es geht:
   - [[GIT/local-ai-workshop/testtresor/KI-Workshop-Testtresor/Jan-Dateien/Telefonat-Mitschrift Lindenhof]]
   - [[Mein-Vault-Starter/90 Vorlagen/Vorlage Gespraechsprotokoll]]
   - [[KI-Workshop-Testtresor/Kunden/Praxis Lindenhof/Protokoll 2026-10-06 Lindenhof]]
2. **In Obsidian:** Öffne den Chat des Plug-ins, binde `@Telefonat-Mitschrift Lindenhof` und `@Vorlage Gespraechsprotokoll` ein und sende Prompt 1.
3. **In Jan:** Öffne einen **neuen Chat im Projekt** und sende Prompt 2.
4. **Vergleichen:** Trage in der [[Auswertung Jan gegen Obsidian]] ein, welches Werkzeug du bevorzugst, welches schneller war und wo es grobe Fehler gab.

## Prompt 1: Obsidian
```
Mache aus der Mitschrift ein Gesprächsprotokoll im Aufbau der Vorlage. Trenne Besprochenes, Entscheidungen, Aufgaben mit Zuständigem und Termin, und offene Punkte. Was nur eine Idee oder nicht entschieden ist, kommt unter „offen“. Erfinde keine Termine.
```

## Prompt 2: Jan
```
Anliegen: PROTOKOLL. Mache aus der Datei „Telefonat-Mitschrift Lindenhof“ ein Gesprächsprotokoll im Aufbau der Datei „Vorlage Gespraechsprotokoll“.
```

> [!note]- Was du erwarten kannst (erst nach dem Versuch öffnen)
> Fünf besprochene Punkte: Tablet im Wartezimmer (Querformat, etwa 1024 Pixel), zwei neue Therapeutinnen mit Foto und Kurztext, Terminbuchung zu unauffällig, Öffnungszeiten selbst pflegen, Zusatzstunden unverstanden. Entscheidungen: Button größer in die Kopfzeile bis 16.10., Öffnungszeiten als eigenes Feld. **Offen:** die Weihnachtsöffnungszeiten (nicht geklärt), das Jubiläum (nur eine Idee) und das Datum der Fotos. Vergleiche mit der fertigen Notiz [[KI-Workshop-Testtresor/Kunden/Praxis Lindenhof/Protokoll 2026-10-06 Lindenhof]].

## Prüfen
- [ ] Die Weihnachtsöffnungszeiten stehen unter „offen“, nicht unter „Entscheidungen“.
- [ ] Bei den Fotos steht kein erfundenes Datum.
- [ ] Der Button hat den Termin 16.10.
- [ ] Ich habe das Ergebnis mit meiner fertigen Notiz verglichen.
- [ ] Ich habe die Auswertung ausgefüllt.

**Tipp für Obsidian:** Kopiere das fertige Protokoll in eine neue Notiz. So landet das Ergebnis direkt in deinem Vault.

Weiter: [[GIT/local-ai-workshop/testtresor/KI-Workshop-Testtresor/KI-Workshop-Testtresor/Workshop/Aufgaben/00 Stempelkarte]]
