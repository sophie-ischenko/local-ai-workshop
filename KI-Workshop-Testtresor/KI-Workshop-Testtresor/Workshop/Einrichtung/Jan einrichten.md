---
tags: [einrichtung]
---
# Jan einrichten: Fehlersuche und Hintergrund

Die Schritte stehen in [[01 Jan-Projekt einrichten]]. Hier findest du, was du tun kannst, wenn etwas hakt, und warum das Projekt so aufgebaut ist.

**Wichtig:** Die Menüs in Jan können bei dir anders heißen. Nach der Dokumentation hat ein Projekt eigene Unterhaltungen, einen zugewiesenen Assistenten und gemeinsame Dateien.

## Was ein Chunk ist
Jan zerlegt jede hochgeladene Datei in kleine Textstücke (Chunks). Bei jeder Frage sucht es die passendsten Stücke und gibt nur diese dem Modell. Das ist schnell, aber das Modell sieht nie die ganze Datei. Deshalb übersieht es manchmal Dinge, und bei „Fasse alles zusammen“ oder „Summiere alle Zeilen“ kann es lückenhaft werden. Nenne darum in jedem Startsatz den **Dateinamen** und prüfe jede Quelle.

## Wenn etwas hakt
| Was passiert | Was du tust |
| --- | --- |
| Jan nennt Dateien, die es nicht gibt | Prüfe, ob alle Dateien eingelesen wurden. Nenne im Startsatz den Dateinamen |
| Jan ignoriert das Stichwort | Anweisungen kürzen, den Startsatz mit „Anliegen:“ beginnen |
| Antwort auf Englisch oder alles klein | Den Standardtext des Assistenten ganz ersetzen. Der erste Absatz der Anweisungen muss stehen |
| Jan findet eine Datei nicht | Frage: „Zitiere die ersten zwei Sätze aus der Datei <Name>.“ Klappt es nicht, lade die Datei einzeln neu hoch |
| Sehr langsam, Token-Zahl hoch | Werkzeuge im Chat ausschalten, kleineres Modell wählen, neuen Chat beginnen, Anweisungen kürzen |
| Antwort bricht ab | Neuen Chat beginnen oder die Kontextgröße in den Modelleinstellungen erhöhen |
| Das Projekt klappt gar nicht | Hänge die Dateien der Aufgabe direkt im Chat an (+ im Eingabefeld). Stelle in den Einstellungen den Parse Mode auf „Inline“, falls es ihn bei dir gibt, damit der ganze Text im Chat landet |

## Ausweichplan ohne Projekt
Öffne einen normalen Chat. Zeige die Datei im Finder oder Explorer an (Rechtsklick auf die Notiz in Obsidian) und ziehe sie in Jan, oder kopiere den Inhalt in den Chat. Setze den Startsatz der Aufgabe davor. Die Grundregeln aus [[Projekt-Anweisungen]] kannst du als ersten Absatz mitschicken.

## Datenschutz
Alle Dateien sind erfunden. In dein echtes Projekt gehören keine Zugangsdaten, Passwörter oder Daten von Endkundinnen (siehe [[KI-Workshop-Testtresor/Regeln/Was nicht ins Modell gehoert]]). Mit einem lokalen Modell bleiben die Dateien auf deinem Rechner.

Zurück zur [[KI-Workshop-Testtresor/Aufgaben/00 Stempelkarte]].
