---
name: slide-creator
description: Erstellt und überarbeitet Workshop-Folien in Google Slides didaktisch sauber. Nutze diesen Skill immer, wenn Folien, Slides, ein Foliensatz, ein Kapitel oder eine Sektion für eine Lesson neu gebaut, ergänzt, umsortiert, aktualisiert oder geprüft werden sollen, auch wenn nur "mach Slides dazu" gesagt wird. Auslöser: "Slides erstellen", "Folien bauen", "Slides aktualisieren", "Slide-Update prüfen", "Folien absichern", "Google Slides Review".
---

# Slide Creator

Folien sollen Wissen verankern, nicht Aufgaben beschreiben. Die Teilnehmenden
müssen verstehen, **was** ein Mittel ist und **warum** es existiert, bevor sie
damit arbeiten.

## Vorbereitung

1. **Präsentation bestimmen.** Lies `lessons/<lesson>/lesson.yml`, Feld
   `google_slide_id`. Fehlt der Eintrag, höre auf und frage nach.
2. **Musterlösung prüfen**, nur wenn das Repo das Submodule `sample-solution`
   hat: `git submodule update sample-solution`, Stand im Branch `solution`
   prüfen. Ohne Submodule entfällt der Schritt.
3. **Ist-Stand lesen.** Folien samt Text lesen, bevor du etwas änderst. Andere
   arbeiten in derselben Präsentation. Vorhandene Folien löschst oder
   überschreibst du nur nach Absprache.

## Ablauf wählen

| Anlass | Ablauf |
|--------|--------|
| Neue Folien, neues Kapitel, größerer Umbau | A |
| Bestehende Folien prüfen oder punktuell ändern | B |

## A: Neu erstellen

1. **Didaktik lesen:** [references/didactics.md](references/didactics.md).
2. **Gliederung vorlegen**, noch ohne Folien zu bauen: je Sektion Leitfrage,
   Folien mit Kernaussage, übernommen oder neu. Auf Bestätigung warten. Ein
   falscher roter Faden kostet nach dem Bauen ein Vielfaches.
3. **Vorhandenes Material suchen** (andere Decks, Submodule mit Slides,
   Lesson-Texte) und nutzen.
4. **Fakten prüfen.** Daten, Zahlen und Versionsangaben an der Originalquelle
   bestätigen. Nicht Bestätigtes weglassen oder kennzeichnen.
5. **Bauen** nach den Regeln unter "Folien bauen".
6. **Sichtprüfung** (siehe unten).
7. **Übergeben:** Folienbereiche je Sektion mit Deep-Link, offene Punkte, was
   nicht geprüft wurde.

## B: Prüfen und ändern

1. **Änderung klären:** Was hat sich inhaltlich geändert?
2. **Kandidaten suchen:** Folientext und Sprechernotizen durchsuchen, lieber zu
   breit als zu eng.
3. **Kandidaten vorlegen**, je mit Foliennummer, Auszug und Deep-Link
   `https://docs.google.com/presentation/d/<presentationId>/edit#slide=id.<slideId>`.
   Den Scope bestätigen lassen.
4. **Gegen [didactics.md](references/didactics.md) prüfen** und Lücken nennen.
5. **Umsetzen**, wenn verlangt. Danach Sichtprüfung.

## Folien bauen

- Foliensprache ist **Englisch**. Die Absprache mit dem Nutzer läuft auf Deutsch.
- Titel kurz und einzeilig.
- Aufzählungen: höchstens 4 Punkte, je höchstens 70 Zeichen.
- Was nicht auf die Folie passt, gehört in die Sprechernotizen.
- Zusammenhänge, Abläufe und Vergleiche als Grafik oder Tabelle zeigen.
- Platzhalter für fehlendes Material sichtbar mit `TODO` markieren.

| Layout          | Wann verwenden                                          |
| --------------- | ------------------------------------------------------- |
| Title Slide     | neues Hauptthema im Deck                                |
| Section header  | Beginn jeder Sektion                                    |
| Main Point      | eine Aussage, Regel oder Verständnisfrage               |
| Little What     | ein Satz, der den Begriff erklärt                       |
| Why             | das Problem, das ein Feature löst                       |
| How             | wie wir es nutzen                                       |
| What            | Beispiele                                               |
| Task            | Aufgabe beginnt, **letzte Folie der Sektion**           |
| What If?        | Neugier auf Grenzfälle und Transfer                     |
| Lessons Learned | Zusammenfassung eines Kapitels                          |

### Layout-IDs

Lies die Layout-IDs immer aus der **Zielpräsentation**
(`layouts(objectId,layoutProperties)`). Sie unterscheiden sich zwischen
Präsentationen. [references/layouts.md](references/layouts.md) zeigt nur ein
Beispiel.

### Mehrere Master und Reihenfolge

- Eine Präsentation kann mehrere Master haben. `createSlide` lehnt ein Layout ab
  ("not present in the current master"), wenn an der Einfügestelle ein anderer
  Master gilt. Füge dann mit `insertionIndex` hinter einer Folie ein, die den
  gewünschten Master nutzt, statt ans Ende anzuhängen.
- Die Schlussfolie bleibt am Ende, fremde Planungsfolien bleiben, wo sie sind.
- Beim Umsortieren Zielreihenfolge festlegen und je Folie ein
  `updateSlidesPosition` von vorne nach hinten senden. Danach die Reihenfolge
  auslesen und vergleichen.

### Code-Folien

- Code allein: [references/code-window.md](references/code-window.md)
- Code mit Erklärung: [references/code-window-explanation.md](references/code-window-explanation.md)
- Farben: [references/code-highlight-theme.md](references/code-highlight-theme.md)
- Highlighting-Bereiche erzeugt
  [scripts/highlight_code.py](scripts/highlight_code.py). Indizes nie von Hand
  zählen.

## Sichtprüfung

Jede neue oder geänderte Folie als Vorschaubild ansehen. Achte auf umgebrochene
Wörter in Formen, Überläufe, unpassende Zentrierung und Überdeckung. Korrigieren
und erneut ansehen. Konntest du nicht alle prüfen, sage das.

## Werkzeuge

Je nach eingerichtetem Google-Slides-MCP-Server heißen die Tools anders. Die
Referenzdateien nutzen die Namen der linken Spalte.

| matteoantoci/google-slides-mcp | claude.ai Google Slides |
|--------------------------------|-------------------------|
| `get_presentation`             | `read_presentation`     |
| `summarize_presentation`       | `read_presentation` mit Feldmaske auf den Folientext |
| `get_page`                     | `read_slide_page`       |
| (je nach Version)              | `read_slide_page_thumbnail` |
| `batchUpdate`                  | `update_presentation`   |
