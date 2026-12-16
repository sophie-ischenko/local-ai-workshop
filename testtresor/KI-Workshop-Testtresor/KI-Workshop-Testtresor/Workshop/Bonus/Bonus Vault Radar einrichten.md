# Bonus: Vault Radar mit dem Local LLM Helper einrichten

> **Bonus.** Diese Notiz ist für später und gehört nicht zu den Stempelkarten-Aufgaben.

Fundament Studio · Anleitung zum Ausprobieren in Ruhe · Stand Dezember 2026

Hallo, schön, dass du noch einen Schritt weitergehen magst. Diese Anleitung ist ein Bonus. Du brauchst sie nicht, um im Workshop mitzukommen. Sie zeigt dir, wie du das Plug-in **Local LLM Helper** einrichtest und damit **Vault Radar** nutzt.

## Warum ich dir Vault Radar zeige

Vault Radar schaut sich deine zuletzt geänderten Notizen an und fasst zusammen, was darin als Nächstes wichtig ist. Zu jeder Aussage zeigt es die Notiz, aus der sie stammt, du kannst also alles selbst nachprüfen. Zwei Dinge machen es für mich besonders:

1. **Es kann täglich mitlaufen.** Du schreibst deine Notizen wie sonst auch, und Vault Radar sammelt im Hintergrund, was sich geändert hat: offene Zusagen, Termine, Rückfragen. Du musst nichts dafür tun, außer morgens einen Blick auf die Karten zu werfen. Die täglichen Läufe sind zu Beginn aus. Du schaltest sie selbst ein, wenn du das möchtest.
2. **Es zeigt Zusammenhänge als Bild.** Mit **Map it** wird aus einer Karte eine Canvas-Datei in Obsidian: Notizen als Kästchen, Verbindungen als Linien. So siehst du auf einen Blick, welcher Kunde, welches Projekt und welche Entscheidung zusammengehören, auch wenn du sie nie miteinander verlinkt hast. Gerade wenn ein Vault gewachsen ist, finde ich das hilfreicher als jede Liste.

**Was du dafür brauchst:** Obsidian, einen Vault mit einigen Notizen (am besten der Test-Tresor oder dein eigener Vault) und einen laufenden Modell-Server, bei uns Jan mit dem Local API Server.

**Wichtig vorab:** Diese Anleitung stützt sich auf die Beschreibung des Plug-ins und auf deine Rückmeldung zu den Einstellungen. Ich habe sie nicht selbst in Obsidian mit Jan durchgeklickt. Wenn Menüs anders heißen, nimm das, was bei dir dort steht.

## Schritt 1: Plug-in installieren
1. Obsidian öffnen, Einstellungen, **Community-Plug-ins**, Durchsuchen.
2. Nach **Local LLM Helper** suchen (Autor manimohans), installieren und aktivieren.
3. Achte darauf, dass du den **Local LLM Helper** nimmst und nicht den **Local LLM Hub**. Beide heißen fast gleich, sind aber zwei verschiedene Plug-ins. Beide dürfen parallel installiert sein.

## Schritt 2: Jan als Server bereitstellen
1. In Jan das Chat-Modell laden und den **Local API Server** starten. Die Adresse ist `http://127.0.0.1:1337`.
2. Für die Suche nach Zusammenhängen brauchst du zusätzlich ein **Embedding-Modell** in Jan. Lade es dort ebenfalls herunter, damit der Server es anbieten kann.
3. Prüfe im Terminal, ob der Server antwortet (siehe Notiz `Local LLM Hub einrichten`, Abschnitt zum Terminal-Test).

## Schritt 3: Plug-in einstellen
1. Einstellungen, **Local LLM Helper**.
2. Als Server-Adresse trägst du `http://127.0.0.1:1337` ein, **ohne `/v1` am Ende**. Das Plug-in ergänzt den Rest selbst.
3. **API-Schlüssel:** Das Feld bleibt leer. Falls dort schon ein Wert vorausgefüllt ist, nimm ihn heraus.
4. **Chat-Modell:** Du musst den Namen nicht abtippen. Klicke auf das Aktualisieren-Symbol oder den Knopf zum Abrufen der Modelle (**Fetch**). Das Plug-in holt die Liste direkt von Jan. Wähle dann das Chat-Modell aus der Liste.
5. **Embedding-Modell:** Dasselbe Vorgehen: Modelle abrufen und das Embedding-Modell aus der Liste wählen. Trage beide Modelle ein, Chat und Embedding, damit auch das Chatten mit mehreren Notizen und die Suche nach Ähnlichem funktionieren.
6. Wenn die Liste leer bleibt, läuft der Server in Jan nicht oder die Adresse stimmt nicht. Schau dann zuerst in Jan nach.

## Schritt 4: Die Persona einstellen
Das Plug-in bringt eine voreingestellte Persona mit, den **Office Assistant**. Eine Persona ist die Rolle, aus der das Modell antwortet. Trage dort diesen Prompt ein, er ersetzt den bisherigen Text:

```
Approach requests as an organized executive assistant. Always respond in German unless explicitly asked to use another language. Identify the desired outcome, extract commitments, dates, owners, dependencies, and follow-ups, and present next actions clearly. Preserve exact names and dates, highlight ambiguities, and never invent scheduling details or claim an action was taken.
```

Was dieser Prompt dem Modell sagt, in deinen Worten: Sei eine ordentliche Assistentin. Antworte immer auf Deutsch, außer ich verlange etwas anderes. Finde heraus, was gewünscht ist, und ziehe Zusagen, Termine, Zuständige, Abhängigkeiten und Nachfragen heraus. Behalte Namen und Daten genau bei, weise auf Unklares hin und erfinde keine Termine. Behaupte nie, etwas sei schon erledigt.

Ich habe nicht gesehen, an welcher Stelle im Plug-in die Persona eingestellt wird. Schau in den Einstellungen nach einem Bereich Persona, Prompt oder Assistent. Wenn du ihn nicht findest, schreib mir die Namen der Bereiche, dann passen wir diese Anleitung an.

## Schritt 5: Vault Radar benutzen
1. Befehlspalette öffnen (Cmd+P auf dem Mac, Strg+P unter Windows).
2. **Vault Radar: Open** wählen.
3. Auf **Run now** klicken.
4. Warte, bis die Karten erscheinen. Jede Karte zeigt eine Auffälligkeit und nennt die Notizen, aus denen sie stammt.
5. Klicke eine Quelle an, um die Notiz zu öffnen, oder wähle **Chat with sources**, um mit genau diesen Quellen weiterzufragen.

## Schritt 6: Zusammenhänge als Bild ansehen
1. Wähle auf einer Karte **Map it** und bestätige die Nachfrage.
2. Das Plug-in legt eine Canvas-Datei im Ordner `Vault Radar Maps` an. Öffne sie wie eine normale Notiz.
3. Du siehst die beteiligten Notizen als Kästchen mit Verbindungen. Verschiebe sie, klicke hinein, öffne die Notizen dahinter. Eine Verbindung ist ein Hinweis, kein Beweis. Lies die Notizen, bevor du daraus etwas schließt.

## Schritt 7 (optional): Täglich mitlaufen lassen
Wenn du Vault Radar einige Tage von Hand genutzt hast und die Karten für dich brauchbar sind, kannst du in den Einstellungen die täglichen Läufe einschalten. Das Plug-in verlangt dafür deine ausdrückliche Zustimmung. Jan muss zu dem Zeitpunkt laufen und das Modell geladen sein, sonst gibt es keine Karten. Ob der Lauf bei geschlossenem Jan sauber ausfällt, habe ich nicht geprüft.

## Was Vault Radar tut und was nicht
- Es liest eine begrenzte Menge zuletzt geänderter Markdown-Notizen. Nach dem ersten Lauf werden nur noch geänderte Notizen geschickt.
- Es **ändert nie** eine Notiz.
- Automatische Läufe sind aus, bis du sie einschaltest.
- **Map it** legt nur eine lokale Canvas-Datei an, nachdem du bestätigt hast. Dafür wird nichts ans Modell geschickt.

## Datenschutz
- Eine lokale Adresse allein macht ein Modell nicht privat. Wenn du eine entfernte Adresse einträgst, können Notizinhalte dein Gerät verlassen. Mit Jan auf `127.0.0.1` bleibt alles auf deinem Rechner.
- Keine Zugangsdaten, Passwörter oder Daten von Endkundinnen in Notizen, die du dem Modell gibst.

## Wenn etwas hakt
| Was passiert | Was du tust |
| --- | --- |
| Die Modellliste bleibt leer | Läuft der Local API Server in Jan? Adresse ohne `/v1` und ohne Leerzeichen prüfen, im Terminal testen |
| Fehler bei der Verbindung | Server in Jan neu starten, Adresse prüfen, Feld für den API-Schlüssel leer lassen |
| Antwort bricht nach zwei Minuten ab | Weniger Notizen geändert halten, kleineres Modell in Jan laden |
| Die Karten sind leer | Ändere eine Notiz im Vault und starte Run now noch einmal. Radar liest nur zuletzt geänderte Notizen |
| Keine Zusammenhänge oder Fehler beim Embedding | Ist das Embedding-Modell in Jan geladen und im Plug-in eingetragen? |
| Antworten kommen auf Englisch | Prüfe, ob der Persona-Prompt aus Schritt 4 eingetragen ist |

## Prüfe immer selbst
Radar liefert Hinweise mit Quellen, keine Wahrheit. Öffne die Quelle und lies nach, bevor du etwas weitergibst oder einen Termin einträgst. Das Modell formuliert, du urteilst.
