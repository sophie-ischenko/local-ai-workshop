# Lokale KI für Webdesignerinnen: Selbstlern-Tresor

Ein Übungs-Tresor, mit dem du dir lokale KI in deinem eigenen Tempo beibringst. Du arbeitest mit **Obsidian** und **Jan** an erfundenen Kundenunterlagen: Mails beantworten, Protokolle schreiben, Angebote prüfen, Zahlen auswerten und Verträge verstehen. Das Sprachmodell läuft auf deinem eigenen Laptop. Notizen, Kundentexte und Entwürfe verlassen den Rechner nicht.

Du brauchst dafür keine Gruppe, keine Moderation und kein Vorwissen. Alle Anleitungen stehen im Tresor selbst, und jede Aufgabe sagt dir, was du tust, worauf du achtest und woran du erkennst, dass es geklappt hat.

Alles im Tresor ist **erfunden**: Firmen, Personen, Preise, Termine, Zugangsdaten und Adressen. Die Web-Adressen enden absichtlich auf `.example`, damit sie nirgends hinführen. Du kannst nichts kaputt machen und musst keine echten Kundendaten ins Modell geben, um zu üben.

Entstanden bei [Fundament Studio](https://fundament-studio.de) (Sophie Ischenko). Stand: Dezember 2026.

## Inhalt

1. [Was du lernst](#was-du-lernst)
2. [Auf einen Blick](#auf-einen-blick)
3. [Schnellstart](#schnellstart)
4. [Dein Lernpfad](#dein-lernpfad)
5. [Die Idee: zwei Werkzeuge, dieselben Dateien](#die-idee-zwei-werkzeuge-dieselben-dateien)
6. [Was im Repo liegt](#was-im-repo-liegt)
7. [Der Tresor im Detail](#der-tresor-im-detail)
8. [Die Aufgaben](#die-aufgaben)
9. [Einrichtung](#einrichtung)
10. [Der Ordner Jan-Dateien](#der-ordner-jan-dateien)
11. [Bonus](#bonus)
12. [Datenschutz und Grundregeln](#datenschutz-und-grundregeln)
13. [Bekannte Grenzen](#bekannte-grenzen)
14. [Häufige Fragen](#häufige-fragen)
15. [Lizenz, Feedback, Kontakt](#lizenz-feedback-kontakt)

## Was du lernst

Am Ende kannst du:

- ein lokales Sprachmodell auf deinem Laptop einrichten und mit Obsidian verbinden,
- einem Modell Dateien geben und Antworten bekommen, die eine Quelle nennen,
- erkennen, wann ein Modell etwas erfindet, einen alten Stand nennt oder falsch rechnet,
- Alltagsaufgaben einer Webdesignerin an das Modell abgeben: Kundenmails, Protokolle, Angebotsabgleich, Zeitauswertung, Vertragstexte,
- eigene Befehle bauen, die dir Tipparbeit sparen,
- entscheiden, welche Daten in ein Modell gehören und welche nicht.

Das Leitmotiv der ganzen Übung: **Das Modell formuliert, du urteilst.** Jede Zahl, jeden Termin, jeden Namen und jede Zusage prüfst du gegen die Quelle.

## Auf einen Blick

| Frage | Antwort |
| --- | --- |
| Für wen? | Webdesignerinnen und alle, die lokale KI für Kundenarbeit ausprobieren wollen, ohne Daten aus der Hand zu geben |
| Was brauche ich? | [Jan](https://jan.ai/download) mit dem Modell, das Jan beim ersten Start selbst vorschlägt, [Obsidian](https://obsidian.md/download) und das Plug-in **Local LLM Hub** |
| Betriebssysteme | macOS und Windows. Für beide stehen die Terminal-Befehle in der Einrichtung |
| Wie lange? | Etwa 30 bis 45 Minuten für die Einrichtung, vor allem wegen des Modell-Downloads. Danach dauert jede Aufgabe zwei bis zehn Minuten. Du kannst auf mehrere Abende verteilen |
| Vorwissen | Keines |
| Sprache | Deutsch |
| Kosten | Keine. Beide Programme und das Modell sind kostenlos |
| Das Besondere | Fast jede Aufgabe machst du zweimal mit demselben Auftrag, einmal in Obsidian und einmal in Jan. So siehst du selbst, was wo besser klappt |

## Schnellstart

1. Lade die Datei `KI-Workshop-Testtresor.zip` aus diesem Repo herunter und entpacke sie, zum Beispiel auf den Desktop. Du bekommst **einen Ordner** mit dem Namen `KI-Workshop-Testtresor`.
2. Installiere **Jan**, starte es einmal und lass das vorgeschlagene Modell komplett herunterladen. Stelle eine Testfrage. Kommt eine Antwort, ist Jan bereit.
3. Installiere **Obsidian**, wähle „Ordner als Tresor öffnen“ und suche genau den Ordner `KI-Workshop-Testtresor` aus.
4. Öffne in Obsidian die Notiz **00 Start hier** und danach die **00 Stempelkarte**. Dort fängst du an und hakst ab, was du geschafft hast.

Wenn du das Repo stattdessen klonst oder über „Code“ und „Download ZIP“ lädst, öffnest du den Unterordner `KI-Workshop-Testtresor` als Tresor, nicht das ganze Repo.

## Dein Lernpfad

Du musst nicht alles in einem Rutsch machen. Die Etappen bauen aufeinander auf, und nach jeder Etappe kannst du aufhören und später weitermachen.

| Etappe | Aufgaben | Ziel | Das nimmst du mit |
| --- | --- | --- | --- |
| 1. Ankommen | Schnellstart oben, Notiz „00 Start hier“ | Jan und Obsidian laufen, der Tresor ist offen | Du kennst die Ordner und weißt, wo was liegt |
| 2. Verbinden | 01 und 02 | Jan hat ein Projekt mit Dateien und Regeln, Obsidian spricht mit Jan | Du hast beide Werkzeuge zum Laufen gebracht |
| 3. Prüfen lernen | 03, 04, 05, 06 | Du siehst, wo das Modell zuverlässig ist und wo nicht | Du verlangst Quellen, prüfst den Stand, merkst Erfundenes und rechnest nach |
| 4. Arbeit abgeben | 07, 08, 09, 10 | Du lässt echte Alltagsaufgaben bearbeiten und beurteilst das Ergebnis | Du hast Vorlagen für Protokolle, Kundenmails, Angebotsabgleich und Vertragstexte |
| 5. Eigenes bauen | 11 und Auswertung | Du planst eine Aufgabe aus deinem Alltag und legst einen eigenen Befehl an | Du weißt, wo Jan und wo Obsidian für dich besser passt |
| 6. Weitergehen | Bonus | Du baust dir einen eigenen Vault | Ein Vault für dein echtes Studio |

**Tipps fürs Alleinlernen:**

- Mach die Aufgaben 03 bis 10 wirklich zweimal, auch wenn es zäh wird. Der Vergleich ist der Kern der Übung.
- Prüfe jede Antwort gegen die Quelle, bevor du weitergehst. Die Falle in Aufgabe 04 findest du nur, wenn du nachschaust.
- Trage deinen Eindruck sofort in die Auswertung ein, solange du die Antworten noch vor Augen hast.
- Kommt eine Antwort auf Englisch oder wirkt sie schlecht, beginne einen neuen Chat. Das hilft öfter, als man denkt.
- Wenn nur eines der beiden Werkzeuge läuft, mach die Aufgaben in diesem einen und hole das andere später nach.

## Die Idee: zwei Werkzeuge, dieselben Dateien

Du arbeitest mit zwei Programmen nebeneinander:

- **Obsidian** ist deine **Mappe**. Hier stehen die Aufgaben, die Anleitungen und ein sauber aufgebauter Beispiel-Vault. Mit dem Plug-in Local LLM Hub chattest du mit Jans Modell und bindest Notizen mit `@` ein.
- **Jan** ist deine **Werkbank** für ganze Dateien. Dort liegen dieselben Dateien ohne Ordnerstruktur in einem Projekt, und du verweist im Auftrag auf den Dateinamen.

Die Anleitung liest du immer in Obsidian. Die Aufgaben 03 bis 10 machst du mit demselben Auftrag in beiden Werkzeugen und trägst deinen Eindruck in die [Auswertung](KI-Workshop-Testtresor/Workshop/Aufgaben/Auswertung%20Jan%20gegen%20Obsidian.md) ein: Wo war das Ergebnis besser, wo schneller, wo lag das Modell grob daneben?

Der Ausweichplan für den Fall, dass Jans Projekt nicht klappt, steht in [Jan einrichten](KI-Workshop-Testtresor/Workshop/Einrichtung/Jan%20einrichten.md).

## Was im Repo liegt

```
local-ai-workshop/
├── README.md                          Diese Datei
├── KI-Workshop-Testtresor.zip         Der Tresor als ZIP zum Herunterladen
└── KI-Workshop-Testtresor/            Der Tresor als Ordner (in Obsidian öffnen)
    ├── 00 Start hier.md               Einstieg
    ├── Workshop/                      Aufgaben, Einrichtung und Bonus
    │   ├── Aufgaben/                  Stempelkarte, Aufgaben 01 bis 11, Auswertung
    │   ├── Einrichtung/               Jan, Local LLM Hub, Projekt-Anweisungen, Slash-Befehle
    │   └── Bonus/                     Vault aufbauen, Vault Radar, Abnahme-Übung
    ├── 00 Posteingang/                Verärgerte Kundennachrichten
    ├── 10 Kunden/                     Drei erfundene Kundenprojekte
    ├── 30 Wissen/                     Hosting, Barrierefreiheit, Regeln für das Modell
    ├── 40 Journal/                    Zwei Wochenrückblicke
    ├── 90 Vorlagen/                   Mail-Ton, Protokoll, Abnahme-Checkliste, Vertragsauszug
    ├── Jan-Dateien/                   Dieselben 21 Notizen ohne Ordnerstruktur, für Jan
    └── .obsidian/                     Blendet Jan-Dateien in Obsidian aus
```

Der Ordner heißt `Workshop`, weil das Material aus einem Workshop entstanden ist. Du brauchst keinen Workshop, um damit zu lernen.

## Der Tresor im Detail

Der Tresor gehört zu **Studio Wiesenblick**, einer erfundenen Webdesign-Freelancerin. Die nummerierten Ordner sind Absicht: So sähe ein gut gepflegter Vault aus. Wie du dir selbst einen baust, zeigt die [Anleitung Vault aufbauen](KI-Workshop-Testtresor/Workshop/Bonus/Anleitung%20Vault%20aufbauen.md).

| Ordner | Inhalt |
| --- | --- |
| `Workshop/` | Die Stempelkarte mit allen Aufgaben und der Auswertung, die Einrichtungsanleitungen und der Bonus |
| `00 Posteingang/` | Acht verärgerte Kundennachrichten zum Üben von Antworten |
| `10 Kunden/` | Drei Projekte mit Projektübersicht, Protokollen, Angebot, Zusagen, Zeiterfassung und Wunschliste (siehe unten) |
| `30 Wissen/` | Eigene Notizen zu Hosting-Optionen und Barrierefreiheit sowie die Regeln „Was nicht ins Modell gehört“ |
| `40 Journal/` | Wochenrückblicke vom 9. und vom 16. November 2026 |
| `90 Vorlagen/` | Mail-Ton, Vorlage Gesprächsprotokoll, Checkliste Website-Abnahme, Wartungsvertrag-Auszug |

**Die drei Kundenprojekte:**

| Kundin oder Kunde | Dateien |
| --- | --- |
| Bäckerei Sonnenkorn (Frau Vogelsang) | Projektübersicht, Angebot, Hosting-Zusage, Protokoll vom 14.09.2026, Zeiterfassung, Wunschliste |
| Praxis Lindenhof | Projektübersicht, Protokoll vom 06.10.2026, Telefonat-Mitschrift |
| Fahrradwerkstatt Kettenglück | Projektübersicht, Stichpunkte für eine Mail |

**Eine eingebaute Falle zum Üben:** In den Notizen zu Sonnenkorn stehen zwei Hosting-Preise, weil sich etwas geändert hat. Ein gutes Ergebnis nennt den **neueren** Stand und sagt, aus welcher Datei er stammt. Ein schlechtes Ergebnis mischt beide. Genau deshalb prüfen wir Quellen (Aufgabe 04).

## Die Aufgaben

Die [Stempelkarte](KI-Workshop-Testtresor/Workshop/Aufgaben/00%20Stempelkarte.md) führt dich durch alle Aufgaben. Hake sie dort ab. Du musst nicht alle machen.

| Nr. | Wo | Aufgabe | Was du übst |
| --- | --- | --- | --- |
| 01 | Jan | Jan-Projekt einrichten | Dateien und feste Regeln in Jan hinterlegen |
| 02 | Obsidian | Obsidian mit Jan verbinden | Das Plug-in mit Jans Server verbinden |
| 03 | beides | Eine Frage an eine Datei | Quelle nennen lassen und prüfen |
| 04 | beides | Welcher Stand gilt | Zwei Zusagen vergleichen, die neuere zählt |
| 05 | beides | Eine Frage ohne Antwort | Merken, wann das Modell erfindet und wann es ehrlich „weiß ich nicht“ sagt |
| 06 | beides | Zahlen auswerten | Das Modell rechnen lassen und selbst gegenrechnen |
| 07 | beides | Aus einer Mitschrift wird ein Protokoll | Langen Rohtext ordnen, Offenes erkennen |
| 08 | beides | Antwort auf eine verärgerte Kundin | Einen Entwurf in deinem Ton prüfen, besonders auf Zusagen, die es nicht gibt |
| 09 | beides | Wünsche gegen das Angebot legen | Elf Wünsche sortieren in „im Angebot“, „nicht im Umfang“ und „unklar“ |
| 10 | beides | Einen Vertragstext verstehen | Einen Auszug in einfacher Sprache erklären lassen, Zahlen und Fristen prüfen |
| 11 | Obsidian und Jan | Eigener Befehl | Eine echte Aufgabe aus dem Alltag planen und dafür einen eigenen Slash-Befehl oder ein Stichwort anlegen |
| | | Auswertung Jan gegen Obsidian | Pro Aufgabe festhalten, was wo besser, schneller oder fehlerhafter war |

**Zwei Startpunkte:** Mit 01 richtest du Jan ein, mit 02 verbindest du Obsidian. Die Aufgaben 03 bis 10 machst du zweimal mit demselben Auftrag, in Obsidian mit `@`-Verweis auf die Notiz und in Jan mit Verweis auf den Dateinamen. Nur die Slash-Befehle in Aufgabe 11 gibt es allein in Obsidian.

Am Ende der Stempelkarte stehen **drei Fragen zum Mitnehmen**, mit denen du dein Lernen zusammenfasst: Wo hat das Modell etwas Gutes geliefert, das du selbst geprüft hast? Wo hat es etwas erfunden, und woran hast du es gemerkt? Bei welchen Aufgaben war Obsidian besser, bei welchen Jan? Schreib die Antworten auf. Sie sind der Grundstock für deine eigenen Regeln im Alltag.

## Einrichtung

### Der Weg vom Modell zur Notiz

Jan lädt das Sprachmodell und stellt es über einen lokalen Server bereit. Obsidian enthält die Notizen. Das Plug-in Local LLM Hub verbindet beides. Nichts davon geht ins Internet, solange du die Websuche in Jan ausgeschaltet lässt.

### Die Eckdaten

| Einstellung | Wert |
| --- | --- |
| Modell | Das Modell, das Jan beim ersten Start selbst vorschlägt und lädt |
| Jan, Server | **Local API Server** starten, Schlüssel `workshop` |
| Server-Adresse | `http://127.0.0.1:1337` |
| Plug-in | Local LLM Hub (Autor Takeshi Morita), nicht zu verwechseln mit dem Local LLM Helper |
| Framework im Plug-in | **LM Studio**. Jan wird im Plug-in nicht genannt, die Option spricht aber mit OpenAI-kompatiblen Servern |
| Websuche in Jan | Ausschalten |
| Community-Plug-ins in Obsidian | Den eingeschränkten Modus ausschalten, damit du das Plug-in installieren kannst |

### Die Anleitungen im Tresor

Sie liegen unter [`Workshop/Einrichtung/`](KI-Workshop-Testtresor/Workshop/Einrichtung/):

| Datei | Inhalt |
| --- | --- |
| [Local LLM Hub einrichten](KI-Workshop-Testtresor/Workshop/Einrichtung/Local%20LLM%20Hub%20einrichten.md) | Erst prüfen, ob Jans Server antwortet (Terminal-Test für Mac und Windows), dann Plug-in installieren, verbinden, Sicherheitseinstellungen, erster Test |
| [Jan einrichten](KI-Workshop-Testtresor/Workshop/Einrichtung/Jan%20einrichten.md) | Fehlersuche und Hintergrund zum Jan-Projekt, was ein Chunk ist, Ausweichplan ohne Projekt |
| [Projekt-Anweisungen](KI-Workshop-Testtresor/Workshop/Einrichtung/Projekt-Anweisungen.md) | Der Text für das Anweisungsfeld des Assistenten in Jan, mit Grundregeln und acht Anliegen |
| [Slash-Befehle Bibliothek](KI-Workshop-Testtresor/Workshop/Einrichtung/Slash-Befehle%20Bibliothek.md) | Zehn Befehle zum Kopieren: `/antwort`, `/kurz`, `/protokoll`, `/ton`, `/aufgaben`, `/lesbar`, `/pruefen`, `/rueckfragen`, `/titel` und `/anonym` |

### Der Terminal-Test

Bevor du das Plug-in verbindest, fragst du Jan direkt. Klappt das, ist die Verbindung später nur noch Eintragen.

Mac (Terminal öffnen mit Cmd + Leertaste, dann „Terminal“ tippen):

```
curl http://127.0.0.1:1337/v1/models
```

Windows (PowerShell öffnen):

```
Invoke-RestMethod -Uri http://127.0.0.1:1337/v1/models
```

Die Antwort zeigt den Namen deines Modells. Kommt „Connection refused“, läuft der Server nicht.

### Sicherheitseinstellungen im Plug-in

- **Vault-Werkzeuge** (Notizen lesen, anlegen, ändern) auf **Aus** stellen. Eine mit `@` eingebundene Notiz wird dann direkt mitgeschickt, das Modell muss sie nicht selbst öffnen. Das ist für kleine Modelle am sichersten.
- **RAG** und Embedding bleiben leer.
- Es werden keine MCP-Server eingetragen.
- Die Diagnose-Aufzeichnung (Full request capture) bleibt aus.

### Das Jan-Projekt

Das Projekt in Jan funktioniert ähnlich wie ein Vault: ein Ordner mit Dateien, ein Satz Regeln und für jedes Anliegen ein eigener Chat. Die Dateien sind für alle Chats im Projekt da, und die Regeln stehen einmal im Assistenten statt in jedem Prompt.

Jeder Chat beginnt mit „Anliegen:“ und einem Stichwort. Diese Stichworte kennt der Assistent aus den Projekt-Anweisungen:

| Stichwort | Was der Assistent tut |
| --- | --- |
| FRAGE | Beantwortet eine Frage zu einer Datei und nennt die Stelle |
| ANTWORT | Schreibt eine Antwort auf eine Kundennachricht, höchstens sechs Sätze, zuerst die Lösung, am Ende eine nächste Handlung |
| PROTOKOLL | Macht aus einer Mitschrift ein Protokoll im Aufbau der Vorlage und sortiert Unentschiedenes unter „offen“ |
| ABGLEICH | Legt Kundenwünsche neben Projektübersicht und Angebot und sortiert sie |
| ZAHLEN | Wertet eine Tabelle aus, mit Zwischensummen und Vergleich mit dem Angebot |
| VERTRAG | Erklärt einen Vertragstext in einfacher Sprache, ohne Rechtsberatung |
| STAND | Sagt, welcher Stand einer Zusage oder Zahl gilt, mit Datei und Datum |
| ABNAHME | Erstellt aus der Checkliste eine Prüfliste für das genannte Projekt |

### Wenn etwas hakt

| Was passiert | Was du tust |
| --- | --- |
| Das Plug-in findet den Server nicht | Prüfe, ob der Local API Server in Jan läuft. Probiere die Adresse mit `/v1` am Ende: `http://127.0.0.1:1337/v1` |
| Das Plug-in fragt nach einem Schlüssel | Trage `workshop` ein |
| Jan nennt Dateien, die es nicht gibt | Prüfe, ob alle Dateien eingelesen wurden, und nenne im Startsatz den Dateinamen |
| Jan ignoriert das Stichwort | Anweisungen kürzen und den Startsatz mit „Anliegen:“ beginnen |
| Antwort auf Englisch oder alles klein geschrieben | Den Standardtext des Assistenten ganz ersetzen. Der erste Absatz der Anweisungen muss stehen |
| Jan findet eine Datei nicht | Frage: „Zitiere die ersten zwei Sätze aus der Datei <Name>.“ Klappt es nicht, lade die Datei einzeln neu hoch |
| Sehr langsam, hohe Token-Zahl | Werkzeuge im Chat ausschalten, kleineres Modell wählen, neuen Chat beginnen, Anweisungen kürzen |
| Antwort bricht ab | Neuen Chat beginnen oder die Kontextgröße in den Modelleinstellungen erhöhen |
| Das Projekt klappt gar nicht | Dateien direkt im Chat anhängen. Stelle in den Einstellungen den Parse Mode auf „Inline“, falls es ihn bei dir gibt |

### Welches Modell passt zu welchem Arbeitsspeicher?

Der Arbeitsspeicher (RAM) entscheidet, welche Modelle bequem laufen. Als Faustregel gilt: Die Modelldatei sollte nicht viel mehr als die Hälfte bis zwei Drittel des Arbeitsspeichers belegen. Wer wenig Arbeitsspeicher hat, bekommt kürzere und ungenauere Antworten und prüft genauer. Das gehört zur Lektion.

Den Arbeitsspeicher findest du auf dem Mac im Apfel-Menü unter „Über diesen Mac“, unter Windows im Task-Manager auf dem Reiter „Leistung“.

## Der Ordner Jan-Dateien

Der Ordner `Jan-Dateien` enthält **dieselben 21 Notizen** wie die nummerierten Ordner, aber alle in einem Ordner ohne Struktur. Genau so lädst du sie in Aufgabe 01 in Jan hoch. In Obsidian ist der Ordner ausgeblendet (die Einstellung steht in `.obsidian/app.json`), er ist nur für Jan.

| Herkunft | Anzahl Notizen |
| --- | --- |
| `00 Posteingang` | 1 |
| `10 Kunden` | 11 |
| `30 Wissen` | 3 |
| `40 Journal` | 2 |
| `90 Vorlagen` | 4 |

Inhaltlich sind es dieselben Notizen. Nur die Obsidian-Verweise (`[[...]]`) sind durch einfache Namen ersetzt, weil Jan sie nicht auflöst.

**Wenn du selbst eine Notiz im Tresor änderst, ändere die Kopie in `Jan-Dateien` mit.** Sonst arbeiten Obsidian und Jan mit verschiedenen Ständen, und der Vergleich in der Auswertung stimmt nicht mehr.

## Bonus

Im Ordner [`Workshop/Bonus/`](KI-Workshop-Testtresor/Workshop/Bonus/) liegen drei Extras für danach:

| Datei | Inhalt |
| --- | --- |
| Anleitung Vault aufbauen | Schritt für Schritt zum eigenen Vault mit Ordnerstruktur, Vorlagen und Properties |
| Bonus Vault Radar einrichten | Das zweite Plug-in **Local LLM Helper** (Autor manimohans) mit Jan als Server. Vault Radar fasst die zuletzt geänderten Notizen zusammen, jeweils mit Verweis auf die Quelle |
| Abnahme pruefen und Regeln abgleichen | Das Modell wendet eine Checkliste auf einen Fall an und gleicht eine Zusage mit deinen Regeln ab. Du prüfst, was es nicht wissen kann |

## Datenschutz und Grundregeln

- **Lokal heißt: auf dem Laptop.** Die Modelle laufen in Jan auf deinem Rechner. Schalte die Websuche und MCP-Server in Jan aus.
- **Nur erfundene Daten im Tresor.** Lege in dein echtes Projekt keine Zugangsdaten, Passwörter oder Daten von Endkundinnen. Die Regeln dazu stehen in der Notiz [Was nicht ins Modell gehoert](KI-Workshop-Testtresor/30%20Wissen/Was%20nicht%20ins%20Modell%20gehoert.md).
- **Vault-Werkzeuge bleiben aus.** Das Plug-in kann dem Modell Werkzeuge für den Vault freigeben. Auf einem Laptop mit Kundendaten ist das ein echtes Risiko.
- **Prüfen bleibt Pflicht.** Das Modell formuliert, du urteilst. Nenne in jedem Auftrag die Quelle und prüfe sie.
- **Ein Chat pro Anliegen.** Das hält den Verlauf kurz, spart Tokens und Zeit, und das Modell vermischt nichts.

## Bekannte Grenzen

Die Namen von Menüs und Feldern können in deiner Version von Jan, Obsidian oder dem Plug-in anders lauten. Wenn eine Anleitung nicht genau zu dem passt, was du siehst, such die Funktion mit ähnlichem Namen. Diese Stellen sind besonders anfällig:

| Was | Wo es auftaucht |
| --- | --- |
| Terminal-Befehle (curl und PowerShell) gegen einen laufenden Jan-Server | Local LLM Hub einrichten |
| Verbindung über die Option „LM Studio“: kommen die Antworten auf Deutsch, mit oder ohne `/v1` in der Adresse | Local LLM Hub einrichten, Aufgabe 02 |
| Ob das Plug-in bei lokalen Modellen die Vault-Werkzeuge trotzdem erzwingt | Local LLM Hub einrichten |
| Menünamen von Jans Projekt-Funktion, Parse Mode und Kontextgröße | Jan einrichten, Aufgabe 01 |
| Ob Vault Radar mit dem Local LLM Helper und Jan läuft | Bonus |
| Ob das gewählte Modell brauchbares Deutsch schreibt | Alle Aufgaben |

Zu Jans Projekten gilt außerdem: Jan zerlegt jede hochgeladene Datei in kleine Textstücke (Chunks) und gibt dem Modell nur die passendsten. Das Modell sieht also nie die ganze Datei. Deshalb übersieht es manchmal Dinge, und bei „Fasse alles zusammen“ oder „Summiere alle Zeilen“ kann die Antwort lückenhaft werden. Nenne darum in jedem Startsatz den **Dateinamen** und prüfe jede Quelle.

## Häufige Fragen

**Brauche ich ein Konto bei einem KI-Anbieter?**
Nein. Jan und Obsidian laufen auf deinem Rechner.

**Muss ich beide Werkzeuge nutzen?**
Nein. Wenn nur eines läuft, machst du die Aufgaben in diesem einen. Den Vergleich in der Auswertung holst du später nach.

**Wie lange brauche ich insgesamt?**
Plane die Einrichtung mit 30 bis 45 Minuten ein, dazu zwei bis zehn Minuten pro Aufgabe. Wenn du Aufgaben 03 bis 10 in beiden Werkzeugen machst, verdoppelt sich das. Verteile es ruhig auf mehrere Abende.

**Warum steht im Plug-in „LM Studio“, obwohl ich Jan nutze?**
Das Plug-in kennt Jan nicht namentlich. Die Option „LM Studio“ spricht mit OpenAI-kompatiblen Servern, und Jans Server ist einer.

**Warum liegen die Notizen zweimal im Tresor?**
Obsidian arbeitet mit geordneten Ordnern und Verweisen, Jan mit einem Projekt aus losen Dateien. Der Ordner `Jan-Dateien` ist die Fassung für Jan und in Obsidian ausgeblendet.

**Wo ist die Falle?**
In Aufgabe 04. In den Notizen zu Sonnenkorn stehen zwei Hosting-Preise, und nur der neuere gilt.

**Kann ich den Tresor für mein eigenes Studio abwandeln?**
Ja. Tausche die erfundenen Notizen gegen eigene aus. In dein echtes Projekt gehören keine Zugangsdaten und keine Daten von Endkundinnen.

**Läuft das mit wenig Arbeitsspeicher?**
Mit kleinen Modellen ja, die Antworten sind aber kürzer und ungenauer. Kürze die Anweisungen und beginne für jedes Anliegen einen neuen Chat.

## Lizenz, Feedback, Kontakt

**Lizenz:** Das Repo enthält noch keine Lizenzdatei. Ohne Lizenz bleiben alle Rechte bei der Urheberin. Wenn andere das Material nutzen und anpassen dürfen sollen, ergänze eine `LICENSE`-Datei.

**Feedback:** Wenn etwas nicht so funktioniert, wie es beschrieben ist, oder ein Menü anders heißt, melde es als Issue in diesem Repo oder schreibe direkt.

**Kontakt:** Sophie Ischenko, Fundament Studio, [fundament-studio.de](https://fundament-studio.de), sophie@fundament-studio.de