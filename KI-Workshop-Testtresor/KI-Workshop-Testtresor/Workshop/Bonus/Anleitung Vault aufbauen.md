# Einen eigenen Vault aufbauen, Schritt für Schritt

> **Bonus.** Diese Notiz ist für später und gehört nicht zu den Stempelkarten-Aufgaben.

Du brauchst dafür etwa 20 Minuten. Alles hier lässt sich später ändern.

## 1. Vault anlegen
1. Obsidian öffnen und unten links auf das Tresor-Symbol klicken, dann **Neuen Tresor erstellen**.
2. Einen Namen vergeben, zum Beispiel `Mein Vault`, und einen Speicherort wählen.
3. Tipp: Lege den Vault **nicht** in einen Cloud-Ordner, wenn Kundennamen darin vorkommen. Wenn du ihn doch synchronisierst, prüfe vorher, wohin die Daten gehen.

**Oder:** Entpacke die Datei `Mein-Vault-Starter.zip` und öffne den Ordner über **Ordner als Tresor öffnen**. Dann sind die Ordner und Vorlagen schon da.

## 2. Ordner anlegen
Lege die sieben Ordner aus der Notiz `00 Start hier` im Mein-Vault-Starter an: Rechtsklick in die Dateiliste, **Neuer Ordner**. Die Nummern vorne sorgen für die feste Reihenfolge.

## 3. Das Plug-in „Vorlagen“ einschalten
1. Einstellungen (Zahnrad unten links), **Core-Plugins**.
2. Den Schalter bei **Vorlagen** einschalten.
3. In den Einstellungen von Vorlagen bei **Vorlagenordner** `90 Vorlagen` eintragen.
4. Optional: bei **Datumsformat** `YYYY-MM-DD` lassen.

## 4. Vorlage einfügen
1. Eine neue Notiz anlegen.
2. Befehlspalette öffnen (Cmd+P auf dem Mac, Strg+P unter Windows).
3. „Vorlagen: Vorlage einfügen“ tippen und eine Vorlage wählen.
4. Platzhalter wie `{{date}}` (Datum), `{{time}}` (Uhrzeit) und `{{title}}` (Notizname) werden beim Einfügen ersetzt.

**Tipp:** Unter Einstellungen, **Tastenkombinationen**, suchst du „Vorlage einfügen“ und legst dir eine eigene Tastenkombination an.

## 5. Properties nutzen
Die Zeilen oben zwischen den Strichen heißen Properties:

```
---
kunde: Baeckerei Sonnenkorn
datum: 2026-12-15
status: laufend
tags: [protokoll]
---
```
Obsidian zeigt sie als Formular. Die Vorlagen in `90 Vorlagen` bringen sie schon mit.

## 6. Notizen verknüpfen
Tippe `[[` und den Anfang eines Notiznamens, um zu verlinken. In jeder Projektübersicht stehen Links auf Protokolle und Angebot. So findest du alles von einer Stelle aus.

## 7. Der Wochenrhythmus
- Neues landet im `00 Posteingang`.
- Einmal pro Woche sortierst du den Posteingang leer: verschieben, verlinken, Properties setzen.
- Freitags schreibst du den Wochenrückblick mit der Vorlage.
Das dauert zehn Minuten und spart dir später das lange Suchen.

## 8. Datenschutz im Vault
- Keine Passwörter und Zugangsdaten in Notizen. Dafür gibt es einen Passwortmanager.
- Wenn ein Modell eine Notiz lesen soll, binde nur diese Notiz ein, nicht den ganzen Vault.
- Lokale Modelle schicken nichts ins Netz. Cloud-Modelle schon. Prüfe, was du verwendest.

## 9. Mit dem Modell arbeiten
Ein Vault mit Struktur macht das Prompten leichter: Du markierst eine Notiz oder einen Absatz und rufst einen **Slash-Befehl** auf. Die Befehle stehen in [[Mein-Vault-Starter/Slash-Befehle Bibliothek]].
