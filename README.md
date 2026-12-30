# Lokale KI für Webdesignerinnen: Workshop-Material

Alles, was du brauchst, um einen Workshop über **lokale KI** durchzuführen oder allein nachzuarbeiten: mit **Jan** als lokaler KI-App und **Obsidian** samt Plug-in **Local LLM Hub** als Notizprogramm, das mit Jan spricht. Kundentexte, Notizen und Entwürfe verlassen dabei den eigenen Laptop nicht.

Der Workshop richtet sich an Webdesignerinnen und dauert zweieinhalb Stunden (150 Minuten). Er ist als Online-Workshop mit Videotool und Mural gedacht, lässt sich aber auch hybrid oder vor Ort halten.

Entstanden bei [Fundament Studio](https://fundament-studio.de) (Sophie Ischenko). Stand: Dezember 2026.

## Inhalt

1. [Auf einen Blick](#auf-einen-blick)
2. [Wo fange ich an?](#wo-fange-ich-an)
3. [Der Workshop: Idee und Ablauf](#der-workshop-idee-und-ablauf)
4. [Aufbau des Repos](#aufbau-des-repos)
5. [Die Bausteine im Detail](#die-bausteine-im-detail)
6. [Technische Einrichtung](#technische-einrichtung)
7. [Vorbereitung und Versand](#vorbereitung-und-versand)
8. [Material anpassen und neu erzeugen](#material-anpassen-und-neu-erzeugen)
9. [Datenschutz und Grundregeln](#datenschutz-und-grundregeln)
10. [Bekannte Grenzen und offene Prüfpunkte](#bekannte-grenzen-und-offene-prüfpunkte)
11. [Häufige Fragen](#häufige-fragen)
12. [Lizenz, Feedback, Kontakt](#lizenz-feedback-kontakt)
13. [Quellen](#quellen)

## Auf einen Blick

| Frage | Antwort |
| --- | --- |
| Worum geht es? | Lokale KI im Arbeitsalltag einer Webdesignerin: Texte, Mails, Protokolle und Notizen mit einem Sprachmodell bearbeiten, das auf dem eigenen Rechner läuft |
| Für wen? | Moderatorinnen, die den Workshop halten, und Teilnehmerinnen, die das Material allein durcharbeiten |
| Dauer | 150 Minuten Workshop, plus 30 bis 45 Minuten Vorbereitung für jede Teilnehmerin (vor allem wegen des Modell-Downloads) |
| Gruppengröße | Geplant für etwa 6 bis 12 Personen |
| Software | [Jan](https://jan.ai/download) mit dem Modell, das Jan beim ersten Start selbst vorschlägt, [Obsidian](https://obsidian.md/download) ab Version 1.13.0 (Desktop), Plug-in Local LLM Hub, Mural für das gemeinsame Board |
| Betriebssysteme | macOS und Windows (Linux ist nicht Teil des Materials) |
| Vorwissen | Keines. Alle Beispiele, Kundinnen und Zahlen sind erfunden |
| Sprache | Deutsch |
| Das Besondere | Alle Aufgaben liegen in einem Übungs-Tresor mit erfundenen Notizen. Niemand muss echte Kundendaten ins Modell geben, um zu üben |

## Wo fange ich an?

### Ich moderiere den Workshop

1. Lies das Drehbuch: [`docs/ablauf-150-min.md`](docs/ablauf-150-min.md). Es enthält Zeiten, Moderationstexte, Mural-Aufbau, Vorbereitung und eine Checkliste für den Workshop-Tag.
2. Verschicke die Unterlagen aus [`fuer-teilnehmerinnen/`](fuer-teilnehmerinnen/) einige Tage vorher (siehe [Vorbereitung und Versand](#vorbereitung-und-versand)).
3. Baue die Mural-Boards aus [`mural-board/`](mural-board/) (siehe dortige [`LIES-MICH.md`](mural-board/LIES-MICH.md)).
4. Mache einen kompletten Probelauf auf deinem eigenen Rechner. Besonders die Verbindung von Jan und Local LLM Hub und die Tresor-Aufgaben 01, 02, 05 und 08 solltest du selbst durchspielen (siehe [Bekannte Grenzen](#bekannte-grenzen-und-offene-prüfpunkte)).

### Ich nehme teil oder arbeite allein durch

1. Beginne mit [`fuer-teilnehmerinnen/LIES-MICH.md`](fuer-teilnehmerinnen/LIES-MICH.md). Dort steht, welche Datei wofür da ist.
2. Folge der Vorbereitung: Arbeitsspeicher herausfinden, Jan installieren, Obsidian installieren, Test-Tresor öffnen.
3. Öffne im Test-Tresor die Notiz „00 Start hier“ und arbeite die „00 Stempelkarte“ ab. Jede Aufgabe dauert zwei bis zehn Minuten, und du musst nicht alle machen.
4. Wenn du Obsidian mit Jan verbinden willst, hilft das [Handout](fuer-teilnehmerinnen/Handout-Obsidian-mit-Jan-verbinden.md).

### Ich möchte nur den Tresor oder den Vault-Starter

| Was du suchst | Datei |
| --- | --- |
| Einen Übungs-Tresor mit erfundenen Notizen und elf Aufgaben | [`testtresor/KI-Workshop-Testtresor.zip`](testtresor/KI-Workshop-Testtresor.zip) |
| Einen leeren Vault mit Ordnerstruktur, Vorlagen und zehn Slash-Befehlen für dich | [`vault-starter/Mein-Vault-Starter.zip`](vault-starter/Mein-Vault-Starter.zip) |

Beide ZIP-Dateien entpackst du und öffnest in Obsidian über „Ordner als Tresor öffnen“.

## Der Workshop: Idee und Ablauf

### Einatmen und Ausatmen

Wer nur zuhört, versteht vieles und behält wenig. Wer sofort loslegt, ohne ein Bild im Kopf zu haben, bleibt an Kleinigkeiten hängen. Deshalb wechselt der Workshop zwischen zwei Phasen:

- **Einatmen:** Die Moderatorin gibt ein Bild und einen Gedanken, kurz und mit einem Beispiel, ohne Folienflut. Höchstens 20 Minuten am Stück.
- **Ausatmen:** Die Teilnehmerinnen bringen das Gelernte nach draußen. Jede arbeitet für sich an ihrem Laptop, danach folgt der Austausch. Die Aufgaben sind alle für Einzelarbeit geschrieben.

### Der Ablauf in der gekürzten Fassung (150 Minuten)

Das ist die Fassung, die im Drehbuch [`docs/ablauf-150-min.md`](docs/ablauf-150-min.md) steht.

| Zeit | Dauer | Phase | Inhalt | Ort |
| --- | --- | --- | --- | --- |
| 0:00 | 15 Min. | Ankommen | Check-in, RAM-Abfrage, Setup-Ampel | Mural, Bereich 1 |
| 0:15 | 15 Min. | Einatmen 1 | Große Reise (ANI, AGI, ASI), lokal statt Cloud, Tokens, Kontext, Modellgröße | Mural, Bereich 2 |
| 0:30 | 20 Min. | Einatmen 2 | Generativ, Denken, Stufenmodell, RAG, Grenzen lokaler KI | Mural, Bereich 3 |
| 0:50 | 15 Min. | Ausatmen 1 | RAG-Spiel „Mensch als Suchindex“, gemeinsam | Mural, Bereich 4 |
| 1:05 | 15 Min. | Einatmen 3 | Jan von innen: Einstellungen und Jan-Modelle | Mural, Bereich 5 |
| 1:20 | 5 Min. | Pause | Aufstehen, Wasser, Augen weg vom Bildschirm | Timer |
| 1:25 | 55 Min. | Ausatmen 2 | Gemeinsam live im Test-Tresor: Hub verbinden, Stempelkarte bis Aufgabe 11 | Bildschirm teilen |
| 2:20 | 10 Min. | Abschluss | Drei Sätze zum Mitnehmen, Ausblick | Mural, Bereich 6 |

Der **Fragen-Parkplatz** bleibt über den ganzen Workshop offen, als eigene Fläche am Board.

### Lange Fassung

Die lange Fassung hat zwölf Bereiche und zusätzliche Übungen (Temperatur-Experiment, „Erklär’s in zwei Sätzen“, Stufen einordnen, Einstellungs-Rallye, Kundendaten-Ampel, Block „Die drei Zutaten“, Arbeitsblatt „Meine konkrete Aufgabe“). Sie liegt als [`docs/ablauf-150-min-lang.md`](docs/ablauf-150-min-lang.md) zum Nachschlagen bei. Die Kartensätze in [`karten/`](karten/) sowie [`docs/mural-inhalte.md`](docs/mural-inhalte.md) und [`docs/mural-bauplan.md`](docs/mural-bauplan.md) gehören zu dieser langen Fassung.

| | Gekürzte Fassung | Lange Fassung |
| --- | --- | --- |
| Dauer | 150 Minuten | 150 Minuten |
| Bereiche im Mural | 6 plus Fragen-Parkplatz | 12 plus Lösungen und Prompt-Sammlung |
| Praktischer Teil | 55 Minuten gemeinsam live im Test-Tresor | Mehrere kürzere Aufgaben in einzelnen Bereichen |
| Karten | Nur das RAG-Spiel | Alle Kartensätze |
| Theorie | Weniger, mit mehr Zeit pro Station | Vollständig |
| Geeignet für | Gruppen, die viel selbst ausprobieren sollen | Gruppen mit mehr Vorwissen oder mehr Zeit für Theorie |

## Aufbau des Repos

```
local-ai-workshop/
├── README.md                     Diese Datei
├── docs/                         Texte für die Moderatorin: Drehbuch, Mural-Inhalte, Arbeitsheft als Quelltext
│   └── hub-test/                 Beispiel-Skills und Workflows zum Ausprobieren im Plug-in
├── fuer-teilnehmerinnen/         Alles, was an die Teilnehmerinnen geht
├── testtresor/                   Obsidian-Übungs-Tresor mit erfundenen Notizen (Ordner und ZIP)
├── vault-starter/                Leerer Vault zum Mitnehmen (Ordner und ZIP)
├── karten/                       Aufgabenkarten für Mural: PDF, Einzelkarten als PNG, Textlisten, Skripte
├── mural-board/                  Zwei Boards als PDF für den Mural-Import, dazu Skripte zum Neubauen
└── werkzeuge/                    md_to_pdf.py: Markdown als PDF im Fundament-Studio-Design
```

### Was schicke ich wem?

| Ordner | Für wen | Inhalt |
| --- | --- | --- |
| `fuer-teilnehmerinnen/` | Teilnehmerinnen, vorab per Mail | Vorbereitung, Arbeitsheft, Theorie, Handout, Vault-Starter, Test-Tresor, Bonus-Anleitung |
| `docs/` | Nur du | Drehbuch, Mural-Inhalte, Bauplan, Prüflisten, Aufgabenkarten mit Lösungen |
| `karten/` | Nur du, zum Hochladen ins Mural | Einzelkarten, Textlisten, Skripte |
| `mural-board/` | Nur du | Workshop-Board (für alle) und Moderationsboard (nur für dich) |
| `testtresor/`, `vault-starter/` | Quelle der ZIP-Dateien | Ordner und ZIP |
| `werkzeuge/` | Nur du | PDF-Erzeugung |

## Die Bausteine im Detail

### `docs/`: Texte für die Moderatorin

| Datei | Inhalt | Für wen |
| --- | --- | --- |
| [`ablauf-150-min.md`](docs/ablauf-150-min.md) | Gekürztes Drehbuch mit sechs Bereichen, Zeiten, Moderationstexten, Hilfe-Regel, Checkliste für den Workshop-Tag und offenen Fragen | Moderatorin |
| [`ablauf-150-min-lang.md`](docs/ablauf-150-min-lang.md) | Die lange Fassung mit zwölf Bereichen, zum Nachschlagen | Moderatorin |
| [`mural-inhalte.md`](docs/mural-inhalte.md) | Texte, Haftnotiz-Vorlagen und Karten für alle zwölf Bereiche der langen Fassung, mit Reise-Karte | Moderatorin |
| [`mural-bauplan.md`](docs/mural-bauplan.md) | Klickliste, um das Mural Schritt für Schritt nachzubauen | Moderatorin |
| [`vorbereitung.md`](docs/vorbereitung.md) | Was jede Teilnehmerin vorab einrichtet: Arbeitsspeicher prüfen, Jan, Obsidian, Test-Tresor, Mural-Konto | Teilnehmerinnen |
| [`arbeitsheft.md`](docs/arbeitsheft.md) und PDF | Vorab-Check, Spickzettel, Arbeitsblatt, Beispieltexte, Obsidian-Aufbau, vier Missionen, Fehlerleitfaden | Teilnehmerinnen |
| [`theorie-stichpunkte.md`](docs/theorie-stichpunkte.md) | Die Theorie des Workshops in Stichpunkten zum Nachlesen | Teilnehmerinnen |
| [`theorie-stichpunkte-mit-vertiefung.md`](docs/theorie-stichpunkte-mit-vertiefung.md) und PDF | Dieselben Stichpunkte, pro Abschnitt ergänzt um „Mehr dazu, falls Zeit ist“ | Moderatorin |
| [`handout-pruefliste.md`](docs/handout-pruefliste.md) | Punkte, die du im Plug-in selbst gegenprüfst, bevor das Handout rausgeht | Moderatorin |
| [`aufgabenkarten-texte.md`](docs/aufgabenkarten-texte.md) | Texte aller Aufgabenkarten zum Kopieren, mit Lösungen | Moderatorin |
| [`hub-test-anleitung.md`](docs/hub-test-anleitung.md) und [`hub-test/`](docs/hub-test/) | Testanleitung für Local LLM Hub mit je einem Workflow und Skill für den Test-Tresor sowie einem allgemeinen Workflow und Skill (Textassistent) | Moderatorin |

Die Dateien in `docs/` sind Exporte der Claude Docs. Die Zeichnung der Reise-Karte ist im Markdown nur ein Platzhalter. Sie steht als Bild im Doc und als Formenliste im Bauplan.

### `fuer-teilnehmerinnen/`: Unterlagen zum Verschicken

| Datei | Wofür |
| --- | --- |
| `Vorbereitung-Jan-Obsidian-Testtresor.pdf` | Was vor dem Workshop zu tun ist: Jan mit dem vorgeschlagenen Modell, Obsidian, Test-Tresor, Mural-Konto |
| `Arbeitsheft-Lokale-KI.pdf` | Zum Aufarbeiten und Weiterprobieren: Vorab-Check, Spickzettel, Beispieltexte, Obsidian-Aufbau, vier Missionen, Fehlerleitfaden, Ideen zum Weitermachen |
| `Theorie-Stichpunkte.pdf` und `.md` | Die Theorie in Stichpunkten, 16 Abschnitte von der großen Reise bis zu den drei Zutaten einer Verbindung |
| `Handout-Obsidian-mit-Jan-verbinden.pdf` und `.md` | Obsidian und Jan über Local LLM Hub verbinden: Reihenfolge, alle Einstellungen erklärt, Chat mit einer Notiz, Meldungen, wenn es hakt, Schnelltest ohne Obsidian |
| `Mein-Vault-Starter.zip` | Der eigene Vault zum Mitnehmen (siehe unten) |
| `KI-Workshop-Testtresor.zip` | Der Übungs-Tresor (siehe unten) |
| `Bonus-Vault-Radar-einrichten.md` | Optionaler Bonus mit einem zweiten Plug-in (siehe unten) |
| `LIES-MICH.md` | Übersicht über die Dateien für die Teilnehmerinnen |

### `testtresor/`: der Übungs-Tresor

Der Tresor gehört zu **Studio Wiesenblick**, einer erfundenen Webdesign-Freelancerin. Er enthält 34 Notizen. Alle Firmen, Personen, Preise, Termine, Zugangsdaten und Adressen sind ausgedacht, und die Web-Adressen enden absichtlich auf `.example`, damit sie nirgends hinführen.

| Ordner | Inhalt |
| --- | --- |
| `Kunden/` | Drei erfundene Kundenprojekte: Bäckerei Sonnenkorn, Praxis Lindenhof und Fahrradwerkstatt Kettenglück, jeweils mit Projektübersicht, Protokollen, Angebot oder Stichpunkten |
| `Vorlagen/` | Gesprächsprotokoll, Checkliste Website-Abnahme, Mail-Ton |
| `Wissen/` | Barrierefreiheit Kurzcheck, Hosting-Optionen Überblick |
| `Journal/` | Zwei Wochenrückblicke |
| `Regeln/` | „Was nicht ins Modell gehört“ |
| `Posteingang/` | Verärgerte Kundennachrichten für das Rollenspiel |
| `Aufgaben/` | Stempelkarte und elf Aufgaben |
| `Einrichtung/` | Anleitungen: Local LLM Hub einrichten, Slash-Befehle Bibliothek, Vault aufbauen, Bonus Vault Radar |

**Die Aufgaben der Stempelkarte:**

| Nr. | Aufgabe | Was du übst |
| --- | --- | --- |
| 01 | Hallo Modell | Die Verbindung testen |
| 02 | Chat mit einer Notiz | Eine Notiz mit `@` einbinden und Aufgaben herausziehen |
| 03 | Zusammenfassen und nachrechnen | Zusammenfassen und die Zahlen selbst prüfen |
| 04 | Mail in meinem Ton | Aus Stichpunkten eine Mail machen, mit der Ton-Notiz |
| 05 | Welcher Stand gilt | Zwei Zusagen vergleichen, Quelle prüfen |
| 06 | Frage ohne Antwort | Merken, wann das Modell etwas erfindet |
| 07 | Eigenen Vault aufbauen | Ordner, Vorlagen und Properties für den eigenen Vault |
| 08 | Meine Slash-Befehle | Drei nützliche Befehle anlegen und benutzen |
| 09 | Passt das zu meinen Regeln | Das Modell mit mehreren Notizen vergleichen lassen |
| 10 | Abnahme prüfen | Eine Checkliste auf einen Fall anwenden |
| 11 | Eigene Aufgabe | Eine echte Aufgabe aus dem Alltag planen |

Alle Aufträge beginnen mit „Antworte auf Deutsch.“ Das ist Absicht (siehe [Technische Einrichtung](#technische-einrichtung)).

**Eingebaute Fallen zum Üben:**

- Die Notiz „Hosting-Zusage Sonnenkorn“ enthält zwei Preise, von denen nur der neuere gilt (Aufgabe 05).
- Aufgabe 06 stellt eine Frage, auf die der Tresor keine Antwort hat. Hier zeigt sich, ob das Modell etwas erfindet.
- Die Notiz „Veraergerte Kundennachrichten“ dient als Rollenspiel, bei dem eine heikle Mail beantwortet wird.

### `vault-starter/`: der eigene Vault zum Mitnehmen

Der Starter ist ein leerer Vault, mit dem sich Teilnehmerinnen nach dem Workshop ein eigenes Obsidian für den Studioalltag aufbauen.

| Ordner oder Datei | Inhalt |
| --- | --- |
| `00 Start hier.md` | Einstieg und Überblick |
| `Anleitung Vault aufbauen.md` | Schritt für Schritt zum eigenen Vault |
| `Slash-Befehle Bibliothek.md` | Zehn Befehle zum Kopieren: `/antwort`, `/kurz`, `/protokoll`, `/ton`, `/aufgaben`, `/lesbar`, `/pruefen`, `/rueckfragen`, `/titel`, `/anonym` |
| `00 Posteingang`, `10 Kunden`, `20 Projekte`, `30 Wissen`, `40 Journal`, `99 Archiv` | Ordnerstruktur, jeweils mit einer kurzen Notiz „Über diesen Ordner“ |
| `90 Vorlagen/` | Sieben Vorlagen: Gesprächsprotokoll, Prompt-Karte, Idee, Entscheidung, Kundenprojekt, Angebot, Wochenrückblick |

### `karten/`: Aufgabenkarten für Mural

Der Workshop findet remote statt, also wird nichts gedruckt. Die Karten gehören als Bilder oder Haftnotizen ins Mural. Das PDF `Workshop-Karten.pdf` ist nur eine Übersicht und für Präsenzvarianten zum Ausschneiden gedacht.

| Kartensatz | Dateien in `png/` | Anzahl | Wofür |
| --- | --- | --- | --- |
| Ampel | `ampel-karte-*`, `ampel-loesung-*`, `ampel-felder` | 8 Karten, 8 Lösungen, 1 Felder-Bild | Kundendaten nach Ampelfarben sortieren (lange Fassung) |
| Rollenspiel | `rollenspiel-*` | 8 | Szenen mit verärgerten Kundinnen (lange Fassung) |
| Stufen | `stufen-karte-*`, `stufen-schild-*` | 6 Karten, 5 Schilder | Beispiele den Fähigkeitsstufen zuordnen (lange Fassung) |
| RAG-Spiel | `rag-*` | 8 | „Mensch als Suchindex“, in beiden Fassungen |
| Rallye | `rallye-*` | 4 | Einstellungs-Rallye in Jan (lange Fassung) |
| Missionen | `mission-*` | 8 | Obsidian mit Jan verbinden (lange Fassung) |
| Arbeitsblatt | `arbeitsblatt-aufgabe` | 1 | „Meine konkrete Aufgabe“ (lange Fassung) |

Insgesamt sind es 57 Einzelkarten. Die Textlisten in `png/texte/` (eine Karte pro Zeile) lassen sich als Haftnotizen einfügen. Ob Mural jede Zeile zu einer eigenen Notiz macht, probierst du vorher aus.

### `mural-board/`: die zwei Boards

Mural kann aus einem PDF ein neues Mural anlegen (Dialog „Select a PDF“). Daraus entstehen zwei getrennte Murals. Im kostenlosen Tarif sind drei bearbeitbare Murals möglich.

| Board | Wer sieht es | Datei |
| --- | --- | --- |
| **Workshop-Board** | Alle Teilnehmerinnen | `Mural-Workshop-Board.pdf` |
| **Moderationsboard** | Nur du, mit Uhrzeit und Dauer in jeder Kopfzeile | `Moderationsboard-PRIVAT-Zeitplan.pdf` |

Dazu liegen `Mural-Workshop-Testseite-Station-1`, `-2`, `-3` und `-5` als PDF bei, mit denen du vorab testest, wie Mural die Seiten importiert. Das Board trägt nur die **Theorie**. Praktisch arbeitet ihr gemeinsam und live im Test-Tresor, das Board bleibt dabei im Hintergrund. Die Details stehen in [`mural-board/LIES-MICH.md`](mural-board/LIES-MICH.md).

| Datei | Inhalt |
| --- | --- |
| `build_board.py` | Baut die Boards |
| `build_participants.py` | Baut beide Boards und die Testseiten |
| `theorie_grafik.py` | Bilder und Texte der Theorie-Karten |
| `gemeinsame-aufgabe-4-rag-spiel.md` | Chat-Texte für das RAG-Spiel |
| `haftnotizen-theorie.md` | Haftnotiz-Vorlagen für die Theorie |

### `werkzeuge/`: PDFs im Fundament-Studio-Design

`md_to_pdf.py` macht aus einer Markdown-Datei ein PDF im Design von Fundament Studio. Code und lange URLs brechen um. `md_to_pdf_kompakt.py` tut dasselbe mit kleineren Rändern und Schriftgrößen für kompakte Handouts.

## Technische Einrichtung

### Der Weg vom Modell zur Notiz

Drei Teile arbeiten zusammen:

1. **Jan** lädt ein Sprachmodell und stellt es über einen lokalen Server bereit.
2. **Obsidian** enthält die Notizen.
3. **Local LLM Hub** ist das Plug-in, das Obsidian mit dem Server von Jan verbindet.

Alles läuft auf dem eigenen Rechner. Nichts geht ins Internet, solange die Websuche in Jan ausgeschaltet ist.

### Die Eckdaten

| Einstellung | Wert |
| --- | --- |
| Jan, Modell | Das Modell, das Jan beim ersten Start selbst vorschlägt und lädt |
| Jan, Server | **Local API Server** starten |
| Server-Adresse | `http://127.0.0.1:1337` |
| API-Schlüssel | `workshop` |
| Plug-in | Local LLM Hub (Autor Takeshi Morita), nicht zu verwechseln mit dem Local LLM Helper |
| Framework im Plug-in | **LM Studio** (Jan wird im Plug-in nicht genannt, die Option funktioniert laut Beschreibung mit jedem OpenAI-kompatiblen Server) |
| Obsidian | Version 1.13.0 oder neuer, Desktop |
| Websuche in Jan | Ausschalten |

### Warum das Framework „LM Studio“?

In diesem Workshop kommen Antworten mit dieser Einstellung auf Deutsch. Deshalb steht in den Anleitungen die Option „LM Studio“, auch wenn der Server Jan ist. Ob sie in jeder Plug-in-Version so heißt und so funktioniert, siehst du bei der Prüfung vor dem Workshop (siehe [Bekannte Grenzen](#bekannte-grenzen-und-offene-prüfpunkte)).

### Terminal-Test des Servers

Bevor die Teilnehmerinnen das Plug-in einrichten, prüfen sie im Terminal, ob der Server antwortet. Die Befehle für macOS und Windows (curl und PowerShell) stehen in der Tresor-Notiz „Local LLM Hub einrichten“ im Ordner `testtresor/KI-Workshop-Testtresor/Einrichtung/`.

### Welches Modell passt zu welchem Arbeitsspeicher?

Die Größe des Arbeitsspeichers (RAM) entscheidet, welche Modelle bequem laufen. Als Faustregel: Die Modelldatei sollte nicht viel mehr als die Hälfte bis zwei Drittel des Arbeitsspeichers belegen. Das sind grobe Anhaltspunkte. Im Workshop nutzen alle das Modell, das Jan selbst vorschlägt, damit niemand im Hub suchen und auswählen muss. Wer wenig Arbeitsspeicher hat, bekommt kürzere und ungenauere Antworten und prüft genauer. Das gehört zur Lektion.

So findest du den Arbeitsspeicher heraus: Auf dem Mac im Apfel-Menü unter „Über diesen Mac“, unter Windows im Task-Manager auf dem Reiter „Leistung“.

### Typische Probleme

| Was passiert | Was du tust |
| --- | --- |
| Das Plug-in findet den Server nicht | Prüfe, ob der Local API Server in Jan läuft. Probiere die Adresse mit und ohne `/v1` am Ende |
| Das Plug-in fragt nach einem Schlüssel | Trage `workshop` ein |
| Antworten kommen auf Englisch | Beginne den Auftrag mit „Antworte auf Deutsch.“ und prüfe das Framework im Plug-in |
| Alles ist sehr langsam | Kleineres Modell, kürzere Anweisungen, neuen Chat beginnen, Werkzeuge im Chat ausschalten |
| Der Chat ist bei einzelnen zu langsam | Ausweichplan: Die Slash-Befehle aus der Bibliothek nutzen |

Mehr dazu steht im Handout und im Fehlerleitfaden des Arbeitshefts.

### Bonus: Vault Radar

Die Datei [`fuer-teilnehmerinnen/Bonus-Vault-Radar-einrichten.md`](fuer-teilnehmerinnen/Bonus-Vault-Radar-einrichten.md) zeigt, wie das zweite Plug-in **Local LLM Helper** (Autor manimohans) mit Jan als Server arbeitet. **Vault Radar** fasst die zuletzt geänderten Notizen zusammen, jeweils mit Verweis auf die Quelle, damit jede Aussage nachprüfbar bleibt. Dieser Bonus ist für den Workshop nicht nötig und ungetestet.

## Vorbereitung und Versand

### Für dich als Moderatorin

1. Mural bauen (zwei Boards importieren, echte Bereiche und Haftzettel anlegen). Zeiten in die Bereichsüberschriften schreiben.
2. Die RAM-Abfrage zeigt dir, wer mit wenig Arbeitsspeicher arbeitet. Diesen Teilnehmerinnen sagst du vorab, dass ein kleineres Modell kürzere und ungenauere Antworten liefert.
3. Videotool testen: Bildschirm teilen, Mural-Link im Chat. Eine zweite Person für Einzelhilfen ist Gold wert.
4. Probelauf auf deinem Rechner: Server in Jan starten, Terminal-Befehle ausführen, Local LLM Hub einrichten, zwei Aufgaben der Stempelkarte und einen eigenen Prompt ausprobieren. Teste dabei auch, ob die Adresse mit oder ohne `/v1` eingetragen werden muss und ob die Antworten auf Deutsch kommen. Wenn möglich, teste die PowerShell-Befehle zusätzlich auf einem Windows-Rechner.
5. Test-Tresor und Workshop-Dokument als Download bereitlegen.
6. Für das RAG-Spiel drei Teilnehmerinnen vorab im privaten Chat fragen und die Chat-Texte bereithalten.

### Für die Teilnehmerinnen (einige Tage vorher)

Schicke die Dateien aus `fuer-teilnehmerinnen/` und bitte um Folgendes:

- Den Arbeitsspeicher nachsehen und am Anfang des Workshops nennen.
- Jan installieren, einmal starten und das vorgeschlagene Modell komplett laden lassen. Eine Testfrage stellen und die Websuche ausschalten.
- Obsidian installieren.
- Den Test-Tresor entpacken und in Obsidian öffnen. Dabei **keine** Community-Plug-ins einschalten, das Plug-in richtet ihr gemeinsam im Workshop ein.
- Ein kostenloses Mural-Konto anlegen. Im kostenlosen Tarif dürfen Besucherinnen, die nur über den Link kommen, ausschließlich zuschauen. Zum Mitschreiben braucht jede ein Konto.
- Laptop und Ladegerät mitbringen.

Den Link zum Mural schickst du separat, erst wenn alle ein Konto haben.

### Checkliste für den Workshop-Tag

Die vollständige Checkliste steht im Drehbuch ([`docs/ablauf-150-min.md`](docs/ablauf-150-min.md)). Wichtigste Punkte: Hilfe-Regel zu Beginn sagen, Datenschutzregel für Mural nennen, Parkplatz für Fragen offen halten, nach jedem Einatmen die Zeit einhalten und für die Gelben und Roten in der Setup-Ampel einen Plan B bereithalten (zuschauen, mitprobieren, Probleme in der Pause oder danach klären).

## Material anpassen und neu erzeugen

### Überblick über die Werkzeuge

| Was | Skript | Braucht |
| --- | --- | --- |
| Karten-PDF | `karten/make_cards.py` | Python, `reportlab` |
| Einzelkarten und Textlisten | `karten/export_png.py` | Python, `reportlab`, Pillow und `pdftoppm` (Poppler) |
| Mural-Boards und Testseiten | `mural-board/build_participants.py` | Python, `playwright` mit Chromium |
| PDF aus Markdown | `werkzeuge/md_to_pdf.py` | Python, `markdown`, `playwright` mit Chromium |

### Karten neu erzeugen

Du kannst die Texte der Karten in `karten/make_cards.py` anpassen, das PDF neu bauen und daraus die Einzelkarten und Textlisten erzeugen:

```
cd karten
python3 -m pip install -r requirements.txt pillow
python3 make_cards.py Workshop-Karten.pdf
python3 export_png.py Workshop-Karten.pdf png
```

Das Skript sucht gängige Schriften mit Umlauten auf Linux, macOS und Windows und nutzt sonst Helvetica.

### Mural-Boards neu bauen

```
cd mural-board
python3 -m pip install playwright
playwright install chromium
python3 build_participants.py ausgabeordner
```

Das Skript baut beide Boards und die Testseiten. Die Bilder und Texte der Theorie-Karten stehen in `theorie_grafik.py` und in `build_participants.py`.

### PDFs aus Markdown erzeugen

Einmalig:

```
pip install markdown playwright
playwright install chromium
```

Aufruf aus einem Ordner, in dem `fonts/` mit `almodakarme-regular.otf` und `MerriweatherSans.ttf` liegt (ohne die Schriften nimmt das Skript eine Standardschrift):

```
python3 werkzeuge/md_to_pdf.py docs/arbeitsheft.md
```

Das PDF entsteht neben der Markdown-Datei. Die Schriften liegen nicht im Repo.

### Tresor oder Vault-Starter ändern

Ändere die Notizen im Ordner `testtresor/KI-Workshop-Testtresor/` oder `vault-starter/Mein-Vault-Starter/` und packe den Ordner danach wieder als ZIP. Die Kopien in `fuer-teilnehmerinnen/` musst du dann ebenfalls ersetzen, sonst verschickst du die alte Fassung.

## Datenschutz und Grundregeln

- **Lokal heißt: auf dem Laptop.** Die Modelle laufen in Jan auf dem eigenen Rechner. Schalte die Websuche und MCP-Server in Jan aus, damit im Workshop nichts nach draußen geht.
- **Mural läuft in der Cloud.** Das passt nur zum Thema „lokal“, wenn du es offen sagst und eine Regel setzt: In Mural landet nur Erfundenes oder Allgemeines. Keine Antworten aus Jan mit echten Kundendaten, keine Screenshots mit Namen, keine Zugänge. Die Ergebnisse der Übungen bleiben auf den Laptops. In Mural stehen nur Beobachtungen wie „Bei Temperatur 1 klang die Mail blumiger“.
- **Nur erfundene Daten im Tresor.** Lege in deinen echten Vault keine Zugangsdaten, Passwörter oder Daten von Endkundinnen, bevor du die Regeln im Tresor („Was nicht ins Modell gehört“) durchgegangen bist.
- **Keine Agenten mit Kundendaten.** Agentische KI, die selbst Werkzeuge auswählt und ausführt, ist auf einem Laptop mit Kundendaten ein reales Risiko. Das Material zeigt deshalb nur Assistenten ohne Werkzeugzugriff und behandelt Agenten als Warnschild.
- **Wegwerf-Adresse für Mural:** Wer nicht möchte, dass der eigene Name in fremden Adressbüchern landet, kann sich mit einer separaten E-Mail-Adresse bei Mural anmelden.
- **Prüfen bleibt Pflicht.** Das Modell formuliert, du urteilst. Jede Zahl, jeden Termin, jeden Namen und jede Zusage in einer Antwort prüfst du gegen die Quelle.

## Bekannte Grenzen und offene Prüfpunkte

Das Material ist **nicht vollständig gegen die echte Software getestet**. Die Anleitungen stützen sich teils auf die Beschreibungen der Programme und nicht auf einen Durchlauf in der Oberfläche. Bitte vor dem Workshop selbst prüfen:

| Was | Wo es auftaucht |
| --- | --- |
| Terminal-Befehle (curl und PowerShell) gegen einen laufenden Jan-Server | Tresor-Notiz „Local LLM Hub einrichten“ |
| Verbindung von Jan und Local LLM Hub über die Option „LM Studio“: kommen die Antworten auf Deutsch, mit oder ohne `/v1`, welche Namen haben Felder und Knöpfe in deiner Plug-in-Version | Handout, Tresor-Notiz, Missionskarten |
| Fragt das Plug-in nach einem Schlüssel, und funktioniert `workshop`? | Handout |
| Heißt die Befehlspalette unter Windows Strg+P? | Handout, Hub-Test |
| Namen und Orte der Workflow- und Prompt-Funktionen im Plug-in | Slash-Befehle, Aufgabe 08, `docs/hub-test/` |
| Läuft Aufgabe 02 (Protokoll Sonnenkorn, vier Aufgaben) mit dem kleinen Modell, und wie lange dauert sie? | Tresor, Stempelkarte |
| RAM-Richtwerte für die Modellgröße | Arbeitsheft, Drehbuch |
| Brauchbares Deutsch des gewählten Modells | Alle Aufgaben |
| Namen und Orte der Mural-Werkzeuge (Privater Modus, Abstimmung, Smart planner, Outline), ob die Abstimmung anonym einstellbar ist | Drehbuch, Bauplan |
| Ob Mural das große Board-PDF in einem Rutsch importiert oder ob du die Testseiten einzeln importieren musst | `mural-board/LIES-MICH.md` |
| Ob Mural beim Einfügen einer Textliste jede Zeile zu einer eigenen Haftnotiz macht | `karten/png/texte/` |
| Bonus Vault Radar mit dem Local LLM Helper und Jan | Bonus-Anleitung |

Zusätzlich gilt:

- Das **Stufenmodell der Fähigkeiten** (Textgenerator, Denkmodell, Modell mit Wissen, Modell mit Werkzeugen) ist ein Lehrmodell der Autorin und kein offizieller Standard.
- Die Begriffe **ANI, AGI und ASI** sind gängig, ihre Definitionen sind unter Fachleuten umstritten.
- `docs/mural-inhalte.md` und `docs/mural-bauplan.md` beschreiben noch die lange Fassung mit zwölf Bereichen.
- Im Mural-Free-Tarif dürfen Besucherinnen nur ansehen, alle brauchen ein Mitgliedskonto.

Wenn dir beim Durchspielen etwas auffällt, trage es in die Prüfliste [`docs/handout-pruefliste.md`](docs/handout-pruefliste.md) ein und passe Handout, Missionskarten und die Tresor-Notiz an.

## Häufige Fragen

**Brauche ich ein Konto bei einem KI-Anbieter?**
Nein. Jan und Obsidian laufen auf dem eigenen Rechner. Für das gemeinsame Board brauchst du ein kostenloses Konto bei Mural.

**Funktioniert das auch ohne Mural?**
Ja. Das Board trägt nur die Theorie. Du kannst sie mit den Karten und dem Drehbuch auch auf einer anderen Whiteboard-Fläche zeigen oder den Test-Tresor allein durcharbeiten.

**Kann ich das Material auch vor Ort einsetzen?**
Ja. Die PDF-Übersicht `karten/Workshop-Karten.pdf` ist für den Ausdruck zum Ausschneiden gedacht. Das Drehbuch ist für einen Online-Workshop geschrieben, die Zeiten gelten aber auch vor Ort.

**Läuft das mit wenig Arbeitsspeicher?**
Mit kleinen Modellen ja, die Antworten sind aber kürzer und ungenauer. Das Material macht daraus eine Lektion: Wer wenig Arbeitsspeicher hat, prüft genauer.

**Kann ich die Tresor-Aufgaben ohne Workshop machen?**
Ja. Die Stempelkarte ist so geschrieben, dass du die Aufgaben nacheinander allein löst.

**Was ist der Unterschied zwischen Test-Tresor und Vault-Starter?**
Der Test-Tresor ist ein gefüllter Tresor zum Üben, mit erfundenen Kundinnen und elf Aufgaben. Der Vault-Starter ist ein leerer Rahmen für den eigenen Arbeitsalltag, mit Ordnern, Vorlagen und Slash-Befehlen.

**Warum arbeiten alle einzeln und nicht zu zweit?**
Alle Aufgaben sind für Einzelarbeit geschrieben, damit jede im eigenen Tempo und an ihrem eigenen Rechner arbeitet. Der Austausch passiert danach per Haftnotiz im Mural und im Gespräch.

## Lizenz, Feedback, Kontakt

**Lizenz:** Noch nicht festgelegt. Ohne Lizenzdatei gilt standardmäßig, dass alle Rechte bei der Urheberin bleiben. Bevor das Repo öffentlich wird, solltest du entscheiden, unter welcher Lizenz Texte und Skripte stehen sollen (zum Beispiel eine Creative-Commons-Lizenz für die Texte und eine freie Softwarelizenz für die Skripte), und eine `LICENSE`-Datei ergänzen.

**Feedback:** Das Material ist in einer ersten Fassung entstanden und wird besser, wenn damit gearbeitet wird. Wenn etwas nicht so funktioniert, wie es beschrieben ist, oder ein Menü anders heißt, melde es als Issue in diesem Repo oder schreibe direkt.

**Kontakt:** Sophie Ischenko, Fundament Studio, [fundament-studio.de](https://fundament-studio.de), sophie@fundament-studio.de

## Quellen

- [Jan: Modelle von Menlo Research](https://www.jan.ai/research)
- [Jan-v3.5-4B](https://www.jan.ai/research/jan-v3-5-4b)
- [Jan-v3-4B-base-instruct auf Hugging Face](https://huggingface.co/janhq/Jan-v3-4B-base-instruct)
- [Jan-Dokumentation: Quickstart](https://docs.jan.ai/desktop/quickstart)
- [Obsidian: Local LLM Hub](https://community.obsidian.md/plugins/local-llm-hub)
- [GitHub: obsidian-local-llm-hub](https://github.com/takeshy/obsidian-local-llm-hub)
- [Mural: Preise](https://mural.co/pricing)
- [Mural-Hilfe](https://support.mural.co)