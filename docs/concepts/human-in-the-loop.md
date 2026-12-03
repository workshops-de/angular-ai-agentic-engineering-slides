# Didaktisches Konzept: Human in the loop

Status: Entwurf zur Abstimmung. Stand: 2026-12-03.

Recherche mit Quellen: [Loop Engineering für Angular Teams](<../research/reports/Loop Engineering für Angular Teams.md>). Vorgänger: [Prompt Engineering mit Skills](./skills.md).

Titel der Lesson: **Angular - Human in the loop**. Loop Engineering bleibt der Begriff, den die Lesson erklärt.

## 1. Zielgruppe und Lernziele

Angular-Entwickler:innen, die Skills installieren, aufrufen und selbst schreiben können.

Am Ende können die Teilnehmenden:

1. erklären, warum parallele und autonome Arbeit einen klaren Prozess voraussetzt,
2. für jeden Schritt eines Ablaufs Artefakt, Prüfung, Stoppbedingung und menschliche Entscheidung benennen,
3. einen Test-Driven-Flow mit einem Agenten anwenden,
4. mit Context Engineering begründen, was in welche Session gehört,
5. die gängigen Frameworks einordnen,
6. eine Anforderung von der Idee bis zum geprüften Code durch einen Skill-Flow führen,
7. entscheiden, was sie übernehmen, anpassen oder selbst schreiben.

Nicht Teil der Lesson: Architektur, Guards, Guardrails und unbeaufsichtigte Läufe.

## 2. Dramaturgie

Roter Faden: Wer Arbeit abgeben will, braucht einen Prozess, dem er trauen kann. Wir verstehen den Prozess, dann den Kontext, dann die Werkzeuge, und wenden sie an.

Regel für die Folien: Die Task-Folie ist immer der Abschluss einer Sektion.

| # | Abschnitt | Leitfrage | Form | Min |
|---|-----------|-----------|------|-----|
| 1 | Motivation | Wie skaliert Arbeit mit Agenten? | Slides | 20 |
| 2 | Der allgemeine Flow, mit **Task 1:** One-Shot | Was passiert zwischen Idee und Code? | Slides + Übung | 55 |
| 3 | Test-Driven Development im Agentic Flow | Wer sagt "done"? | Slides + Demo | 40 |
| 4 | Context Engineering | Was muss in welche Session? | Slides + Verständnisfrage | 40 |
| 5 | Die Frameworks | Wer setzt das wie um? | Slides | 45 |
| 6 | Der Flow in der Praxis, mit **Task 2** bis **Task 5** | Wie fühlt sich das an? | Briefing + Übungen | 180 |
| 7 | Mein eigener Flow, mit **Task 6** | Was passt zu uns? | Slides + Übung | 45 |
| 8 | Abschluss und Ausblick | Was ändert sich bei fünf Agents? | Austausch + 1 Slide | 20 |

Die Zeiten sind ungeprüfte Richtwerte: zusammen 445 Minuten ohne Pausen, ohne Task 5 sind es 415. Möglicher Schnitt auf zwei Vormittage: nach Abschnitt 5.

## 3. Inhalte je Abschnitt

### 1. Motivation: Warum Prozesse und Frameworks?

- Bisher: eine Person, eine Session, ein Skill nach dem anderen.
- Ziel: Arbeit **parallel** (mehrere Agenten), **autark** (ein Agent hat alles, was er braucht) und **autonom** (er arbeitet ohne Rückfrage bis zu einem Prüfpunkt).
- Voraussetzung dafür: schriftliche Aufträge statt Gesprächswissen, prüfbare Ergebnisse, klare Stellen für Entscheidungen.
- Die Frameworks lohnen sich, weil sie für genau diese Fragen ausformulierte Antworten enthalten.
- Ehrlich einordnen: Für keines wurde ein kontrollierter Wirksamkeitsnachweis gefunden.
- Ausblick: Autonomie ohne Guardrails üben wir nicht. Das folgt später.

### 2. Der allgemeine Flow

**Klären, aufschreiben, freigeben, klein bauen, prüfen, lernen.**

| Schritt | Artefakt | Wer entscheidet |
|---------|----------|-----------------|
| Klären | beantwortete Fragen | Mensch |
| Aufschreiben | Spec mit Akzeptanzkriterien | Mensch gibt frei |
| Schneiden | Tickets als vertikale Slices | Mensch gibt frei |
| Bauen | Code und Tests | Agent |
| Prüfen | Testlauf, Review, App ausprobiert | Sensor und Mensch |
| Lernen | geschärfte Skills und Regeln | Mensch |

- Begriff Loop: Zyklen bis zu einer Stoppbedingung. "Loop Engineering" ist ein junger Name (Juni 2026) ohne Standarddefinition. Wir nutzen die weite Bedeutung.
- Jeder Schritt beantwortet: Was geht hinein, was kommt heraus, was prüft es, wann ist Schluss, wer entscheidet?
- Task 1 schließt den Abschnitt ab.

### 3. Test-Driven Development im Agentic Flow

- Rückgriff auf Red, Green, Refactor, jetzt als Teil des Agenten-Prozesses.
- Der Test ist die Stoppbedingung, die der Agent selbst ausführen kann.
- Akzeptanzkriterien kommen vom Menschen. Schreibt der Agent Code und Test allein, belegt Grün nur, dass beide zueinander passen.
- Seams vorher abstimmen: Auf welcher Ebene wird getestet?
- Typische Abkürzungen: Test anpassen statt Code, Test überspringen, Snapshot aktualisieren.
- Wie die Frameworks es halten: Pocock `tdd` (Refactoring gehört dort ins Review), Superpowers verlangt TDD, Spec Kit erzeugt Tests nur auf Wunsch.
- Angular-Signale, von billig zu teuer: Lint, `ng build`, `ng test` (Vitest), Browser Mode und E2E, Live-Browser. Gebündelt über einen Projektbefehl.
- Aufhänger: Der `angular-developer` verlangt in seiner `SKILL.md` nur `ng build`.

### 4. Context Engineering

Anschluss an die Subsection "The context window" aus der Skills-Lesson. Dort ging es um Platz, hier um bewusste Auswahl.

- Definition (Anthropic, 29.09.2025): "the set of strategies for curating and maintaining the optimal set of tokens (information) during LLM inference" ([Quelle](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)). Wortlaut vor dem Bau der Slide auf der Seite prüfen.
- Problem: Je mehr im Kontext liegt, desto unzuverlässiger wird der Abruf ("context rot").
- Ziel: so wenige Tokens wie möglich mit hohem Nutzen.

| Technik | Bedeutung | Im Flow der Übung |
|---------|-----------|-------------------|
| Compaction | Verlauf zusammenfassen und neu beginnen | `/compact`, `/handoff` |
| Structured note-taking | Wissen außerhalb des Kontexts ablegen | Spec, Tickets, `GLOSSARY.md` |
| Sub-Agents | Teilaufgabe in frischem Kontext, nur das Ergebnis zurück | Review in `code-review` |
| Just-in-time Retrieval | erst laden, wenn gebraucht | Skills und `references/` |

Brücke zu den Frameworks: Ihre Artefakte und Session-Schnitte sind angewandtes Context Engineering. Pocock hält Grilling, Spec und Tickets in **einem** Context Window und baut danach je Ticket mit frischem Kontext.

Keine eigene Aufgabe: Beobachtet wird in Task 3 und 4.

Verständnisfrage: "Ihr startet eine neue Session für Ticket 2. Was weiß der Agent noch, und woher?"

Die Folien aus `ki-software-engineer-slides/lessons/06-context-engineering` sind nur ein Gerüst. Die Aussage zur 60-%-Grenze nicht ohne Beleg übernehmen.

### 5. Die Frameworks

Zuerst der Vergleich, vom Allgemeinen zum Speziellen. Maßstab (eigener Vorschlag): Wie viel ist für das Team vorentschieden?

| Angebot | Was es ist | Vorentschieden | Voraussetzung |
|---------|------------|----------------|---------------|
| Matt Pocock Skills (v1.3.2) | Werkzeugkasten mit empfohlener Route | kleine Skills | GitHub, GitLab oder lokales Markdown |
| GitHub Spec Kit (v1.4.7) | Spec-Driven Toolkit | Phasen und Artefakte | Python, uv |
| Superpowers (v7.0.2) | Methodik als Plugin | Ablauf, TDD, Reviews | Agent mit Subagents |
| BMAD Method (v7.1.0) | agile Methode mit Personas | Rollen, Tickets, Status | Node, uv |

Danach je Angebot eine Folie: Herkunft, Flow, menschliche Gates, wer "done" feststellt, Stärke, Grenze.

Abschluss des Abschnitts: Warum wir mit Pococks Skills üben (klein, lesbar, der Mensch ruft jeden Schritt auf).

Vor dem Bau der Slides die Prüfliste im Recherchebericht abarbeiten. speckit.org nicht verlinken.

### 6. Der Flow in der Praxis

Briefing vor Task 2:

```
/grill-with-docs  →  /to-spec  →  /to-tickets  →  /implement (tdd, code-review)
                                                      ↑
                              fremde Meldung  →  /triage
```

- Installation als Kopie ins Projekt: `npx skills@latest add mattpocock/skills -a <agent>`. Nicht zusätzlich als Plugin, sonst ist jeder Skill doppelt da.
- Einmal `/setup-matt-pocock-skills`, Issue-Tracker: **lokales Markdown**. Spec und Tickets liegen unter `.scratch/<feature>/`.
- Vor `/implement` einen Branch anlegen: Der Skill committet auf den aktuellen Branch.
- Eigene Skills aus der Skills-Lesson deaktivieren. Skills wie `tdd` und `code-review` kann der Agent selbst aufrufen; ähnlich beschriebene eigene Skills konkurrieren damit.
- In Claude Code kollidiert `code-review` mit dem eingebauten `/code-review`.

### 7. Mein eigener Flow

- Leitsatz: **"Borrow the mechanisms, own the process."**
- Erst anpassen, dann neu schreiben.
- Nicht alles ist ein Skill: Konventionen in `AGENTS.md`, Erzwingbares ins Tooling.
- Größe beachten: Eine Ein-Satz-Änderung braucht keine Spec.
- Testen und zurückbauen: Was nichts mehr fängt, fliegt raus.

### 8. Abschluss und Ausblick

- Austausch: Was nehmt ihr mit, was ändert ihr an eurem Flow?
- Eine Ausblick-Folie: "Ein Agent und ein Flow funktioniert. Was ändert sich bei fünf Agents?"
- Beispiel **Vercel Board**: ein gemeinsames Message Board für Menschen und Agents. Es ist eine Koordinationsschicht und kein Entwicklungsprozess, deshalb steht es nicht im Vergleich aus Abschnitt 5.
- Was es zeigt: Aufgaben befristet reservieren, Abhängigkeiten, für Menschen anhalten, Erfolg über den Exit-Code eines Befehls (`tasks run`).
- Grenzen (Stand 2026-12-03): experimentell seit 18.11.2026, das gehostete Board braucht ein Vercel-Team, Daten nur in den USA, standardmäßig kann jedes Teammitglied alle Channels lesen. Quellen: [Blog](https://vercel.com/blog/introducing-vercel-board), [Docs](https://vercel.com/docs/board).
- Überleitung: Je mehr Agents autonom arbeiten, desto nötiger werden Guardrails.

## 4. Tasks

### Die Anforderung: Reading Board

Bewusst knapp formuliert, damit es etwas zu klären gibt:

> Ich möchte ein Reading Board. Ich suche ein Buch und ziehe es auf das Board. Dort sehe ich, was ich noch lesen möchte, was ich gerade lese und was ich fertig gelesen habe. Alles bleibt lokal im Browser. Nutze für Drag and Drop das Angular CDK.

Rahmen: Das Angular CDK (Drag and Drop) steht im Prompt. Speicherung im Local Storage, keine Persistenz über die API. Eine Musterlösung gibt es noch nicht. Sie ist später möglich; die `git_tag_completed` sind in den Tasks schon deklariert.

Offene Punkte (nur für Trainer:innen):

- Darf ein Buch zweimal auf dem Board liegen?
- Reihenfolge innerhalb einer Spalte?
- Entfernen und Rückgängig?
- Suche: ab wann, Laden, Fehler, keine Treffer?
- Was wird gespeichert: ISBN oder das ganze Buch?
- Was passiert bei defekten oder veralteten Daten im Local Storage?
- Bedienung mit der Tastatur und auf Touch-Geräten?

### Task 1: One-Shot (30 min)

Anforderung als einen Prompt geben, ohne Prozess, auf einem eigenen Branch. App ausprobieren und notieren: **Welche Entscheidungen hat der Agent still für euch getroffen?** Der Branch bleibt als Vergleich.

### Task 2: Grilling (30 min)

Neue Session, `/grill-with-docs` mit derselben Anforderung. Fragen beantworten, bis das gemeinsame Verständnis bestätigt ist. Danach mit der Liste aus Task 1 vergleichen. Die Session offen lassen.

### Task 3: Spec und Tickets (30 min)

In derselben Session `/to-spec`, dann `/to-tickets`. Spec lesen und korrigieren. Den Ticketschnitt prüfen: Ist jedes Ticket für sich vorführbar? Erst dann freigeben.

Context-Beobachtung: Wie voll ist das Context Window jetzt?

### Task 4: Implement (75 min)

Je Ticket neue Session und `/implement`. Nach jedem Ticket Tests, Review-Befunde und App prüfen. Ziel sind die ersten ein bis zwei Tickets, nicht das ganze Board.

Auswertung: Was war ohne das Gesprächswissen im Ticket enthalten, was fehlte? Vergleich mit Task 1.

### Task 5: Triage (30 min, optional)

Partner:in testet die App und schreibt eine knappe Meldung (Bug oder Wunsch) als Datei ins lokale Tracking. Die Besitzer:in führt `/triage` aus und entscheidet. `/triage` ist nur für Meldungen gedacht, die nicht aus dem eigenen Flow stammen.

### Task 6: Mein eigener Flow (45 min)

1. Den Flow für das eigene Team skizzieren: je Schritt Artefakt, Prüfung, Stoppbedingung, Entscheidung.
2. Einen Schritt streichen, ändern oder ergänzen.
3. Einen Skill (eigen oder kopiert) so anpassen, dass er mit `ng build` und Tests endet.
4. Einen Fehler einbauen und prüfen, ob der Ablauf ihn fängt.

## 5. Wiederverwendung

| Material | Entscheidung |
|----------|--------------|
| `ki-software-engineer-slides/lessons/07-agents-skills/tasks` (Requirements, Red, Green, Refactor, Abschluss) | als Beispiel für einen eigenen Flow in Abschnitt 7 |
| `ki-software-engineer-slides/lessons/06-context-engineering` | Gliederung übernehmen, Inhalt neu |
| Kanban Reading Board aus früheren Workshops | nur die Idee, als Prompt; Musterlösung vorerst offen |

## 6. Vorbereitung

1. Übungsprojekt: Buchsuche (API oder Mock), `@angular/cdk` für Drag and Drop vorinstalliert, Vitest eingerichtet, ein Projektbefehl für alle Prüfungen.
2. Tastaturbedienung beim CDK Drag and Drop prüfen, bevor sie Akzeptanzkriterium wird.
3. Pocock-Skills auf einen Commit festlegen (`skills-lock.json`).
4. Probelauf Task 1 bis 5 mit mindestens zwei Tools, auch um die Zeiten zu prüfen.
5. Lesson und Tasks unter `lessons/` anlegen (Englisch und Deutsch), Google Slides erstellen.

## 7. Offene Punkte

- Position der Lesson im Kurs und Zeitbudget.
- `docs/lessons.md` ist leer und sollte vor dem Anlegen der Lesson-Dateien gefüllt werden.
