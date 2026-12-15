---
tags: [einrichtung]
---
# Local LLM Hub einrichten

Das Plug-in **Local LLM Hub** verbindet Obsidian mit Jan. Du brauchst dafür zwei Dinge: Jan mit geladenem Modell und eingeschaltetem **Local API Server** (Schlüssel `workshop`), und dieses Plug-in. Die Namen von Menüs und Feldern können in deiner Version leicht anders lauten.

## 0 Erst prüfen, ob Jans Server antwortet (Terminal)
Bevor du das Plug-in verbindest, fragst du Jan direkt. Klappt das, ist die Verbindung später nur noch Eintragen.

**Mac** (Terminal öffnen: Cmd + Leertaste, „Terminal“ tippen):
```
curl http://127.0.0.1:1337/v1/models -H "Authorization: Bearer workshop"
```
**Windows** (PowerShell öffnen):
```
Invoke-RestMethod -Uri http://127.0.0.1:1337/v1/models -Headers @{Authorization="Bearer workshop"}
```
Die Antwort zeigt den Namen deines Modells. Kopiere ihn, du brauchst ihn gleich. Kommt „Connection refused“, läuft der Server nicht. Kommt „Unauthorized“, stimmt der Schlüssel nicht (er heißt `workshop`).

## 1 Plug-in installieren
1. Obsidian: Einstellungen (Zahnrad unten links), **Community-Plug-ins**, den eingeschränkten Modus ausschalten.
2. **Durchsuchen**, nach **Local LLM Hub** suchen (Autor Takeshi Morita), installieren, aktivieren.

## 2 Verbinden
In den Einstellungen des Plug-ins:

| Was | Eintrag |
| --- | --- |
| Framework | **LM Studio** |
| Server-URL | `http://127.0.0.1:1337` |
| Chat-Modell | Auf „Modelle abrufen“ (Fetch models) klicken und das Jan-Modell auswählen |
| Verbindung | Auf **Verify connection** klicken |

Wenn die Verbindung nicht klappt: Die URL mit `/v1` am Ende probieren (`http://127.0.0.1:1337/v1`). Fragt das Plug-in nach einem Schlüssel, trage `workshop` ein. Und prüfe, ob in Jan der Local API Server wirklich läuft.

## 3 Sicherheitseinstellungen
- **Vault-Werkzeuge** (Notizen lesen, anlegen, ändern) auf **Aus** stellen. Eine mit `@` eingebundene Notiz wird dann direkt mitgeschickt, das Modell muss sie nicht selbst öffnen. Das ist für kleine Modelle am sichersten. Ob das Plug-in bei lokalen Modellen eine andere Einstellung erzwingt, habe ich nicht geprüft.
- **RAG** und Embedding bleiben leer. Das Durchsuchen vieler Notizen brauchen wir heute nicht.
- Keine MCP-Server eintragen.
- Die Diagnose-Aufzeichnung (Full request capture) bleibt aus.

## 4 Der erste Test
Öffne den Chat des Plug-ins und schreibe:

```
Antworte auf Deutsch. Sag in einem Satz Hallo.
```

Kommt eine Antwort, steht die Verbindung. Weiter geht es mit [[00 Stempelkarte]].

## Tipp: immer „Antworte auf Deutsch.“
Beginne deine Aufträge mit diesem Satz. Dann bekommst du die Antwort auch dann auf Deutsch, wenn das Modell sonst gern ins Englische rutscht.

## Wenn es hakt
| Meldung | Was du tust |
| --- | --- |
| Connection refused | In Jan den Local API Server einschalten und den Port 1337 prüfen |
| Unauthorized oder 401 | Schlüssel prüfen, er heißt `workshop` |
| Leere Modellliste | In Jan das Modell starten |
| Fehler bei der Verbindung | URL mit und ohne `/v1` probieren, Modellnamen aus Jan kopieren |
| Sehr lange Antwortzeit | Kürzeren Text nehmen oder in Jan ein kleineres Modell laden |
