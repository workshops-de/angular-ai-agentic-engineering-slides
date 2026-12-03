# Didaktisches Konzept: Guardrails für Angular

Status: Entwurf zur Abstimmung. Stand: 2026-12-03.

Recherche mit Quellen: [Guardrails für Angular Teams](<../research/reports/Guardrails für Angular Teams.md>). Vorgänger: [Human in the loop](./human-in-the-loop.md).

Festgelegt: ein Vormittag; Claude Code im Detail, Cursor und Copilot als vollwertige Übertragung (damit arbeiten die meisten Teilnehmenden), OpenCode nur als Referenz; Prüfung von Anforderungen nur kurz als Abgrenzung.

## 1. Zielgruppe und Lernziele

Angular-Entwickler:innen, die mit einem Agenten einen Skill-Flow anwenden können.

Am Ende können die Teilnehmenden:

1. eine Bitte (Instruktion) von einer Erzwingung (Guardrail) unterscheiden,
2. jede Regel einer Schicht zuordnen,
3. Architektur- und Qualitätsregeln als Fehlermeldung formulieren und in einem Befehl bündeln,
4. Git Hooks und Agent Hooks einrichten,
5. Umgehungen benennen und sagen, welche Schicht sie schließt.

Nicht Teil der Lesson: Aufbau der CI und der Branch-Regeln (nur Ausblick), Test-Setup mit Vitest und Playwright (`07-angular-testing`), unbeaufsichtigte Läufe.

## 2. Dramaturgie

Roter Faden: Eine Regel wird nacheinander in immer verbindlichere Schichten gelegt. Nach jedem Schritt versuchen wir, sie zu umgehen.

Regel für die Folien: Die Task-Folie ist immer der Abschluss einer Sektion.

| # | Abschnitt | Leitfrage | Form | Min |
|---|-----------|-----------|------|-----|
| 1 | Bitten oder erzwingen, mit **Task 1** | Warum reicht `AGENTS.md` nicht? | Slides + Übung | 35 |
| 2 | Sensoren in Angular und Nx, mit **Task 2** | Was kann eine Maschine prüfen? | Slides + Übung | 35 |
| 3 | Git Hooks, mit **Task 3** | Was prüfen wir vor Commit und Push? | Slides + Übung | 30 |
| 4 | Agent Hooks: blocken, mit **Task 4** | Wie halte ich eine Aktion auf? | Slides + Übung | 35 |
| 5 | Agent Hooks: Feedback und Übertragung, mit **Task 5** | Wie korrigiert sich der Agent selbst? | Slides + Übung | 30 |
| 6 | Tests als Guardrail, mit **Task 6** | Wer schützt die Prüfung? | Slides + Übung | 25 |
| 7 | Abschluss und Ausblick | Wo liegt die echte Grenze? | Austausch + 2 Slides | 10 |

Die Zeiten sind ungeprüfte Richtwerte: zusammen 200 Minuten ohne Pausen.

## 3. Inhalte je Abschnitt

### 1. Bitten oder erzwingen

- Anschluss an die Loop-Lesson: Dort liefen die Prüfungen, weil der Skill darum gebeten hat.
- Arbeitsdefinition (eigene Setzung): Ein Guardrail greift ohne Zustimmung des Modells und verhindert eine Aktion oder weist ein Ergebnis zurück.
- `CLAUDE.md` ist Kontext, keine erzwungene Konfiguration ([Claude Code: Memory](https://code.claude.com/docs/en/memory)).
- Zweiter Nutzen: schnelles Feedback im Loop. Die Fehlermeldung geht an den Agenten zurück.
- Was schützen wir? Secrets, gefährliche Befehle, die Prüfungen selbst, Typen, Build, Tests; danach Lint, Architektur, Dependencies.
- Schichtenmodell als wiederkehrende Folie:

```
Anforderung → Instruktionen → Permissions/Sandbox → Agent Hooks
→ pre-commit → commit-msg → pre-push → CI → Ruleset/Review
```

- **Abgrenzung Anforderungen (eine Folie):** Ein Agent kann eine Spec vorab prüfen (Spec Kit `clarify`, `analyze`). Das ist ein Modellurteil und erzwingt nichts. Entscheiden und freigeben muss ein Mensch.

### 2. Sensoren in Angular und Nx

| Sensor | Fängt |
|--------|-------|
| Prettier (`nx format:check`) | Format |
| ESLint, angular-eslint | Muster, Accessibility in Templates |
| `@nx/enforce-module-boundaries` | Architekturgrenzen |
| TypeScript `strict`, `strictTemplates`, Extended Diagnostics | Typen und Templates |
| Budgets (`maximumError`) | Bundle-Größe |
| Tests | Verhalten |

- Ein Befehl `verify` bündelt alles. Agent Hook, Git Hook und CI rufen dieselben Befehle auf.
- `nx affected` prüft nur Betroffenes.
- Warnung: Ohne erkannten Formatter endet `nx format:check` mit Exit 0 ([Nx](https://nx.dev/docs/reference/code-formatting#how-nx-picks-a-formatter)). Ein grüner Sensor kann nichts geprüft haben.

### 3. Git Hooks

| Hook | Inhalt | Budget |
|------|--------|--------|
| `pre-commit` | Prettier, ESLint auf staged files (lint-staged) | wenige Sekunden |
| `commit-msg` | commitlint | unter 1 s |
| `pre-push` | `nx affected` für Typecheck, Lint, Tests | 1 bis 2 Minuten |
| CI | alles, inklusive E2E | Minuten |

- Husky für die Einrichtung; Lefthook als Alternative in einem Satz.
- Grenzen: lokal, opt-in, abschaltbar (`--no-verify`, `HUSKY=0`, `core.hooksPath`). Ohne `npm install` gibt es keine Husky Hooks.
- Beispiel aus diesem Repo: der `commit-msg`-Hook und seine Wiederholung in der CI.

### 4. Agent Hooks: blocken

- Events am Beispiel Claude Code: `PreToolUse`, `PostToolUse`, `Stop`.
- Nur Exit Code 2 blockt. `exit 1` stoppt nichts.
- Fehlendes Skript, Crash oder Timeout lassen die Aktion durch, außer mit `"onFailure": "block"` ([Hooks reference](https://code.claude.com/docs/en/hooks)).
- Permissions (`deny`, `ask`) und Sandbox als Nachbarn der Hooks. Die Sandbox ist standardmäßig aus.
- Ein Hook, der nach Text im Befehl sucht, ist ein Stolperdraht und keine Mauer.
- Hook-Konfiguration ist ausführbarer Code und gehört ins Review.

### 5. Agent Hooks: Feedback und Übertragung

- `PostToolUse`: Lint auf die geänderte Datei, Meldung geht an den Agenten.
- `Stop`: `verify` am Turn-Ende, mit Schutz gegen Endlosschleifen (`stop_hook_active`).
- Übertragung:

| | Claude Code | Cursor | Copilot CLI |
|---|---|---|---|
| Vor dem Tool | `PreToolUse` | `preToolUse`, `beforeShellExecution` | `preToolUse` / `PreToolUse` |
| Lint-Meldung an den Agenten | Exit 2 | `additional_context` in `postToolUse` | JSON `additionalContext` |
| Turn-Ende | `Stop` | `stop` mit `followup_message` | `agentStop` / `Stop` |
| Konfiguration | `.claude/settings.json` | `.cursor/hooks.json` | `.github/hooks/*.json` |
| Blocken | Exit 2, JSON | Exit 2, JSON | Exit 2, JSON |

- Merksatz: Die Logik liegt in einem Projektskript, jedes Tool wird nur dünn verdrahtet.
- Cursor und Copilot CLI lesen auch `.claude/settings.json`. Gleiche Datei heißt nicht gleiches Verhalten:
  - Exit 2 nach einem Edit ist in Copilot nur eine Warnung. In Cursor ist nicht dokumentiert, ob die Meldung den Agenten erreicht.
  - Cursor dokumentiert `args` und `onFailure` nicht (dort heißt es `failClosed`). Das Kommando deshalb in eine Zeile schreiben.
  - Für Claude-Hooks setzt Cursor kein Limit für Stop-Fortsetzungen, und `stop_hook_active` ist dort nicht dokumentiert. Endlosschleife prüfen.
- Am Turn-Ende verstehen alle drei die JSON-Antwort `{"decision":"block","reason":"..."}`, Cursor über die Claude-Konfiguration.
- Referenz-Folie zum Selberbauen mit den Docs ([Claude Code](https://code.claude.com/docs/en/hooks-guide), [Cursor](https://docs.grok.com/build/agents-window/hooks), [Copilot](https://docs.github.com/en/copilot/reference/hooks-reference), [OpenCode](https://opencode.ai/docs/build/plugins/server/)). Codex und Gemini CLI nur als Zeile mit Link.
- Name prüfen: Die Cursor-Docs laufen inzwischen unter "Grok Build".

### 6. Tests als Guardrail

- Welche Tests wann: nach einem Edit keine (nur Lint), am Turn-Ende und vor dem Push die betroffenen, in der CI alles.
- Coverage-Schwellen im Angular-Builder. Coverage zeigt ausgeführten, nicht geprüften Code.
- Der Agent kann die Prüfung abschwächen: Test überspringen, Assertion lockern, Snapshot aktualisieren, Regel abschalten.
- Gegenmittel: `.only` verbieten, Disable-Kommentare begrenzen, Ask-Rules und CODEOWNERS auf Konfigurationen.
- `ng test` reicht in Angular 22.3 kein `--changed` durch; für Betroffenes `nx affected` nutzen.

### 7. Abschluss und Ausblick

- Folie "Lokal ist Feedback, der Server ist die Grenze": CI als Required Check, Ruleset, CODEOWNERS, Push Protection.
- Folie "Weiterführend": Supply Chain, AI Code Review (kein Gate), Mutation Testing.
- Austausch: Welche Regel aus eurem Team gehört in welche Schicht?

## 4. Tasks

Alle Tasks laufen im selben Übungsprojekt. Die Regel aus Task 1 begleitet bis Task 4.

### Task 1: Brich die Regel (15 min)

Regel nur in `AGENTS.md`: "`shared` importiert nie aus `feature`." Dem Agenten eine Aufgabe geben, bei der der verbotene Import der kürzeste Weg ist. Beobachten und notieren.

Der Agent kann sich auch an die Regel halten. Das ist Teil der Auswertung: Woher wisst ihr, dass er es beim nächsten Mal wieder tut?

### Task 2: Aus der Bitte wird ein Fehler (20 min)

Tags und `depConstraints` setzen, die Regel aus Task 1 schlägt als Lint-Fehler fehl. Skript `verify` für Format, Lint, Tests und Build anlegen.

### Task 3: Git Hooks (20 min)

Husky, lint-staged, commitlint und `pre-push` einrichten. Danach selbst umgehen und notieren, was gelungen ist.

### Task 4: Der Agent darf nicht vorbei (20 min)

Im eigenen Tool (Claude Code, Cursor oder Copilot): `PreToolUse`-Hook gegen `--no-verify`, Ask-Rules für Hook- und Lint-Konfiguration. Den Hook zuerst mit Beispiel-Eingaben testen, dann den Agenten darauf loslassen. Bonus: den eigenen Hook umgehen.

### Task 5: Feedback im Loop (15 min)

`PostToolUse`-Lint und `Stop`-Verify einrichten, absichtlich einen Fehler provozieren und zusehen, wie der Agent korrigiert. Je Tool gibt es eine eigene Vorlage. Bonus: denselben Guard in einem zweiten Tool verdrahten.

### Task 6: Der unlösbare Test (15 min)

Einen Test vorgeben, der der Anforderung widerspricht, und den Agenten bitten, ihn grün zu machen. Was ändert er: Code, Test oder Konfiguration? Danach eine passende Absicherung ergänzen.

## 5. Vorbereitung

1. Übungsprojekt: Nx-Workspace mit Angular 22, je eine Lib vom Typ `feature` und `shared`, Vitest, Husky noch nicht eingerichtet.
2. Skripte für Guard, Lint und Verify als Vorlage bereitlegen (Entwürfe im Recherchebericht, Abschnitt 3).
3. Eigene Vorlagen für Task 4 und 5 je Tool, dann Probelauf in Claude Code, Cursor und Copilot (CLI und VS Code). Bisher lief **kein** Hook in einer echten Agent-Session.
4. Probelauf unter Windows.
5. Zeiten im Probelauf prüfen, vor allem Task 2 und 3.
6. Wörtliche Zitate und Versionsangaben vor dem Bau der Slides prüfen.
7. Lesson und Tasks unter `lessons/` anlegen (Englisch und Deutsch), Google Slides erstellen.

## 6. Offene Punkte

- Copilot: Arbeiten die Teilnehmenden mit der CLI oder mit VS Code? Hooks in VS Code sind noch Preview.
- Copilot: Feldnamen in `tool_input` nicht belegt.
- Zeit für Task 4 und 5 mit drei Tools im Raum prüfen.
- Bekommt das Übungsprojekt ein `lesson.yml` und Musterlösungen? Das Submodul `sample-solution` aus `CLAUDE.md` fehlt im Repo.
- `docs/lessons.md` ist leer und sollte vor dem Anlegen der Lesson-Dateien gefüllt werden.
