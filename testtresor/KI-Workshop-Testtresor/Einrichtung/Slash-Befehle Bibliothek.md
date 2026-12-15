# Slash-Befehle Bibliothek

Ein Slash-Befehl ist ein gespeicherter Prompt. Du markierst einen Text, tippst im Chat `/` und den Namen, und das Modell bekommt genau diese eine Aufgabe. Das ist kürzer, schneller und besser wiederholbar als jedes Mal neu zu schreiben.

Zehn Befehle zum Kopieren stehen unten. Du musst nicht alle anlegen. Fang mit zwei oder drei an, die du wirklich brauchst.

## Einrichten (einmalig)
1. In Obsidian die Einstellungen öffnen, **Community-Plug-ins** einschalten, nach **Local LLM Hub** suchen, installieren und aktivieren.
2. In den Einstellungen des Plug-ins das Framework **LM Studio** wählen, als Adresse `http://127.0.0.1:1337` eintragen, die Modelle abrufen, dein Jan-Modell wählen und die Verbindung prüfen. Fehlt etwas, probiere die Adresse mit `/v1` am Ende.
3. In Jan vorher den **Local API Server** starten und das Modell laden.

## Einen Befehl anlegen
1. Einstellungen des Plug-ins, Bereich **Slash-Befehle**, Hinzufügen.
2. Im Dialog **Slash-Befehl erstellen** füllst du aus:
   - **Befehlsname:** das Wort nach dem `/`, zum Beispiel `antwort`.
   - **Beschreibung:** ein kurzer Satz, den du in der Auswahl siehst.
   - **Prompt-Vorlage:** der Text unten. `{selection}` ist dein markierter Text, `{content}` die ganze aktuelle Notiz.
   - **Vault-Tools:** auf **Aus** stellen. Der Befehl bekommt dann nur den Text, den du ihm gibst. Das ist schneller und sicherer.
   - **Skill:** bleibt auf „Keep current skills“.
3. Auf **Erstellen** klicken.

## Einen Befehl benutzen
1. Text in einer Notiz markieren.
2. Den Chat des Plug-ins öffnen. Der markierte Text wird als `{selection}` eingefügt.
3. `/` tippen, den Befehl wählen, absenden.
4. **Immer prüfen**, bevor du etwas weitergibst: Zahlen, Zusagen, Namen.

**Tipp:** Wenn der Chat langsam ist, hilft ein kürzerer markierter Text oder ein kleineres Modell in Jan.


## 1. /antwort
**Wofür:** Eine verärgerte oder heikle Kundenmail beantworten.
**Befehlsname:** `antwort`
**Beschreibung:** Freundliche Antwort auf eine Kundennachricht
**Platzhalter:** {selection}: Kundennachricht plus deine Stichpunkte, was du antworten willst.

```
Antworte auf Deutsch. Schreibe eine ruhige, freundliche Antwort in höchstens sechs Sätzen auf diese Kundennachricht. Beginne mit der Lösung, danach kommt die Begründung. Erfinde keine Zusagen, Preise oder Termine, die nicht in der Nachricht oder in meinen Stichpunkten stehen.

{selection}
```


## 2. /kurz
**Wofür:** Lange Notizen schnell erfassen.
**Befehlsname:** `kurz`
**Beschreibung:** Drei Stichpunkte
**Platzhalter:** {content}: die ganze aktuelle Notiz.

```
Antworte auf Deutsch. Fasse die folgende Notiz in genau drei Stichpunkten zusammen. Nimm nur, was dasteht, und erfinde nichts.

{content}
```


## 3. /protokoll
**Wofür:** Nach dem Telefonat die Stichpunkte sortieren.
**Befehlsname:** `protokoll`
**Beschreibung:** Rohe Notizen in ein Protokoll
**Platzhalter:** {selection}: deine Stichpunkte aus dem Gespräch.

```
Antworte auf Deutsch. Mache aus diesen rohen Gesprächsnotizen ein Protokoll mit den Überschriften „Besprochen“, „Entscheidungen“ und „Aufgaben“. Aufgaben als Checkliste mit „Ich:“ oder „Kundin:“ davor. Nimm nur, was in den Notizen steht. Wenn etwas unklar ist, schreibe „unklar:“ davor.

{selection}
```


## 4. /ton
**Wofür:** Einen Entwurf an deinen Ton anpassen.
**Befehlsname:** `ton`
**Beschreibung:** In meinem Ton umschreiben
**Platzhalter:** {selection}: der Text, den du glätten willst.

```
Antworte auf Deutsch. Schreibe den folgenden Text so um, dass er warm, direkt und ruhig klingt. Kurze, klare Sätze, keine Floskeln, keine Ausrufezeichen. Inhalt und Zahlen bleiben unverändert.

{selection}
```


## 5. /aufgaben
**Wofür:** Aus Protokoll oder Mail eine To-do-Liste machen.
**Befehlsname:** `aufgaben`
**Beschreibung:** Nur die Aufgaben herausziehen
**Platzhalter:** {content}: die ganze Notiz.

```
Antworte auf Deutsch. Ziehe aus dem folgenden Text alle Aufgaben heraus und schreibe sie als Checkliste mit „- [ ]“. Schreibe dazu, wer die Aufgabe hat und bis wann, wenn das im Text steht. Wenn es nicht im Text steht, schreibe nichts dazu.

{content}
```


## 6. /lesbar
**Wofür:** Fachtext oder Fehlermeldung in verständliche Sprache bringen.
**Befehlsname:** `lesbar`
**Beschreibung:** Technik für die Kundin erklären
**Platzhalter:** {selection}: Fachtext oder Fehlermeldung.

```
Antworte auf Deutsch. Erkläre den folgenden Text so, dass eine Kundin ohne technisches Wissen ihn versteht. Kurze Sätze, keine Fachbegriffe, oder wenn nötig mit einem Halbsatz erklärt. Ein Beispiel aus dem Alltag, wenn es hilft. Der Inhalt darf sich nicht ändern.

{selection}
```


## 7. /pruefen
**Wofür:** Eine Mail oder ein Angebot vor dem Absenden gegenlesen lassen.
**Befehlsname:** `pruefen`
**Beschreibung:** Text auf Zusagen und Zahlen prüfen
**Platzhalter:** {selection}: Mail oder Angebot, ohne Zugangsdaten.

```
Antworte auf Deutsch. Prüfe den folgenden Text und liste auf: 1. alle Zahlen, Preise und Termine, die vorkommen, 2. alle Zusagen, die gemacht werden, 3. alles, was unklar oder widersprüchlich ist. Verändere den Text nicht und erfinde nichts.

{selection}
```


## 8. /rueckfragen
**Wofür:** Erstgespräch und Angebot vorbereiten.
**Befehlsname:** `rueckfragen`
**Beschreibung:** Rückfragen an die Kundin formulieren
**Platzhalter:** {selection}: die Anfrage der Kundin.

```
Antworte auf Deutsch. Lies die folgende Anfrage und schreibe die fünf wichtigsten Rückfragen auf, die ich stellen sollte, bevor ich ein Angebot mache. Frage nach Umfang, Zeitplan, Inhalten, Technik und Budget, soweit das nicht schon dasteht. Erfinde keine Antworten.

{selection}
```


## 9. /titel
**Wofür:** Betreff für eine Mail oder Überschrift für eine Seite finden.
**Befehlsname:** `titel`
**Beschreibung:** Titel und Betreff vorschlagen
**Platzhalter:** {selection}: der Text.

```
Antworte auf Deutsch. Schlage fünf kurze, klare Titel oder E-Mail-Betreffzeilen für den folgenden Text vor. Höchstens sieben Wörter je Vorschlag, keine Ausrufezeichen.

{selection}
```


## 10. /anonym
**Wofür:** Text vor dem Weitergeben bereinigen. Ersetzt nie die eigene Kontrolle, schau danach selbst darüber.
**Befehlsname:** `anonym`
**Beschreibung:** Namen und Zugangsdaten ersetzen
**Platzhalter:** {selection}: der Text mit sensiblen Angaben.

```
Antworte auf Deutsch. Ersetze im folgenden Text alle Personennamen durch [NAME], alle Telefonnummern durch [TELEFON], alle Adressen durch [ADRESSE] und alle Zugangsdaten oder Passwörter durch [ZUGANG]. Ändere sonst nichts. Wenn etwas unklar ist, ersetze es lieber.

{selection}
```


## Eigene Befehle bauen
Ein guter Befehl hat vier Teile: eine **Rolle oder Aufgabe** („Schreibe eine ruhige Antwort“), einen **Ton oder ein Format** („höchstens sechs Sätze“), eine **Regel** („erfinde keine Zusagen“) und den **Platzhalter** für den Text. Wenn ein Befehl nicht gut klappt, ändere nur einen Satz und vergleiche. Halte gute Versionen in einer Notiz mit der Vorlage „Prompt-Karte“ fest.
