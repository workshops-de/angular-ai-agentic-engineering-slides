# Didaktisches Konzept: Prompt Engineering mit Skills

Status: Entwurf zur Abstimmung. Stand: 2026-12-03.

## 1. Zielgruppe und Lernziele

Angular-Entwickler:innen, die KI im Alltag nutzbar machen wollen. Viele kennen Prompts und Instructions. Das Tool ist frei: Claude Code, Cursor, Copilot oder OpenCode.

Am Ende können die Teilnehmenden:

1. einen fertigen Skill installieren, gezielt aufrufen und seine Wirkung am Code prüfen,
2. Prompt-Techniken und Anweisungsmuster in einem Skill erkennen und selbst anwenden,
3. entscheiden, was in den Prompt, in AGENTS.md oder in einen Skill gehört,
4. erklären, warum der Kontext das Ergebnis bestimmt, samt Aktivierung und Progressive Disclosure,
5. einen eigenen Skill schreiben, testen und vorstellen.

Der Block ist der **Einstieg**: Er setzt kein Wissen über Context Engineering voraus, sondern motiviert es.

## 2. Dramaturgie (ca. 6 Stunden 15 plus Pausen)

Grundsatz: Wir bauen Fähigkeiten auf und lassen Zeit zum Anwenden und Auswerten. Die Zeiten sind Richtwerte.

Roter Faden: Das Ergebnis wird besser. Warum? Weil ein gut gebauter Text im Kontext liegt. Wie ist er gebaut, wo legt man ihn ab, und was ist Kontext?

Prompt Engineering hat hier drei Orte, an denen dieselben Techniken wirken:

| Ablage | Wann im Kontext | Wofür |
|--------|-----------------|-------|
| Prompt | einmalig | der konkrete Auftrag |
| AGENTS.md | immer | allgemeine Regeln |
| Skill | bei Bedarf | Aufgaben und Abläufe |

Brücke zum nächsten Thema: Formulieren ist Prompt Engineering, die Frage, wann etwas geladen wird, ist Context Engineering.

| # | Abschnitt | Leitfrage | Form | Min |
|---|-----------|-----------|------|-----|
| 0 | Einstieg und Briefing | Woran erkenne ich "besser"? | Slides | 20 |
| 1 | **Task 1:** Gleicher Prompt, mit und ohne Skill | Merkt man einen Unterschied? | Übung + Auswertung | 45 |
| 2 | Subsection "The context window" | Was sieht das Modell, und warum ist das begrenzt? | Slides + Verständnisfrage | 35 |
| 3 | Kapitel AGENTS.md | Was soll der Agent immer wissen? | Slides + Verständnisfrage | 25 |
| 4 | Kapitel Agent Skills | Was braucht er nur manchmal? | Slides + Demo | 45 |
| 5 | Prompt-Techniken mit **Task 2** (Technik-Safari) | Wie schreibt man den Inhalt? | Slides + Übung | 75 |
| 6 | Wohin gehört das? | Prompt, AGENTS.md oder Skill? | Aktivierungs-Slide | 20 |
| 7 | Skills from the community mit **Test-Task** (Marmicode, Vitest Browser Mode) | Was muss ich nicht selbst erfinden, und wem vertraue ich? | Slides + Übung | 45 |
| 8 | **Eigenen Skill** schreiben und testen | Wie mache ich das selbst? | Übung | 45 |
| 9 | Skills vorstellen, Abschluss | Was haben die anderen gebaut? | Präsentation | 20 |

Regel für die Folien: Die Task-Folie ist immer der Abschluss einer Sektion. Alles zum Lösen steht davor, danach beginnt eine neue Sektion.

Beide Kapitel folgen demselben Bogen: Problem, Begriff, Aufbau, Wirkung, Standard, Grenzen, Verständnisfrage, Merksatz. Erst nach der Erklärung wird mit dem Mittel gearbeitet (Task 1 ist der bewusste Aufhänger).

Standards, an den Originalquellen geprüft: AGENTS.md von OpenAI im August 2025 veröffentlicht, seit 9. Dezember 2025 Gründungsprojekt der Agentic AI Foundation. Agent Skills im Dezember 2025 als offener Standard veröffentlicht, am 22. Oktober 2026 an die AAIF übergeben.

Bei fünf Vormittagen reicht der Block in den zweiten. Schnitt nach Abschnitt 4.

Abschnitt 6 erklärt nur, was man für Progressive Disclosure braucht: Was liegt im Context Window, und warum ist es begrenzt? Alles Weitere gehört in den folgenden Block Context Engineering.

## 3. Inhalte je Abschnitt

### AGENTS.md als gemeinsame Basis

- Alle Beispiele nutzen `AGENTS.md`.
- Claude Code liest `AGENTS.md` ab v2.1.277, standardmäßig aber nur, wenn weder im Arbeitsverzeichnis noch darüber eine `CLAUDE.md` liegt ([Doku](https://code.claude.com/docs/en/memory)).
- Gibt es beides, bindet `CLAUDE.md` die Datei mit `@AGENTS.md` ein.
- OpenCode liest `AGENTS.md` und ersatzweise `CLAUDE.md`.

### Das Angular-Team liefert Skills

- `angular-developer`: Code und Architektur. `SKILL.md` plus Referenzdateien, die je Thema geladen werden.
- `angular-new-app`: neue App mit der Angular CLI. Nur eine `SKILL.md`.
- Installation: `npx skills add https://github.com/angular/skills`
- Gepflegt in `angular/angular`, gespiegelt nach `angular/skills`.
- Quellen: <https://angular.dev/ai/agent-skills>, <https://github.com/angular/skills>

### Prompt-Techniken

Details und Fundstellen: [skills-prompt-techniques.md](./skills-prompt-techniques.md).

- Im Angular Skill sichtbar: Instruction, Few-Shot (im weiten Sinn), vereinzelt Role.
- Dort nicht oder kaum: Chain-of-Thought, Iterative. Sie werden auf Slides als Techniken für den Prompt im Gespräch ergänzt, ohne eigene Übung.
- Zusätzliche Muster: Entscheidungsregel, erst prüfen dann handeln, negative Regel mit Begründung, Fallback, Selbstprüfung, Verweis statt Inhalt.

### Wohin gehört das? (Aktivierungs-Slide)

Die Gruppe ordnet gemeinsam zu: Prompt, AGENTS.md oder Skill. Erst abstimmen, dann auflösen.

| Aussage | Auflösung | Warum |
|---------|-----------|-------|
| "We use pnpm, not npm." | AGENTS.md | gilt immer |
| "Move the button on the detail page to the right." | Prompt | einmaliger Auftrag |
| "This is how we create a new Nx library." | Skill | Ablauf, nur bei Bedarf |
| "No `any` types." | AGENTS.md, besser zusätzlich Lint-Regel | gilt immer und ist prüfbar |
| "This is how we migrate a form to Signal Forms." | Skill | wiederkehrende, abgegrenzte Aufgabe |

Abschlussfrage: "Was erklärt ihr der KI immer wieder?" Die Antworten sind Ideen für Task 3.

Merksatz: AGENTS.md gilt bei jeder Aufgabe und bleibt kurz (Konventionen, Befehle). Ein Skill gilt bei bestimmten Aufgaben und trägt Ablauf, Beispiele, Referenzen, Skripte.

### Der Standard

- Oktober 2025: Anthropic führt Agent Skills ein.
- 18. Dezember 2025: Veröffentlichung als offener Standard (agentskills.io).
- 22. Oktober 2026: Übergabe an die Agentic AI Foundation.
- Pflichtfelder: `name` (max. 64 Zeichen, wie der Ordner), `description` (max. 1024 Zeichen).
- Optional: `license`, `compatibility`, `metadata`, `allowed-tools` (experimentell).
- Ordner: `scripts/`, `references/`, `assets/`.

### Aufbau eines Skills (Pflicht vor Task 3)

- Ordner mit `SKILL.md`: Frontmatter (`name`, `description`) und Anweisungen.
- `references/`, `scripts/`, `assets/`: wann man was nutzt.
- Ablageort je Tool.
- Eine gute und eine schlechte `description` im Vergleich.
- Material: "Shape of SKILL.md" und "Skill file structure" aus den Slidev-Slides. Dort ergänzen: Regeln für `name` und `description`, Ablageorte außer `.cursor/skills`.

### Aktivierung

- Automatisch: Das Modell entscheidet anhand der `description`.
- Explizit, je nach Tool: `/skill-name` (Claude Code, VS Code Copilot), `@skill-id` (OpenCode), Cursor vor dem Kurs prüfen.
- Steuerung (Claude Code, VS Code; nicht Teil der Basisspezifikation): `disable-model-invocation`, `user-invocable`.
- Automatisch heißt nicht zuverlässig. In einem [Vercel-Eval](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) (Next.js 16, Januar 2026) wurde der Skill in 56 % der Fälle nie aufgerufen. Pass-Rate: ohne Doku 53 %, Skill 53 %, Skill mit Hinweis in AGENTS.md 79 %, Doku-Index in AGENTS.md 100 %.

### Progressive Disclosure, Context Window und Kontext auslagern

Am installierten `angular-developer` gemessen (Schätzung: 4 Zeichen je Token):

| Stufe | Wann im Kontext | Umfang |
|-------|-----------------|--------|
| 1: `name` + `description` | immer | ca. 130 Tokens |
| 2: `SKILL.md` | bei Aktivierung | ca. 3.000 Tokens |
| 3: einzelne Referenz, z. B. `signal-forms.md` | bei Bedarf | ca. 7.000 Tokens |
| alle 44 Referenzen (zum Vergleich) | praktisch nie | ca. 43.000 Tokens |

Kernaussagen:

- Viele Skills sind günstig, aber nicht kostenlos: Jede Beschreibung belegt Platz.
- Ein aktivierter Skill bleibt in der Konversation.
- Claude Code: Das Budget für die Skill-Liste ist 1 % des Context Windows. Nach einer Compaction bleiben je Skill die ersten 5.000 Tokens, zusammen höchstens 25.000 ([Doku](https://code.claude.com/docs/en/skills), vor dem Bau der Slide nachprüfen).

Gezeigt statt als Aufgabe, weil Anzeige und Verhalten je Agent verschieden sind.

Abbildungen (gezeichnet, ohne Screenshots):

1. Die drei Stufen mit Tokenzahlen.
2. "Progressive disclosure, live": das Context Window in drei Zuständen (Sessionstart, Aufruf, gelesene Referenzen) am Beispiel von Task 1.
3. Optional live: derselbe Auftrag ohne expliziten Aufruf. Greift der Skill von selbst?

Kontext auslagern:

| Technik | Was im Hauptkontext landet |
|---------|----------------------------|
| `references/` | nur die gelesenen Dateien |
| `scripts/` | nur die Ausgabe, nicht der Code (solange der Agent das Skript nicht liest) |
| Subagent, z. B. `context: fork` | nur das Ergebnis; toolabhängig |

### Skills im Team

- Versioniert und reviewbar im Repo, wie Code.
- `skills-lock.json` hält Quelle und Commit fremder Skills fest.
- Fremde Skills vor der Nutzung lesen: Sie enthalten Anweisungen und ggf. Skripte.
- Ablageorte unterscheiden sich: Claude Code dokumentiert `.claude/skills/`, nicht `.agents/skills/`. OpenCode liest beide. Für Cursor und Copilot die Pfade vor dem Kurs prüfen.

## 4. Tasks

### Task 1: Gleicher Prompt, mit und ohne Skill (45 min)

**Vorher theoretisch klar (Briefing in Abschnitt 1):**

- Skill installieren und im eigenen Tool explizit aufrufen
- Signal Forms: Formularmodell als Signal
- `httpResource`: Daten lesen als Signal
- Angular Aria Combobox: Autocomplete mit Tastaturbedienung

Wie der Skill intern funktioniert, bleibt bewusst offen.

**Aufgabe:** "Neues Buch anlegen"

> Baue ein Formular zum Anlegen eines Buchs. Den Verlag wählt man über ein Autocomplete, die Verlage kommen vom Server. Zeige Validierungsfehler an.

**Ablauf:**

1. Vom Startstand zwei Branches anlegen: `without-skill` und `with-skill`.
2. Auf `without-skill`: **neue Session**, Prompt ausführen, committen.
3. Auf `with-skill`: Skill installieren, **neue Session**, gleicher Prompt mit explizitem Aufruf des Skills.
4. Beide Ergebnisse mit der Scorecard vergleichen und die App ausprobieren.

Alternative ohne Branches: Änderungen samt neuer Dateien verwerfen. Auch dann **neue Session** starten.

**Scorecard** (jeder Punkt steht so im Skill):

| Prüfung | Ohne | Mit |
|---------|------|-----|
| `ng build` läuft ohne Fehler | | |
| Formular nutzt Signal Forms | | |
| Kein `null` im Formularmodell | | |
| Kein `[disabled]`, `min`, `max` an Feldern mit `[formField]` | | |
| Verlage werden mit `httpResource` gelesen | | |
| `value()` ist mit `hasValue()` abgesichert | | |
| Autocomplete nutzt `ngCombobox` | | |
| Autocomplete ist nur mit der Tastatur bedienbar | | |

Trainer-Hinweise:

- Ergebnisse streuen, auch wegen unterschiedlicher Tools und Modelle. In Paaren arbeiten und im Plenum sammeln.
- Verglichen wird je Person mit und ohne Skill, nicht Tool gegen Tool.
- Das Übungsrepository enthält **kein KI-Setup**. Das Deaktivieren persönlicher Skills, Regeln und MCP-Server steht bewusst nicht in der Aufgabe, weil die Teilnehmenden es noch nicht kennen.

### Task 2: Technik-Safari (30 min)

In Paaren den in Task 1 installierten Skill untersuchen. Nur drei Dateien: `SKILL.md`, Ausschnitte aus `references/signal-forms.md`, `references/migrations.md`.

Ergebnis ist eine Tabelle: Technik oder Muster, Zitat, vermuteter Zweck. Eigene Namen sind erlaubt, die Begriffe kommen in der Auswertung.

Auswertungsfragen:

1. Welche bekannte Technik fehlt? Warum wohl?
2. Welches Muster würdet ihr in eure AGENTS.md übernehmen?
3. Bonus: Wo widerspricht sich der Skill?

Trainer-Hinweis: Der Ablageort des Skills hängt vom Tool ab. Vor dem Start zeigen, wo er liegt.

### Task 3: Schreib deinen eigenen Skill (45 min)

Einzeln oder in Paaren. Eigene Ideen sind ausdrücklich erwünscht: "Was erklärst du der KI immer wieder? Was nervt dich im Alltag?"

Vorschläge, falls die Idee fehlt:

| Skill | Was er tut |
|-------|------------|
| Meine Korrekturen | setzt um, was ihr am Ergebnis von Task 1 noch ändern würdet (der Branch `with-skill` zeigt es) |
| Component Review | prüft eine Component gegen die Team-Konventionen |
| Commit & PR | schreibt Conventional Commit und PR-Beschreibung aus dem Diff |
| Test-Schreiber | erzeugt Tests nach dem Muster des Projekts |
| Signal-Forms-Migration | stellt ein bestehendes Formular um |
| Requirements-Interview | fragt nach, bis eine User Story mit Akzeptanzkriterien steht |
| Nx-Library | legt eine Library nach den Architekturregeln an |

Schritte:

1. Idee wählen und in einem Satz beschreiben, wann der Skill greifen soll.
2. Kurze `SKILL.md` schreiben, Details nach `references/`. Mindestens zwei Muster aus der Safari bewusst einsetzen.
3. Wie in Task 1 vergleichen: derselbe Auftrag ohne und mit eigenem Skill. Vorher festlegen, woran du "besser" erkennst. Danach nachschärfen und erneut prüfen.
4. Trigger testen: drei Prompts, die den Skill auslösen sollen, und drei, die ihn nicht auslösen dürfen.

Bonus: Skill mit Skript, das das Ergebnis prüft (Validation Loop).

### Abschluss: Skills vorstellen (20 min)

Per Screensharing, je Person oder Paar etwa 2 Minuten, freiwillig bei großen Gruppen:

- Welches Problem löst der Skill?
- Kurze Demo oder Blick in die `SKILL.md`
- Welche Technik habt ihr eingesetzt, und woran habt ihr gemerkt, dass sie hilft?
- Was hat nicht auf Anhieb funktioniert?

## 5. Wiederverwendung aus `ki-software-engineer-slides`

Quellen: `lessons/07-agents-skills` und `lessons/04-prompt-engineering`.

| Material | Entscheidung |
|----------|--------------|
| Prompt-Techniken, 4-Schritte-Prozess, Best Practices (`04`) | übernehmen, Vue-Beispiele auf Angular umstellen |
| Tasks aus `04` | prüfen: setzen Cursor und ein vorhandenes Projekt voraus |
| Why, "What is a Skill?", Shape, Dateistruktur | übernehmen, Beispiel auf Angular umstellen |
| Progressive loading | übernehmen und korrigieren: "no context penalty" und "unlimited" sind zu absolut |
| Authoring Best Practices, Patterns, Extract-Run-Refine | übernehmen; Patterns und Best Practices nur als Zusammenfassung der Safari |
| Before/After, Link zu skills.sh | übernehmen, Sicherheitshinweis ergänzen |
| `.cursor/skills`-Pfade | je nach Kurs-Tool anpassen |
| Rules, AGENTS.md (`rule-files.md`) | Einstieg und Abgrenzung; Aussage "Claude: no native support" korrigieren |
| Task "Migrate to a Skill" | später nutzen, setzt vorhandene Instructions voraus |
| 6 Tasks zu Requirements und Red-Green-Refactor | in den Block "Agentic Workflows" verschieben; Requirements-Interview dient als Ideenvorschlag in Task 3 |

Neu zu erstellen: Angular Skills, Task 1 bis 3, Muster im Skill, Ablageorte, Herkunft des Standards, Aktivierung, Context Window, Skills im Team. Neue Folien entstehen in Google Slides auf Englisch (`/slide-creator`).

## 6. Vorbereitung (Kurs nächste Woche)

1. Übungsprojekt (`angular-ai-agentic-engineering-workshop`): Angular 22 mit Nx (`@nx/angular` 24.1.0 erlaubt Angular < 23). **Gar kein KI-Setup** im Repo: keine `AGENTS.md`, `CLAUDE.md`, Skill-Ordner, Tool-Regeln oder MCP-Konfiguration. Dazu ein Mock für die Verlage. `@angular/aria` vorinstallieren, damit beide Läufe gleich starten. **Vitest Browser Mode mit Playwright und Chromium** muss für den Test-Task eingerichtet sein, denn der Marmicode-Skill ändert keine Testkonfiguration.
2. Probelauf Task 1 und 2 mit mindestens zwei Tools. Davon hängen Prompt und Scorecard ab.
3. Lesson und Tasks unter `lessons/` anlegen (Englisch und Deutsch).
4. Google Slides erstellen. Ziel steht in `lessons/01-prompte-engineering/lesson.yml`.
