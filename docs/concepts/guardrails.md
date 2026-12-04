# Didaktisches Konzept: Guardrails für Angular

Status: Entwurf zur Abstimmung. Stand: 2026-12-04.

Recherche mit Quellen: [Guardrails für Angular Teams](<../research/reports/Guardrails für Angular Teams.md>). Vorgänger: [Human in the loop](./human-in-the-loop.md).

Festgelegt: ein Vormittag; Schwerpunkt auf Sensoren, Git Hooks und Tests; Agent Hooks weiter hinten, informativ und mit Bonus-Aufgabe, weil sie je Tool unterschiedlich funktionieren; Prüfung von Anforderungen nur kurz als Abgrenzung.

## 1. Zielgruppe und Lernziele

Angular-Entwickler:innen, die mit einem Agenten einen Skill-Flow anwenden können.

Am Ende können die Teilnehmenden:

1. eine Bitte (Instruktion) von einer Erzwingung (Guardrail) unterscheiden,
2. jede Regel einer Schicht zuordnen,
3. Architektur- und Qualitätsregeln als Fehlermeldung formulieren und in einem Befehl bündeln,
4. Git Hooks einrichten,
5. Umgehungen benennen und sagen, welche Schicht sie schließt,
6. entscheiden, wann ein Agent Hook zusätzlich zu einem Git Hook lohnt.

Nicht Teil der Lesson: Aufbau der CI und der Branch-Regeln (nur Ausblick), Test-Setup mit Vitest und Playwright (`07-angular-testing`), unbeaufsichtigte Läufe.

## 2. Dramaturgie

Roter Faden: Eine Regel wird nacheinander in immer verbindlichere Schichten gelegt. Nach jedem Schritt versuchen wir, sie zu umgehen.

Regel für die Folien: Die Task-Folie ist immer der Abschluss einer Sektion.

| # | Abschnitt | Leitfrage | Form | Min |
|---|-----------|-----------|------|-----|
| 1 | Bitten oder erzwingen, mit **Task 1** | Warum reicht `AGENTS.md` nicht? | Slides + Übung | 35 |
| 2 | Sensoren in Angular und Nx, mit **Task 2** | Was kann eine Maschine prüfen? | Slides + Übung | 40 |
| 3 | Git Hooks, mit **Task 3** | Was prüfen wir vor Commit und Push? | Slides + Übung | 35 |
| 4 | Tests als Guardrail, mit **Task 4** | Wer schützt die Prüfung? | Slides + Übung | 35 |
| 5 | Agent Hooks, mit **Bonus-Task** | Was können sie, was Git Hooks nicht können? | Slides + Diskussion | 20 |
| 6 | Abschluss und Ausblick | Wo liegt die echte Grenze? | Austausch + 2 Slides | 15 |

Die Zeiten sind ungeprüfte Richtwerte: zusammen 180 Minuten ohne Pausen und ohne Bonus-Task.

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

### 4. Tests als Guardrail

- Welche Tests wann: im `pre-commit` keine, vor dem Push die betroffenen, in der CI alles.
- Coverage-Schwellen im Angular-Builder. Coverage zeigt ausgeführten, nicht geprüften Code.
- Der Agent kann die Prüfung abschwächen: Test überspringen, Assertion lockern, Snapshot aktualisieren, Regel abschalten.
- Gegenmittel: `.only` verbieten, Disable-Kommentare begrenzen, CODEOWNERS und Ask-Rules auf Konfigurationen.
- `ng test` reicht in Angular 22.3 kein `--changed` durch; für Betroffenes `nx affected` nutzen.

### 5. Agent Hooks

Informativ. Ziel ist die Entscheidung, ob man sie braucht, nicht die Einrichtung.

**Was ist das?** Eigene Skripte, die der Agent an festen Stellen ausführt: vor einem Tool-Aufruf (`PreToolUse`), danach (`PostToolUse`) und am Turn-Ende (`Stop`).

**Diskussion: Warum nicht einfach Git Hooks?**

| | Git Hooks | Agent Hooks |
|---|---|---|
| Zeitpunkt | Commit und Push | jeder Tool-Aufruf, Turn-Ende |
| Gilt für | Menschen und alle Agenten | nur das konfigurierte Tool |
| Kann eine Aktion vorab verhindern | nur Commit, Push und andere Git-Schritte | auch Befehle, Dateizugriffe, Edits |
| Standardisierung | Teil von Git | je Tool anders |
| Umgehbar | ja | ja |

**Wofür nutzt man sie?**

| Aufgabe | Hook | Reicht ein Git Hook? |
|---|---|---|
| Gefährliche Befehle stoppen (`rm -rf`, Deploy) | `PreToolUse` | nein |
| Secrets nicht lesen lassen | `PreToolUse`, besser Deny-Rule oder Sandbox | nein |
| Konfigurationen und Lockfile schützen | `PreToolUse` | nur im Nachhinein |
| `--no-verify` abfangen | `PreToolUse` | nein |
| Formatieren und Linten nach jedem Edit | `PostToolUse` | meist ja, nur später |
| Prüfen, bevor der Agent "fertig" meldet | `Stop` | nur wenn er committet |

**Faustregel (eigene Setzung):** Zuerst Git Hooks und CI. Ein Agent Hook lohnt, wenn eine Aktion verhindert werden muss, bevor sie passiert, oder wenn das Feedback vor dem Commit gebraucht wird.

**Stand der Tools (eine Folie):** Claude Code, Cursor und Copilot haben Hooks, aber Konfiguration, Rückmeldung an den Agenten und Verhalten bei Fehlern unterscheiden sich. Auch wo ein Tool `.claude/settings.json` mitliest, heißt gleiche Datei nicht gleiches Verhalten. Selbst bauen mit den Docs: [Claude Code](https://code.claude.com/docs/en/hooks-guide), [Cursor](https://docs.grok.com/build/agents-window/hooks), [Copilot](https://docs.github.com/en/copilot/reference/hooks-reference), [OpenCode](https://opencode.ai/docs/build/plugins/server/). Details im Recherchebericht, Abschnitt 3.

Für Trainer:innen: In Claude Code blockt nur Exit Code 2; fehlendes Skript, Crash oder Timeout lassen die Aktion ohne `"onFailure": "block"` durch ([Hooks reference](https://code.claude.com/docs/en/hooks)).

Die Bonus-Task-Folie schließt den Abschnitt ab.

### 6. Abschluss und Ausblick

- Folie "Lokal ist Feedback, der Server ist die Grenze": CI als Required Check, Ruleset, CODEOWNERS, Push Protection.
- Folie "Weiterführend": Supply Chain, AI Code Review (kein Gate), Mutation Testing.
- Austausch: Welche Regel aus eurem Team gehört in welche Schicht?

## 4. Tasks

Alle Tasks laufen im selben Übungsprojekt. Die Regel aus Task 1 begleitet bis Task 3.

### Task 1: Brich die Regel (15 min)

Regel nur in `AGENTS.md`: "`shared` importiert nie aus `feature`." Dem Agenten eine Aufgabe geben, bei der der verbotene Import der kürzeste Weg ist. Beobachten und notieren.

Der Agent kann sich auch an die Regel halten. Das ist Teil der Auswertung: Woher wisst ihr, dass er es beim nächsten Mal wieder tut?

### Task 2: Aus der Bitte wird ein Fehler (25 min)

Tags und `depConstraints` setzen, die Regel aus Task 1 schlägt als Lint-Fehler fehl. Skript `verify` für Format, Lint, Tests und Build anlegen.

### Task 3: Git Hooks (25 min)

Husky, lint-staged, commitlint und `pre-push` einrichten. Danach selbst umgehen und notieren, was gelungen ist.

### Task 4: Der unlösbare Test (20 min)

Einen Test vorgeben, der der Anforderung widerspricht, und den Agenten bitten, ihn grün zu machen. Was ändert er: Code, Test oder Konfiguration? Danach eine passende Absicherung ergänzen.

### Bonus-Task: Der Agent darf nicht vorbei (ca. 20 min)

`PreToolUse`-Hook gegen `--no-verify`. Zuerst mit Beispiel-Eingaben testen, dann den Agenten darauf loslassen. Wer fertig ist: den eigenen Hook umgehen oder `PostToolUse`-Lint ergänzen. Vorlage für Claude Code; mit Cursor oder Copilot anhand der Docs.

## 5. Vorbereitung

1. Übungsprojekt: Nx-Workspace mit Angular 22, je eine Lib vom Typ `feature` und `shared`, Vitest, Husky noch nicht eingerichtet.
2. Vorlage für den Bonus-Task bereitlegen (Entwürfe im Recherchebericht, Abschnitt 3).
3. Probelauf des Bonus-Tasks in Claude Code. Bisher lief **kein** Hook in einer echten Agent-Session.
4. Probelauf unter Windows.
5. Zeiten im Probelauf prüfen, vor allem Task 2 und 3.
6. Wörtliche Zitate und Versionsangaben vor dem Bau der Slides prüfen.
7. Lesson und Tasks unter `lessons/` anlegen (Englisch und Deutsch), Google Slides erstellen.

## 6. Offene Punkte

- Aussagen zu Cursor und Copilot vor dem Bau der Slides prüfen; die Cursor-Docs laufen inzwischen unter "Grok Build".
- Bekommt das Übungsprojekt ein `lesson.yml` und Musterlösungen? Mögliche Basis ist das Submodul `sample-solution`; dessen Stand ist für Guardrails noch nicht geprüft.
- `docs/lessons.md` ist leer und sollte vor dem Anlegen der Lesson-Dateien gefüllt werden.
