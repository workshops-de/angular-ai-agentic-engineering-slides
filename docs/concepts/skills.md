# Didaktisches Konzept: Skills

Status: Entwurf zur Abstimmung. Stand: 2026-12-03.

## 1. Zielgruppe und Lernziele

Angular-Entwickler:innen, die Prompts und Instructions kennen und KI im Alltag nutzbar machen wollen.

Am Ende können die Teilnehmenden:

1. einen fertigen Skill installieren, gezielt aufrufen und seine Wirkung am Code prüfen,
2. Aufbau, Aktivierung und Progressive Disclosure erklären,
3. entscheiden, was in AGENTS.md/Rules gehört und was in einen Skill,
4. einen eigenen Skill schreiben, testen und im Team teilen.

Voraussetzung aus früheren Blöcken: Prompt Engineering, Instructions, Context Engineering (Context Window, Tokens).

## 2. Dramaturgie (ca. 2 Stunden, Vorschlag)

Erst erleben, dann verstehen, dann selbst bauen. Jeder Abschnitt folgt 4-MAT.

| # | Abschnitt | Form | Min |
|---|-----------|------|-----|
| 0 | Anknüpfen: "Was schreibt ihr immer wieder in den Prompt?" | Gespräch | 5 |
| 1 | Das Angular-Team liefert Skills | 3 Slides | 10 |
| 2 | **Task 1:** Gleicher Prompt, mit und ohne Skill | Übung + Auswertung | 30 |
| 3 | Blick in den Skill: Ordner, `SKILL.md`, Referenzen | Slides + Live | 10 |
| 4 | Der Standard: Herkunft, Spezifikation, Tool-Support | Slides | 10 |
| 5 | Aktivierung, Progressive Disclosure, Context Window | Slides + **Task 2** | 20 |
| 6 | Skills im Team, Abgrenzung zu AGENTS.md | Slides + Diskussion | 10 |
| 7 | **Task 3 + 4:** Eigenen Skill bauen und Trigger testen | Übung | 25 |

## 3. Inhalte je Abschnitt

### Das Angular-Team liefert Skills

- `angular-developer`: Code und Architektur. `SKILL.md` plus Referenzdateien, die je Thema geladen werden.
- `angular-new-app`: neue App mit der Angular CLI. Nur eine `SKILL.md`.
- Installation: `npx skills add https://github.com/angular/skills`
- Gepflegt in `angular/angular`, gespiegelt nach `angular/skills`.
- Quellen: <https://angular.dev/ai/agent-skills>, <https://github.com/angular/skills>

### Der Standard

- Oktober 2025: Anthropic führt Agent Skills ein.
- 18. Dezember 2025: Veröffentlichung als offener Standard (agentskills.io).
- Später an die Agentic AI Foundation übergeben (Datum vor dem Bau der Slide prüfen).
- Pflichtfelder: `name` (max. 64 Zeichen, wie der Ordner), `description` (max. 1024 Zeichen).
- Optional: `license`, `compatibility`, `metadata`, `allowed-tools` (experimentell).
- Ordner: `scripts/`, `references/`, `assets/`.

### Aktivierung

- Automatisch: Das Modell entscheidet anhand der `description`.
- Explizit: `/skill-name`.
- Steuerung (Claude Code, VS Code; nicht Teil der Basisspezifikation): `disable-model-invocation`, `user-invocable`.
- Automatisch heißt nicht zuverlässig. In einem [Vercel-Eval](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) (Next.js 16, Januar 2026) wurde der Skill in 56 % der Fälle nie aufgerufen. Pass-Rate: ohne Doku 53 %, Skill 53 %, Skill mit Hinweis in AGENTS.md 79 %, Doku-Index in AGENTS.md 100 %.

### Progressive Disclosure und Context Window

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

### Skills im Team

- Versioniert und reviewbar im Repo, wie Code.
- `skills-lock.json` hält Quelle und Commit fremder Skills fest.
- Fremde Skills vor der Nutzung lesen: Sie enthalten Anweisungen und ggf. Skripte.
- Ablageorte unterscheiden sich: Claude Code dokumentiert `.claude/skills/`, nicht `.agents/skills/`. Cursor nutzt `.cursor/skills/`.

| Gehört in AGENTS.md / Rules | Gehört in einen Skill |
|-----------------------------|-----------------------|
| gilt bei jeder Aufgabe | gilt nur bei bestimmten Aufgaben |
| kurz: Konventionen, Befehle | Ablauf, Beispiele, Referenzen, Skripte |

## 4. Tasks

### Task 1: Gleicher Prompt, mit und ohne Skill (30 min)

1. Starter ohne Skills, ohne AGENTS.md, ohne Angular-MCP.
2. Neue Session, vorgegebenen Prompt ausführen, Ergebnis committen.
3. Zurück auf den Startstand, Skill installieren, neue Session, **gleicher Prompt mit `/angular-developer`**.
4. Beide Diffs mit einer Scorecard vergleichen.

Prompt-Idee: "Baue ein Formular zum Anlegen eines Buchs. Lade die Verlage vom Server. Zeige Validierungsfehler an."

Scorecard: Build grün? Signal Forms? `httpResource` statt manuellem `subscribe`? `inject()` und Signals? Fehlermeldungen barrierefrei? Tests vorhanden?

Trainer-Hinweise:

- Ergebnisse streuen. In Paaren arbeiten und im Plenum sammeln.
- Der Unterschied kann bei starken Modellen klein sein. Prompt vor jedem Kurs mehrfach testen und ein Vergleichsergebnis als Reserve bereithalten.
- "Der Skill brachte wenig" ist ein gültiges Ergebnis und leitet zu Evals über.

### Task 2: Skill-Röntgen (10 min)

- Welche Dateien hat der Agent gelesen? Wie viel Kontext ist belegt?
- Gleicher Auftrag ohne `/`: Wird der Skill von selbst aktiviert?

### Task 3: Von der Instruction zum Skill (15 min)

Die Refactoring-Instructions aus dem Prompt-Engineering-Block in einen Skill umbauen: kurze `SKILL.md`, Details nach `references/`.

### Task 4: Trigger testen (10 min)

Drei Prompts, die den Skill auslösen sollen, und drei, die ihn nicht auslösen dürfen. `description` nachschärfen.

Bonus: Skill mit Skript, das die Konventionen prüft (Validation Loop).

## 5. Wiederverwendung aus `ki-software-engineer-slides`

Quelle: `lessons/07-agents-skills`.

| Material | Entscheidung |
|----------|--------------|
| Why, "What is a Skill?", Shape, Dateistruktur | übernehmen, Beispiel auf Angular umstellen |
| Progressive loading | übernehmen und korrigieren: "no context penalty" und "unlimited" sind zu absolut |
| Authoring Best Practices, Patterns, Extract-Run-Refine | übernehmen |
| Before/After, Link zu skills.sh | übernehmen, Sicherheitshinweis ergänzen |
| `.cursor/skills`-Pfade | je nach Kurs-Tool anpassen |
| Rules, AGENTS.md (`rule-files.md`) | in den Instructions-Block, hier nur die Abgrenzung |
| Task "Migrate to a Skill" | Basis für Task 3 |
| 6 Tasks zu Requirements und Red-Green-Refactor | in den Block "Agentic Workflows" verschieben |

Neu zu erstellen: Angular Skills, Task 1 und 2, Herkunft des Standards, Aktivierung, Context Window, Skills im Team.
