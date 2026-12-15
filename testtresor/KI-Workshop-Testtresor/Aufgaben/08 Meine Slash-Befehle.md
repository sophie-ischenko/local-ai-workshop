---
tags: [aufgabe]
---
# 08 Meine Slash-Befehle

**Dauer:** etwa 15 Minuten. **Ziel:** Du legst drei nützliche Befehle an und benutzt sie an echten Notizen aus dem Tresor.

## So geht's
1. Öffne [[Slash-Befehle Bibliothek]]. Der Abschnitt „Einen Befehl anlegen“ zeigt den Dialog Feld für Feld.
2. Lege drei Befehle an, die du wirklich brauchst. Zum Einstieg passen `antwort`, `kurz` und `pruefen`.
3. Stelle bei jedem Befehl **Vault-Tools auf Aus**.
4. Markiere eine Nachricht aus [[Veraergerte Kundennachrichten]] (Nachricht 7 nur ohne Zugangsdaten) und rufe `/antwort` auf.
5. Rufe auf einer ganzen Notiz `/kurz` auf. Der Platzhalter ist `{content}`.
6. Rufe `/pruefen` auf dem Entwurf aus Schritt 4 auf: Findet er Zusagen, die du selbst prüfen musst?

## Prompt zum Kopieren

```
Antworte auf Deutsch. Schreibe eine ruhige, freundliche Antwort in höchstens sechs Sätzen auf diese Kundennachricht. Beginne mit der Lösung, danach kommt die Begründung. Erfinde keine Zusagen, Preise oder Termine, die nicht in der Nachricht oder in meinen Stichpunkten stehen.

{selection}
```

> [!note]- Was du erwarten kannst (erst nach dem Versuch öffnen)
> Der Befehl liefert in einem Schritt einen Entwurf. Ob er stimmt, siehst du erst, wenn du ihn mit dem Kontext-Block unter der Nachricht vergleichst. `/pruefen` listet Zahlen und Zusagen auf, aber auch er kann sich irren. Die Verantwortung bleibt bei dir.

## Prüfen
- [ ] Drei Befehle sind angelegt, Vault-Tools stehen bei jedem auf Aus.
- [ ] Der Entwurf ist auf Deutsch und hat höchstens sechs Sätze.
- [ ] Du hast mindestens eine Zusage im Entwurf selbst geprüft.
- [ ] Du hast einen Befehl für deinen eigenen Alltag geändert oder neu gebaut.

**Später:** Weitere Befehle stehen in der Bibliothek, zum Beispiel `protokoll`, `ton`, `lesbar` und `rueckfragen`.

Weiter: [[00 Stempelkarte]]
