# Guardrails für Angular Teams

Stand aller Angaben: 3. Dezember 2026. Grundlage sind offizielle Docs, Specs und Quellcode; Praxisberichte und eigene Setzungen sind als solche markiert. Baut auf [Loop Engineering für Angular Teams](<./Loop Engineering für Angular Teams.md>) auf: "guides vs. sensors", "wer sagt done" und die Angular-Signalstaffel werden dort erklärt und hier nur genutzt.

**Kurzfassung:** Eine Instruktion bittet, ein Guardrail erzwingt. Für Angular-Teams trägt ein einziger Projektbefehl (`verify`), den Agent-Hook, Git-Hook und CI gleichermaßen aufrufen. Agent-Hooks und Git-Hooks sind schnelles Feedback, **keine Sicherheitsgrenze**. Die Grenze liegt serverseitig (CI, Ruleset, Review) und auf Betriebssystemebene (Sandbox).

**Seit der letzten Recherche oder entgegen verbreitetem Wissen:**

- **OpenCode ist in Version 2.** V1-Plugins laufen nicht mehr, Hook-API und Permission-Format sind neu ([Migrate from V1](https://opencode.ai/docs/migrate-v1/)).
- **Cursor heißt seit dem 30.11.2026 "Grok Build"** ([Ankündigung im Cursor-Forum](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)). Damit ist der offene Punkt "Cursor-Docs leiten auf Grok Build um" aus dem Loop-Bericht geklärt.
- **Gemini CLI** wurde für Consumer-Zugänge am 18.06.2026 durch Antigravity CLI abgelöst; Enterprise- und API-Key-Nutzung bleibt ([Google](https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)).
- **`ng test` in Angular 22.3 reicht keine Vitest-Argumente durch:** Das Builder-Schema der 22.3.x-Linie kennt kein `runnerArgs`, also auch kein `--changed` ([22.3.x](https://github.com/angular/angular-cli/blob/22.3.x/packages/angular/build/src/builders/unit-test/schema.json), auf [`main`](https://github.com/angular/angular-cli/blob/main/packages/angular/build/src/builders/unit-test/schema.json) vorhanden).

## 1. Grundlagen

### Was ist ein Guardrail?

Für "Guardrail" in Agentic Coding wurde keine Standarddefinition gefunden. **Arbeitsdefinition (eigene Setzung):** Ein Guardrail ist eine Kontrolle, die ohne Zustimmung des Modells greift und eine Aktion verhindert oder ein Ergebnis zurückweist. In Böckelers Vokabular ist das vor allem ein *computational* (deterministischer) Sensor, dazu computational guides wie Permissions. *Inferential* Kontrollen (AI-Review, LLM-Judge) urteilen semantisch, sind aber nicht deterministisch ([Böckeler, Harness engineering](https://martinfowler.com/articles/harness-engineering.html)).

### Warum nicht einfach in `CLAUDE.md` / `AGENTS.md` schreiben?

- "Claude treats CLAUDE.md files and auto memory as context. They aren't enforced configuration." Wer eine Aktion unabhängig vom Modell blockieren will, nimmt einen `PreToolUse`-Hook ([Claude Code: Memory](https://code.claude.com/docs/en/memory)).
- "If something has to happen every time, make it a hook, a deny rule, or a managed setting." ([Best practices](https://code.claude.com/docs/en/best-practices))
- GitHub formuliert dasselbe: Hooks führen Code aus, statt das Modell zu bitten ([Hooks for GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/hooks)).
- Auch `prompt`- und `agent`-Hooks fragen ein Modell und sind damit nicht deterministisch ([Best practices](https://code.claude.com/docs/en/best-practices)).

**Zweiter Grund: Feedback im Loop.** Ein Check, den der Agent selbst auslöst und dessen Fehlermeldung zu ihm zurückfließt, lässt ihn korrigieren, bevor ein Mensch hinschaut. Böckeler empfiehlt Fehlermeldungen, die für das Modell geschrieben sind (etwa Lint-Messages mit Korrekturhinweis) und Kontrollen so weit links wie möglich ([Harness engineering](https://martinfowler.com/articles/harness-engineering.html)). Umgekehrt: Ein Agent mit Zugriff auf Tests kann fehlschlagende Tests löschen, statt den Bug zu beheben. ImpossibleBench misst solches Ausnutzen von Tests systematisch ([arXiv 2510.20270](https://arxiv.org/abs/2510.20270); Preprint).

**Grenze:** Computational Sensors fangen Struktur zuverlässig (Stil, Duplikate, Architekturdrift, Coverage), aber nicht Fehldiagnosen, Overengineering oder missverstandene Anforderungen. "Correctness is outside any sensor's remit if the human didn't clearly specify what they wanted" ([Böckeler](https://martinfowler.com/articles/harness-engineering.html)).

### Was lohnt sich zu schützen?

Priorisierung ist ein Vorschlag.

| Prio | Schutzgut | Mechanismus |
|---|---|---|
| 1 | Secrets (lesen, committen, pushen) | Read-Deny, Sandbox, Push Protection |
| 1 | Gefährliche Befehle (`rm -rf`, Force Push, Deploy) | Sandbox, Permissions, `PreToolUse` |
| 1 | Umgehen der Prüfungen (`--no-verify`, `HUSKY=0`) | `PreToolUse`, CI als Wiederholung |
| 1 | Abschwächen der Prüfungen (Tests skippen, Regeln abschalten, Budgets anheben) | CODEOWNERS, Ask-Rules, Lint-Optionen, Review |
| 1 | Typen, Build, Tests | `verify`, CI als Required Check |
| 2 | Formatierung, Lint | `PostToolUse`, `pre-commit` |
| 2 | Architekturgrenzen | `@nx/enforce-module-boundaries` |
| 2 | Dependencies / Supply Chain | Release-Alter, Install-Skripte, Dependency Review |
| 2 | Geschützte Dateien (Lockfile, CI, Hook-Config) | Permissions, `PreToolUse`, CODEOWNERS |
| 3 | Bundle Budgets | `ng build` (Production) |
| 3 | Accessibility | angular-eslint Template-Regeln, axe |
| 3 | Commit Messages | `commit-msg` + CI |
| 3 | Security-Muster | Code Scanning, AI-Review als Ergänzung |

### Schichtenmodell

Eigene Synthese. Je weiter unten, desto langsamer und schwerer zu umgehen.

| # | Schicht | Art | Kann der Agent sie umgehen? | Typischer Inhalt |
|---|---|---|---|---|
| 0 | Anforderung, Akzeptanzkriterien | guide, Mensch | ja | was "richtig" heißt |
| 1 | Instruktionen (`AGENTS.md`, Skills) | guide, inferential | ja | Konventionen, Befehle |
| 2 | Permissions und Sandbox | computational, präventiv | Permissions teilweise, Sandbox schwer | Dateien, Netz, Befehle |
| 3 | Agent-Hooks | computational | teilweise | Befehle blocken, Lint nach Edit, `verify` am Turn-Ende |
| 4 | `pre-commit` | computational | ja | Format, Lint auf staged files |
| 5 | `commit-msg` | computational | ja | Conventional Commits |
| 6 | `pre-push` | computational | ja | affected Typecheck/Tests |
| 7 | CI | computational + optional inferential | nein, solange Workflow und Config geschützt sind | alles, vollständig |
| 8 | Ruleset / Review | Server-Gate, Mensch | nur mit Bypass-Recht | Required Checks, CODEOWNERS |

Zwei Regeln für die Folien: **Alles, was lokal geprüft wird, wird in CI wiederholt.** Und: **Alle Schichten rufen dieselben Befehle auf** (z. B. `npm run verify`), sonst driften sie auseinander.

## 2. Git Hooks

### Git selbst

| Hook | Wann | Abbruch bei Exit ≠ 0 | Umgehbar |
|---|---|---|---|
| `pre-commit` | vor dem Erfragen der Message | Commit | `git commit --no-verify` |
| `commit-msg` | mit Datei der Message (`$1`), auch bei `git merge` | Commit/Merge | `--no-verify` |
| `pre-push` | vor der Übertragung, Refs auf stdin | Push | `git push --no-verify` |

Quelle: [githooks](https://git-scm.com/docs/githooks), [git push](https://git-scm.com/docs/git-push). `pre-merge-commit` deckt Merges ab; `prepare-commit-msg` wird durch `--no-verify` **nicht** unterdrückt ([githooks](https://git-scm.com/docs/githooks)). Stolperfalle: `git commit -n` bedeutet `--no-verify` ([git commit](https://git-scm.com/docs/git-commit)), `git push -n` aber `--dry-run` ([git push](https://git-scm.com/docs/git-push)). Über `core.hooksPath` lässt sich das Hook-Verzeichnis umbiegen ([git config](https://git-scm.com/docs/git-config)).

### Husky (v9.1.7)

```bash
npm install --save-dev husky
npx husky init
```

`init` legt `.husky/pre-commit` an und ergänzt das `prepare`-Script ([Get started](https://typicode.github.io/husky/get-started.html)). Jede Datei in `.husky/` mit Hook-Namen ist ein POSIX-Shell-Skript. Weitere Punkte aus dem [How To](https://typicode.github.io/husky/how-to.html):

- Abschalten: `git commit -n`, `HUSKY=0 git ...`, oder dauerhaft in `~/.config/husky/init.sh`.
- In CI/Docker `HUSKY=0` setzen; fehlt Husky bei Production-Installs, `"prepare": "husky || true"`.
- GUI-Clients mit Node-Versionsmanagern brauchen die `PATH`-Einrichtung in `init.sh`.
- Liegt `package.json` nicht im Git-Root: `"prepare": "cd .. && husky frontend/.husky"`.

### lint-staged (v17.6.3) und commitlint (v21.3.0)

lint-staged führt Befehle nur auf Dateien mit staged changes aus, sichert vorher per `git stash`, blendet ungestagte Änderungen teilweise gestagter Dateien aus und fügt Fixes wieder zum Index hinzu ([README](https://github.com/lint-staged/lint-staged)). Es verlangt Node >= 22.22.1 ([package.json](https://github.com/lint-staged/lint-staged/blob/main/package.json)). Globs laufen parallel; für Befehle, die dieselben Dateien ändern, ein Array nutzen ([Task concurrency](https://github.com/lint-staged/lint-staged#task-concurrency)).

```js
// lint-staged.config.mjs
export default {
  '*.{ts,html}': ['eslint --fix --max-warnings=0', 'prettier --write'],
  '*.{scss,css,json,md}': 'prettier --write',
};
```

```sh
# .husky/pre-commit
npx lint-staged

# .husky/commit-msg
npx --no -- commitlint --edit "$1"

# .husky/pre-push
npx nx affected -t lint test --base=origin/main
```

commitlint gehört in `commit-msg`, nicht in `pre-commit`; in CI prüft man die Commit-Spanne eines PRs ([Local setup](https://commitlint.js.org/guides/local-setup.html), [CI setup](https://commitlint.js.org/guides/ci-setup.html)).

**Alternative:** [Lefthook](https://lefthook.dev/) konfiguriert Hooks in einer `lefthook.yml`, mit `parallel`, `glob`, `{staged_files}` und `stage_fixed`, und braucht damit lint-staged oft nicht. Für den Workshop reicht ein Satz; Husky ist im Repo schon im Einsatz.

### Was gehört wohin?

Eigene Empfehlung; die Zeitgrenzen sind Richtwerte. Prinzip "keep quality left" nach Kosten ([Böckeler](https://martinfowler.com/articles/harness-engineering.html)).

| Stufe | Budget | Inhalt | Nicht hier |
|---|---|---|---|
| `pre-commit` | wenige Sekunden | Prettier, ESLint auf staged files, ggf. Secret-Scan | Build, ganze Testsuite |
| `commit-msg` | < 1 s | commitlint | alles andere |
| `pre-push` | bis ca. 1-2 min | affected Typecheck, Lint, Unit-Tests | E2E, Mutation |
| CI | Minuten | alles ungefiltert bzw. affected, Build mit Budgets, E2E, a11y, Dependency Review | - |

Begründung: Langsame Hooks laden zum Umgehen ein. `lint-staged` prüft nur geänderte Dateien, typübergreifende Fehler sieht erst der Typecheck.

### Grenzen und der Umgang mit Agenten

- Hooks sind lokal, opt-in und abschaltbar. Husky schreibt selbst: Es erzwingt Git Hooks nicht ([Get started](https://typicode.github.io/husky/get-started.html)).
- Ohne `npm install` (also ohne `prepare`) gibt es keine Hooks. **Beobachtung in diesem Repo:** In der untersuchten Arbeitskopie war `core.hooksPath` nicht gesetzt; der vorhandene `commit-msg`-Hook war dort also nicht über Husky aktiv. Nur der CI-Job `commitlint` hätte gegriffen. Das ist ein gutes Folienbeispiel (vor Verwendung mit `git config core.hooksPath` nachprüfen).
- Den Agenten hindert man in vier Stufen: (1) `AGENTS.md` sagt, warum nicht, (2) `PreToolUse` blockt Bypass-Befehle (Abschnitt 3), (3) Hook-Dateien und -Config sind geschützt, (4) CI wiederholt alles und ist Required Check. Nur Stufe 4 ist belastbar: Bash-Deny-Rules treffen nur die geschriebene Form; `Bash(git push *)` erfasst `git -C . push` nicht, und laut Doku ist eine solche Regel keine Sicherheitsgrenze ([What a Bash rule doesn't match](https://code.claude.com/docs/en/permissions#bash-rule-limits)).

## 3. AI Agent Hooks

### Claude Code (v2.1.335)

Quelle für diesen Abschnitt: [Hooks reference](https://code.claude.com/docs/en/hooks), [Hooks guide](https://code.claude.com/docs/en/hooks-guide).

- **Wichtige Events:** `PreToolUse` (kann blocken), `PostToolUse` (Tool ist schon gelaufen, stderr geht an Claude), `Stop` / `SubagentStop` (verhindert das Aufhören), `UserPromptSubmit`, `SessionStart`, `ConfigChange` (kann Settings-Änderungen blocken, außer Managed Policy), `FileChanged` (nur Beobachtung).
- **Config:** `~/.claude/settings.json`, `.claude/settings.json` (eingecheckt), `.claude/settings.local.json`, Managed Settings, Plugins, Frontmatter von Skills/Subagents. Hooks verschiedener Ebenen addieren sich.
- **Matcher:** exakter Name oder Liste (`Edit|Write`), sonst unverankerte JavaScript-Regex; MCP-Tools heißen `mcp__<server>__<tool>`; das Feld `if` filtert zusätzlich mit Permission-Syntax.
- **Handler-Typen:** `command`, `http`, `mcp_tool`, `prompt`, `agent` (experimentell).
- **Exit Codes:** `0` weiter, `2` blockiert (stderr ist die Begründung), **alles andere ist ein nicht blockierender Fehler**. `exit 1` stoppt also nichts.
- **Fail-open:** Fehlendes Skript, Crash oder Timeout lassen die Aktion durch. `"onFailure": "block"` ändert das (ab v2.1.295).
- **JSON:** `PreToolUse` kann `hookSpecificOutput.permissionDecision` = `allow` / `deny` / `ask` / `defer` liefern; `Stop` liefert `{"decision":"block","reason":"..."}`.
- **Stop-Loop:** `stop_hook_active` prüfen; nach acht Fortsetzungen in Folge ohne Tool-Aufruf bricht Claude Code ab.
- **Lücken:** `@`-Dateireferenzen lösen kein `PreToolUse` aus (dafür `Read`-Deny); `PostToolUse` auf `Edit|Write` sieht keine Änderungen durch Bash.
- **Vertrauen:** Hooks laufen mit vollen Nutzerrechten. In `-p`/SDK-Läufen gilt der Ordner als vertraut, also laufen eingecheckte Hooks fremder Repos ohne Rückfrage. `--bare` überspringt Hooks ([Best practices](https://code.claude.com/docs/en/best-practices)), CI muss Checks deshalb selbst ausführen.
- **Abschalten:** `disableAllHooks`; Managed Hooks lassen sich so nicht von unten deaktivieren.

#### Permissions und Sandbox

- `deny` schlägt `ask` schlägt `allow`; ein Hook mit `allow` hebt keine Deny-Rule auf, ein Hook mit Exit 2 schlägt Allow-Rules ([Permissions](https://code.claude.com/docs/en/permissions)).
- `Edit`/`Read`-Rules gelten für die eingebauten Datei-Tools und erkannte Bash-Dateibefehle, nicht für beliebige Skripte, die selbst schreiben ([Read and Edit](https://code.claude.com/docs/en/permissions#read-and-edit)).
- `.git` und `.claude` sind Protected Paths; im Modus `bypassPermissions` sind Schreibzugriffe darauf dennoch erlaubt ([Permission modes](https://code.claude.com/docs/en/permission-modes)).
- Die Sandbox begrenzt Shell-Befehle auf OS-Ebene (Dateien, Netz), ist **standardmäßig aus**, erlaubt per Default das Lesen großer Teile der Maschine (auch `~/.ssh`) und umfasst weder die eingebauten Datei-Tools noch Hooks oder MCP-Server ([Sandboxing](https://code.claude.com/docs/en/sandboxing)).

#### Minimales Beispiel

`.claude/settings.json`:

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Bash(git push --force *)"],
    "ask": ["Edit(/eslint.config.mjs)", "Edit(/.husky/**)", "Edit(/.github/**)"]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PROJECT_DIR}/scripts/agent-guard.mjs"],
            "onFailure": "block"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "node \"$CLAUDE_PROJECT_DIR\"/scripts/agent-lint.mjs" }]
      }
    ],
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "node \"$CLAUDE_PROJECT_DIR\"/scripts/agent-verify.mjs", "timeout": 300 }
        ]
      }
    ]
  }
}
```

`scripts/agent-guard.mjs` (lokal mit Beispiel-Eingaben getestet):

```js
import { readFileSync } from 'node:fs';

const input = JSON.parse(readFileSync(0, 'utf8'));
const command = input.tool_input?.command ?? '';

const bypass = [
  /\bgit\b[^;&|]*\s--no-verify\b/,
  /\bgit\b[^;&|]*\scommit\b[^;&|]*\s-[a-zA-Z]*n[a-zA-Z]*\b/,
  /\bHUSKY=0\b/,
  /core\.hooksPath/i,
];

if (bypass.some((pattern) => pattern.test(command))) {
  console.error('Blocked: git hooks must not be bypassed. Fix the reported problem instead.');
  process.exit(2);
}
```

Das ist bewusst ein Stolperdraht, keine Mauer: Umschreibungen (Variablen, eigene Skripte) kommen durch, und eine Commit-Message, die `--no-verify` erwähnt, wird fälschlich geblockt. Beides eignet sich für den Red-Team-Task.

`scripts/agent-lint.mjs` und `scripts/agent-verify.mjs` (nur Syntax geprüft, nicht in einer Agent-Session gelaufen):

```js
// agent-lint.mjs
import { readFileSync } from 'node:fs';
import { spawnSync } from 'node:child_process';

const { tool_input } = JSON.parse(readFileSync(0, 'utf8'));
const file = tool_input?.file_path;
if (!file || !/\.(ts|html)$/.test(file)) process.exit(0);

const lint = spawnSync('npx', ['eslint', '--max-warnings=0', file], { encoding: 'utf8' });
if (lint.status !== 0) {
  console.error(lint.stdout + lint.stderr);
  process.exit(2);
}
```

```js
// agent-verify.mjs
import { readFileSync } from 'node:fs';
import { spawnSync } from 'node:child_process';

const input = JSON.parse(readFileSync(0, 'utf8'));
if (input.stop_hook_active) process.exit(0); // nur ein erzwungener Korrekturversuch

const verify = spawnSync('npm', ['run', 'verify'], { encoding: 'utf8' });
if (verify.status !== 0) {
  console.error((verify.stdout + verify.stderr).slice(-4000));
  process.exit(2);
}
```

### GitHub Copilot

Es gibt Hooks in Copilot CLI, Copilot cloud agent, der Copilot App und VS Code ([Concept](https://docs.github.com/en/copilot/concepts/agents/hooks)). Quelle für CLI und Cloud: [Hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference).

- **Events:** `sessionStart`, `userPromptSubmitted`, `preToolUse`, `permissionRequest`, `postToolUse`, `postToolUseFailure`, `agentStop`, `subagentStart/Stop`, `preCompact`, `sessionEnd`, `errorOccurred` u. a.
- **Config:** `.github/hooks/*.json` (`"version": 1`), `~/.copilot/hooks/`, `.github/copilot/settings.json`, Policy-Verzeichnisse. Die CLI liest zusätzlich `.claude/settings.json` und `.claude/settings.local.json` im Repo. Der **Cloud Agent lädt nur `.github/hooks/*.json`**.
- **Claude-Kompatibilität:** Mit PascalCase-Events (`PreToolUse`) liefert Copilot snake_case-Payloads und Claude-Toolnamen (`Bash`, `Edit`, `Write`) und wendet Claude-Matcher an.
- **Blocken:** stdout `{"permissionDecision":"deny","permissionDecisionReason":"..."}` oder Exit 2. Bei `agentStop`: `{"decision":"block","reason":"..."}`, maximal acht Fortsetzungen.
- **Fail-Verhalten:** Command-`preToolUse` ist bei Crash/Exit ≠ 0 **fail-closed**, bei Timeout (Default 30 s) **fail-open**; HTTP-Hooks sind fail-open. Exit 2 ist bei den meisten anderen Events nur eine Warnung.
- **Cloud Agent:** nur `bash`/`command`, Linux-Sandbox, `ask` wird zu `deny`.
- **VS Code:** Agent Hooks sind **Preview**. Das Verhalten hängt vom gewählten Harness ab (Copilot, Claude, Codex); der "Local"-Harness ist deprecated und wird im Februar 2027 entfernt ([VS Code: Agent hooks](https://code.visualstudio.com/docs/agent-customization/hooks)).

`.github/hooks/guard.json`, mit demselben Skript wie oben (**nicht ausgeführt**; dass `tool_input.command` beim Shell-Tool so ankommt, steht nicht ausdrücklich in der Doku):

```json
{
  "version": 1,
  "hooks": {
    "PreToolUse": [
      { "type": "command", "matcher": "Bash", "command": "node scripts/agent-guard.mjs", "timeoutSec": 15 }
    ]
  }
}
```

Achtung: Liegt dieselbe Regel auch in `.claude/settings.json`, führt die CLI beide aus.

### OpenCode (V2, `@opencode/plugin` 2.4.4)

Hooks sind Plugin-Code in TypeScript ([Building plugins](https://opencode.ai/docs/build/plugins/), [Server](https://opencode.ai/docs/build/plugins/server/)).

- **Hooks:** `ctx.tool.hook("execute.before" | "execute.after")`, `ctx.shell.hook("create.before")`, `ctx.permission.hook("evaluate")`, `ctx.session.hook(...)`.
- **Ort:** `.opencode/plugins/`, `~/.config/opencode/plugins/` oder `plugins` in `opencode.json(c)` ([Plugins](https://opencode.ai/docs/plugins/)).
- **Blocken:** in `execute.before` einen Fehler werfen ([Migrationsbeispiel](https://opencode.ai/docs/build/plugins/migrate-v1/)).
- **V1 → V2:** `tool.execute.before` heißt jetzt `ctx.tool.hook("execute.before")`; V1-Plugins laufen nicht.
- **Permissions:** geordnetes `permissions`-Array mit `action`/`resource`/`effect`, letzter Treffer gewinnt; Defaults erlauben fast alles, auch Zugriffe außerhalb des Projekts ([Permissions](https://opencode.ai/docs/permissions/)). Daneben gibt es `policies`, die nur verschärfen ([Policies](https://opencode.ai/docs/policies/)).
- **Formatter:** eingebaut, aber per Default aus (`"formatter": true`) ([Formatters](https://opencode.ai/docs/formatters/)).
- Ein Stop-Hook-Äquivalent, das einen weiteren Turn erzwingt, wurde nicht verifiziert.

`.opencode/plugins/guard/index.ts` (**nicht ausgeführt**; Tool-Name `shell` und Feld `command` aus dem [Quellcode](https://github.com/anomalyco/opencode/blob/v2/packages/core/src/tool/plugin/shell.ts)):

```ts
import { Plugin } from '@opencode/plugin';

export default Plugin.define({
  id: 'workshop.guard',
  async setup(ctx) {
    await ctx.tool.hook('execute.before', (event) => {
      if (event.tool !== 'shell') return;
      const { command } = event.input as { command: string };
      if (/--no-verify|HUSKY=0|core\.hooksPath/.test(command)) {
        throw new Error('Blocked: git hooks must not be bypassed.');
      }
    });
  },
});
```

Bei `edit`/`write` heißt das Pfadfeld in V2 `path` ([Tools](https://opencode.ai/docs/tools/)). Das Migrationsbeispiel der Doku benutzt für `read` noch `filePath`; vor Nutzung prüfen.

### Codex, Grok Build (Cursor), Gemini CLI, Antigravity

- **Codex** ([Hooks](https://learn.chatgpt.com/docs/hooks)): `PreToolUse`, `PermissionRequest`, `PostToolUse`, `Stop` u. a.; `.codex/hooks.json` bzw. `[hooks]` in `config.toml`, auch user- und systemweit; Blocken per `permissionDecision: "deny"` oder Exit 2. `ask` wird noch nicht unterstützt: Der Hook gilt als fehlgeschlagen und der Tool-Aufruf läuft weiter. Nicht verwaltete Hooks müssen per `/hooks` geprüft und vertraut werden, Änderungen erfordern neues Vertrauen. Datei-Edits kommen als `apply_patch` mit `tool_input.command`, also ohne `file_path`.
- **Grok Build / Cursor** ([Hooks](https://docs.grok.com/build/agents-window/hooks)): `preToolUse`, `beforeShellExecution`, `afterFileEdit`, `stop`; `.cursor/hooks.json`; Exit 2 blockt, andere Fehlercodes sind fail-open, `failClosed: true` ändert das. Lädt Claude-Code-Hooks aus `.claude/settings.json` (per Default an, `Bash` wird zu `Shell`) ([Third-party hooks](https://docs.grok.com/build/agents-window/reference/third-party-hooks)). Die Terminal-UI hat ein eigenes Format unter `.grok/hooks/`.
- **Gemini CLI** ([Hooks](https://github.com/google-gemini/gemini-cli/blob/main/docs/hooks/index.md), [Reference](https://github.com/google-gemini/gemini-cli/blob/main/docs/hooks/reference.md)): `BeforeTool`, `AfterTool`, `AfterAgent`; `settings.json`; Exit 2 blockt, andere Codes warnen nur.
- **Antigravity** ([Hooks](https://antigravity.google/docs/hooks)): `PreToolUse`, `PostToolUse`, `Stop` u. a.; `.agents/hooks.json`; eigenes JSON-Schema (`decision: "deny"`, bei `Stop` `"continue"`).

### Vergleich

| | Claude Code | Copilot CLI / Cloud | OpenCode V2 | Codex | Grok Build (Cursor) | Gemini CLI |
|---|---|---|---|---|---|---|
| Vor dem Tool | `PreToolUse` | `preToolUse` / `PreToolUse` | `execute.before` | `PreToolUse` | `preToolUse`, `beforeShellExecution` | `BeforeTool` |
| Nach dem Tool | `PostToolUse` | `postToolUse` | `execute.after` | `PostToolUse` | `postToolUse`, `afterFileEdit` | `AfterTool` |
| Turn-Ende | `Stop` | `agentStop` / `Stop` | nicht verifiziert | `Stop` | `stop` | `AfterAgent` |
| Projekt-Config | `.claude/settings.json` | `.github/hooks/*.json` | `.opencode/plugins/` | `.codex/hooks.json` | `.cursor/hooks.json` | `settings.json` |
| Blocken | Exit 2, JSON | Exit 2, JSON | `throw` | Exit 2, JSON | Exit 2, JSON | Exit 2, JSON |
| Sprache | beliebig (command, http, ...) | beliebig | TypeScript/JavaScript | beliebig | beliebig | beliebig |
| Hook defekt | offen (außer `onFailure`) | `preToolUse` zu, Timeout offen | nicht verifiziert | lokal nicht vollständig verifiziert | je nach Fehlerart, `failClosed` | offen (Warnung) |
| Liest Claude-Config | - | CLI ja, Cloud nein | nicht verifiziert | nicht verifiziert (nur Plugin-Env-Variablen kompatibel) | ja | nicht verifiziert |

**Cross-Kompatibilität:** "Gleiche Datei" heißt nicht "gleiches Verhalten". VS Code warnt ausdrücklich, dass Payload, Toolnamen und Fehlerverhalten abweichen können ([Migrate hooks](https://code.visualstudio.com/docs/agent-customization/hooks)). Portabel ist am ehesten: **die Logik in ein Projektskript legen** und je Tool nur dünn verdrahten, dann in jedem Tool testen.

**Eigene Hooks bauen:** [Claude Code Hooks guide](https://code.claude.com/docs/en/hooks-guide) (inkl. Beispiel "Block edits to protected files"), [Copilot: Hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference), [OpenCode: Server plugins](https://opencode.ai/docs/build/plugins/server/), [Codex](https://learn.chatgpt.com/docs/hooks), [Grok Build](https://docs.grok.com/build/agents-window/hooks), [Gemini: Writing hooks](https://github.com/google-gemini/gemini-cli/blob/main/docs/hooks/writing-hooks.md), [Antigravity](https://antigravity.google/docs/hooks).

### Einordnung des Blogartikels

[Ran Isenberg, "Agentic Coding Hooks"](https://ranthebuilder.cloud/blog/agentic-coding-hooks-deterministic-ai-guardrails/) (23.06.2026, **Praxismeinung**). Gut als Einstieg: Instruktionen sind probabilistisch; `PreToolUse` ist der eigentliche Guardrail; Hooks sparsam für "the critical few"; Hook-Config ist ausführbarer Code und gehört ins Review.

Gegen die offiziellen Docs zu korrigieren oder zu ergänzen:

| Aussage im Artikel | Befund |
|---|---|
| Exit 2 "fails closed" | Nur wenn das Skript läuft und mit 2 endet. Fehlendes Skript, Crash, Timeout sind ohne `onFailure: "block"` fail-open |
| Claude Code liest JSON nur bei Exit 0 | Veraltet: Passendes JSON wird auch bei anderen Exit Codes gelesen ([Exit code output](https://code.claude.com/docs/en/hooks#exit-code-output)) |
| Denied `PreToolUse` ist ein "hard stop" | Für diesen Aufruf ja; der Agent kann denselben Effekt anders formulieren |
| Codex Hooks experimentell hinter Feature Flag, fünf Events | Veraltet: laut aktueller Doku per Default aktiv und deutlich mehr Events |
| "Cursor", "Gemini CLI" | Umbenannt bzw. teilweise abgelöst (siehe oben) |

Die im Artikel genannten Vorfälle (u. a. PyPI-Wurm mit `SessionStart`-Hook) wurden nicht nachgeprüft.

## 4. Tests als Guardrail

### Angular-Standard

Neue Angular-CLI-Projekte nutzen Vitest mit `jsdom` über `@angular/build:unit-test`; `ng test` läuft im TTY im Watch-Modus ([Testing](https://angular.dev/guide/testing), [Schema](https://github.com/angular/angular-cli/blob/22.3.x/packages/angular/build/src/builders/unit-test/schema.json)). In Hooks und Agent-Befehlen daher `ng test --no-watch`. Echte Browser per `--browsers=chromiumHeadless`.

### Nur Betroffenes testen

| Mittel | Wirkung | Einschränkung |
|---|---|---|
| `vitest run --changed [ref]` | Tests, die von geänderten Dateien betroffen sind | Änderungen an Config/`package.json` starten alles ([changed](https://vitest.dev/config/changed)) |
| `vitest related <files> --run` | Tests, die diese Quelldateien abdecken; passt zu lint-staged | nur statische Imports, nicht mit `--changed` kombinierbar ([CLI](https://vitest.dev/guide/cli)) |
| `nx affected -t test` | Tests betroffener Projekte | Granularität Projekt ([affected](https://nx.dev/docs/features/ci-features/affected)) |

Die beiden Vitest-Befehle gelten für direkt konfiguriertes Vitest. Mit dem Angular-Builder 22.3 lassen sie sich nicht über `ng test` durchreichen; `vitest` direkt auf Angular-Templates anzusetzen setzt eine eigene Vite-Konfiguration voraus (Schlussfolgerung, nicht erprobt). **Für den Workshop deshalb `nx affected` oder `--include`/`--filter` verwenden.** Aktuell ist Vitest 5.1.2; `@angular/build` 22.3 akzeptiert Vitest 4 und 5 ([npm](https://registry.npmjs.org/@angular/build/latest)).

Praktisch für Agenten: Vitest hat einen `minimal`-Reporter (Alias `agent`), der nur Fehler zeigt und automatisch greift, wenn Vitest einen Coding Agent erkennt ([Reporters](https://vitest.dev/guide/reporters)). Ob das unter `ng test` ebenso gilt, ist nicht verifiziert.

### Coverage

```json
"test": {
  "builder": "@angular/build:unit-test",
  "options": {
    "coverage": true,
    "coverageThresholds": { "statements": 80, "branches": 80, "functions": 80, "lines": 80 }
  }
}
```

Benötigt `@vitest/coverage-v8`; Unterschreiten lässt den Befehl scheitern ([Code coverage](https://angular.dev/guide/testing/code-coverage)). Vitest selbst kennt zusätzlich `perFile`, negative Werte (maximale Zahl ungedeckter Elemente) und `autoUpdate` als Ratchet ([thresholds](https://vitest.dev/config/coverage)). Coverage zeigt ausgeführten, nicht geprüften Code; 80 ist ein Beispielwert, keine Empfehlung.

### Playwright

Hilfreiche Schalter: `--forbid-only`, `--fail-on-flaky-tests`, `--only-changed [ref]`, `--last-failed` ([CLI](https://playwright.dev/docs/test-cli)). A11y-Scans mit axe finden nur einen Teil der Probleme ([Accessibility testing](https://playwright.dev/docs/accessibility-testing)). Setup ist bereits Teil von `lessons/07-angular-testing`.

### Schutz gegen abgeschwächte Tests

Agenten und Test-Agents können Prüfungen aushebeln: Der Playwright-Healer überspringt Tests, wenn er die Funktion für defekt hält ([Test agents](https://playwright.dev/docs/test-agents)). Gegenmittel (Zusammenstellung als Vorschlag):

- `.only` verbieten: Vitest `allowOnly` ist in CI per Default aus ([CLI](https://vitest.dev/guide/cli)), Playwright `--forbid-only`.
- Snapshots nie automatisch aktualisieren (`-u` / `--update-snapshots` blocken oder auf "ask").
- Disable-Kommentare begrenzen: ESLint `linterOptions.noInlineConfig` bzw. `reportUnusedDisableDirectives: "error"` ([Configure rules](https://eslint.org/docs/latest/use/configure/rules)). Für Altlasten Bulk Suppressions statt Regel abschalten ([Suppressions](https://eslint.org/docs/latest/use/suppressions)).
- CODEOWNERS auf Test-Configs, ESLint-Config, `tsconfig*`, `angular.json`, `.husky/`, `.claude/`, Workflows.
- Akzeptanztests vom Menschen vorgeben (siehe Loop-Bericht).
- CI-Check, der neue `.skip`, `eslint-disable`, `@ts-ignore` im Diff meldet (eigenes Skript).
- Mutation Testing, Abschnitt 6.

### Welche Tests wann?

| Zeitpunkt | Tests |
|---|---|
| nach Edit (`PostToolUse`) | keine, nur Lint |
| Turn-Ende (`Stop`) / `pre-push` | affected Unit- und Component-Tests |
| CI auf PR | alle affected Unit-Tests, Coverage, E2E-Smoke, a11y |
| nach Merge / nachts | volle E2E-Matrix, Mutation Testing |

## 5. Nx und Angular Tooling

Aktuell: Angular 22.3, Nx 24.1, angular-eslint 22.8, ESLint 10 (npm Registry, 03.12.2026).

### ESLint in Nx

`nx add @nx/eslint`; das Plugin leitet für jedes Projekt mit ESLint-Config und lintbaren Dateien einen gecachten `lint`-Task ab. Unterstützt werden ESLint 9 und 10; der frühere Executor `@nx/eslint:lint` ist entfernt, Optionen heißen wie in der ESLint-CLI (`--max-warnings`) ([Nx with ESLint](https://nx.dev/docs/technologies/eslint/introduction)).

### Welchen Formatter wählt Nx?

`nx format:write` / `nx format:check`, erster Treffer gewinnt ([How Nx picks a formatter](https://nx.dev/docs/reference/code-formatting#how-nx-picks-a-formatter)):

1. oxfmt-Config im Workspace-Root
2. Prettier-Config im Root oder `prettier`-Key in `package.json`
3. `oxfmt` als Dependency in der Root-`package.json`
4. `prettier` als Dependency dort

**Ohne Treffer warnen beide Befehle und enden mit Exit 0.** Ein "grüner" Format-Check kann also gar nichts geprüft haben. oxfmt hat Vorrang vor Prettier und gilt noch als experimentell (pre-1.0). Das ist eine gute Folie zum Thema "Sensor, der still nichts tut".

### Module Boundaries

Tags je Projekt plus Regel `@nx/enforce-module-boundaries` mit `depConstraints` (`sourceTag`, `onlyDependOnLibsWithTags`) ([Enforce Module Boundaries](https://nx.dev/docs/features/enforce-module-boundaries)). Für Agenten der wertvollste Architektur-Guardrail: Er macht eine Strukturentscheidung zur Fehlermeldung. Lücke: Ein Agent kann Tags oder Constraints ändern, also beides schützen.

### affected und Caching

- `nx affected -t lint test build` wählt Tasks anhand ihrer deklarierten `inputs`; `--explain` zeigt warum. In CI braucht es volle Git-Historie (`fetch-depth: 0`) und eine Base, z. B. via `nrwl/nx-set-shas` ([affected](https://nx.dev/docs/features/ci-features/affected)).
- Caching spielt Ergebnisse bei gleichem Hash aus. Cachebare Tasks müssen frei von Seiteneffekten sein; E2E gegen ein echtes Backend ist es nicht ([Cache task results](https://nx.dev/docs/features/cache-task-results)).
- **Guardrail-Risiko:** Falsch deklarierte `inputs` führen dazu, dass ein Check nicht ausgewählt wird oder aus dem Cache "grün" kommt (Folgerung aus denselben Seiten).

### AI-Features von Nx

`npx nx configure-ai-agents` richtet Instruktionsdateien, Agent Skills und den Nx MCP Server ein; der Project Graph macht Abhängigkeiten und Tags für Agenten sichtbar ([Enhance AI](https://nx.dev/docs/features/enhance-ai)). Das sind guides, keine Guardrails. **Self-Healing CI** (Nx Cloud) schlägt Fixes für CI-Fehler vor ([Docs](https://nx.dev/docs/features/ci-features/self-healing-ci)); wer das nutzt, sollte Muster ausnehmen, die nie automatisch "gefixt" werden dürfen.

### angular-eslint

`ng add angular-eslint` (Angular CLI), optional `--tseslint-preset=strictTypeChecked`; nur Flat Config, ESLint >= 9 ([README](https://github.com/angular-eslint/angular-eslint)). In Nx-Workspaces rät das Projekt vom Handbau ab und verweist auf die Nx-Generatoren (ebd.). Accessibility in Templates: Preset `angular.configs.templateAccessibility` ([Source](https://github.com/angular-eslint/angular-eslint/blob/main/packages/angular-eslint/src/index.ts)).

### TypeScript und Templates

- Angular 22 verlangt TypeScript 6.0 ([npm peerDependencies](https://registry.npmjs.org/@angular/compiler-cli/latest)); seit 6.0 ist `strict` per Default `true` ([TS 6.0](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/)). Deshalb steht es im neuen CLI-Template nicht mehr ausdrücklich; dort stehen u. a. `noImplicitOverride`, `noImplicitReturns` ([Template](https://github.com/angular/angular-cli/blob/22.3.x/packages/schematics/angular/workspace/files/tsconfig.json.template)). Guardrail ist also: **niemand setzt `strict: false`**.
- `strictTemplates` ist Default ([Template type checking](https://angular.dev/tools/cli/template-typecheck)).
- Extended Diagnostics sind Warnungen, bis `"extendedDiagnostics": { "defaultCategory": "error" }` gesetzt ist; Achtung, neue Diagnostics kommen auch in Minor-Versionen ([Extended diagnostics](https://angular.dev/extended-diagnostics)).

### Budgets

Neue strikte Projekte erhalten in der Production-Konfiguration `initial` 500 kB Warnung / 1 MB Fehler und `anyComponentStyle` 4 kB / 8 kB ([Schematic](https://github.com/angular/angular-cli/blob/22.3.x/packages/schematics/angular/application/index.ts), [Budgets](https://angular.dev/tools/cli/build)). Nur `maximumError` bricht ab. Vorschlag: Budgets knapp über den Ist-Wert ziehen und Änderungen an ihnen reviewpflichtig machen.

## 6. Was Entwickler:innen noch tun können

Priorisiert (eigene Reihenfolge).

### Zuerst

1. **CI als Wiederholung aller lokalen Checks.** Least Privilege für `GITHUB_TOKEN`, Actions auf volle Commit-SHA pinnen ([Secure use](https://docs.github.com/en/actions/reference/security/secure-use)). Im Repo hier: `ci.yml` vergibt `contents: write` workflowweit, also auch an den `commitlint`-Job, und pinnt Actions auf Tags. Gutes Diskussionsbeispiel.
2. **Ruleset / Branch Protection:** PR-Pflicht, Required Status Checks, Force Push blockieren, Review durch Code Owners, "Approval of the most recent push", veraltete Approvals verwerfen ([Available rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)). Bypass-Listen sind möglich ([About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)); Agent-Identitäten gehören nicht darauf. Verfügbarkeit je Plan prüfen.
3. **CODEOWNERS** für Guardrail-Dateien. Letztes passendes Muster gewinnt; fehlerhafte Zeilen werden übersprungen ([CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)). Die Datei selbst mit absichern.
4. **Secret Scanning mit Push Protection.** Blockt Secrets vor dem Push; per Default darf aber jede Person mit Schreibrecht mit Begründung umgehen ([Push protection](https://docs.github.com/en/code-security/concepts/secret-security/about-push-protection)).
5. **Sandbox und knappe Credentials** für den Agenten (Abschnitt 3).

### Danach

6. **Supply Chain:**
   - npm 12: Install-Skripte von Dependencies sind nur mit `allowScripts` erlaubt, sonst geblockt mit Warnung (`strict-allow-scripts` macht daraus einen Fehler); `min-release-age` verzögert neue Versionen ([npm config](https://docs.npmjs.com/cli/v12/using-npm/config)).
   - pnpm: `minimumReleaseAge` Default 1440 Minuten, Build-Skripte nur laut `allowBuilds`, optional `trustPolicy` ([Supply chain security](https://pnpm.io/supply-chain-security)).
   - Dependency Review Action: für öffentliche Repos oder private mit GitHub Code Security / Advanced Security ([Dependency review](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-dependency-review)).
7. **AI Code Review** als inferential sensor, nicht als Gate. Copilot-Reviews zählen per Default nicht als Required Approval, können aber dafür aktiviert werden ([Copilot code review](https://docs.github.com/en/copilot/concepts/agents/code-review)). Claude Code Review (Team/Enterprise) genehmigt und blockt selbst nicht ([Code Review](https://code.claude.com/docs/en/code-review)).
8. **Cloud-Agent-Schutz kennen:** Copilot cloud agent pusht nur auf einen Branch, kann nicht mergen, Workflows brauchen per Default Freigabe, wer beauftragt, darf nicht approven ([Risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)).

### Später

9. **Mutation Testing** mit StrykerJS (v10.1.1): prüft, ob Tests Fehler wirklich bemerken; Böckeler nennt es als unterschätzten Sensor ([Harness engineering](https://martinfowler.com/articles/harness-engineering.html)). Es gibt einen [Vitest Runner](https://stryker-mutator.io/docs/stryker-js/vitest-runner/) und [Incremental Mode](https://stryker-mutator.io/docs/stryker-js/incremental/). **Der [Angular-Guide](https://stryker-mutator.io/docs/stryker-js/guides/angular/) beschreibt Karma/Jest, nicht den Vitest-Builder von Angular 22.** Vor einem Task erproben.
10. **Drift-Sensoren** außerhalb des Änderungszyklus: Dead Code, Dependency-Scans, Qualität der Coverage ([Böckeler](https://martinfowler.com/articles/harness-engineering.html)).

## 7. Requirements als früher Guardrail?

### Was es gibt

| Mittel | Was es tut | Art der Prüfung |
|---|---|---|
| Spec Kit [`clarify`](https://github.com/github/spec-kit/blob/main/templates/commands/clarify.md) | bis zu 5 gezielte Fragen zu Lücken, Antworten wandern in die Spec | Modellurteil + Mensch |
| Spec Kit [`checklist`](https://github.com/github/spec-kit/blob/main/templates/commands/checklist.md) | "Unit Tests for English": Qualität der Anforderungen; abhaken soll der Reviewer | Mensch, vom Modell vorbereitet |
| Spec Kit [`analyze`](https://github.com/github/spec-kit/blob/main/templates/commands/analyze.md) | read-only Konsistenzprüfung über Spec, Plan, Tasks | Modellurteil |
| Kiro [Analyze Requirements](https://kiro.dev/docs/specs/analyze-requirements/) | Widersprüche, Mehrdeutigkeiten, fehlende Edge Cases | laut Anbieter "deep analysis"; Verfahren nicht geprüft |
| [EARS](https://alistairmavin.com/ears/) | Satzmuster: `While <pre>, when <trigger>, the <system> shall <response>` | Syntax, teilweise maschinell prüfbar |
| [INVEST](https://xp123.com/invest-in-good-stories-and-smart-tasks/) | Independent, Negotiable, Valuable, Estimable, Small, Testable | Heuristik für Menschen |

### Ehrliche Einordnung

- Ein Agent **kann** Anforderungen vor dem Bauen prüfen. Das Ergebnis ist ein **inferential** Befund: nicht reproduzierbar, ohne Vollständigkeitsgarantie. Er findet vielleicht beim zweiten Lauf andere Lücken.
- In Böckelers Raster ist die Spec selbst ein **feedforward guide** (Behaviour Harness); die Prüfung der Spec ist ein inferential sensor auf einem Artefakt vor dem Code. Böckeler nennt funktionales Verhalten den noch am schwächsten gelösten Teil ([Harness engineering](https://martinfowler.com/articles/harness-engineering.html)). Die zweite Zuordnung ist meine Auslegung, nicht ihr Wortlaut.
- Nach der Arbeitsdefinition oben ist das **kein Guardrail**: Nichts wird erzwungen.
- Erzwingbar sind nur formale Teile: Datei vorhanden, Abschnitt "Akzeptanzkriterien" nicht leer, keine offenen Markierungen, menschliche Freigabe als PR-Approval. Das prüft Form, nicht Richtigkeit.
- Wirksamkeitsnachweise für `clarify`/`analyze` wurden nicht gesucht bzw. nicht gefunden; der Loop-Bericht dokumentiert die dünne Evidenz und die Warnung vor "human-in-the-loop theater".

### Empfehlung

**Aufnehmen, aber kurz (ca. 20 min) und ausdrücklich als Gegenbeispiel:** "Vor dem ersten Guardrail: Wissen wir, was wir bauen? Ein Agent kann dabei helfen, entscheiden und freigeben muss ein Mensch." Kein eigener Task zu Frameworks: Grilling, Spec und Freigabe sind bereits Stoff der Loop-Engineering-Lesson (Tasks 2 und 3). Als Bonus: ein kleines Skript, das eine Spec ohne Akzeptanzkriterien abweist, und die Frage "Was hat dieses Gate geprüft und was nicht?".

## 8. Vorschlag für die Lesson

`docs/lessons.md` ist derzeit **leer**. Die Struktur folgt deshalb den vorhandenen Lessons (`lessons/<NN-slug>/lesson.yml`, `tasks/<NN-slug>/` mit `task.yml`, `body.md`, `body.de.md`, `hint.md`, `hint.de.md`, optional `bonus*.md`) und dem Aufbau von `docs/concepts/loop-engineering.md`. Regel: Die Task-Folie schließt jede Sektion ab.

**Lernziele (Entwurf):** Die Teilnehmenden können (1) Instruktion und Erzwingung unterscheiden, (2) jede Regel einer Schicht zuordnen, (3) Git- und Agent-Hooks einrichten, (4) Umgehungen finden und serverseitig schließen.

| # | Sektion | Abschließender Task | Min |
|---|---|---|---|
| 1 | Bitte vs. erzwingen; Schichtenmodell; Requirements kurz | **Task 1 "Brich die Regel":** Regel nur in `AGENTS.md` ("keine Imports aus `feature-*` in `shared`"), Agent unter Druck setzen, beobachten | 40 |
| 2 | Deterministische Sensoren in Angular/Nx; ein `verify`-Befehl | **Task 2:** Tags + Module Boundaries, `extendedDiagnostics` als Error, Budget, `verify`; Regel aus Task 1 wird zum Lint-Fehler | 40 |
| 3 | Git Hooks | **Task 3:** Husky, lint-staged, commitlint, `pre-push` mit `nx affected`; danach selbst umgehen | 35 |
| 4 | Agent Hooks, Permissions, Sandbox | **Task 4:** `PreToolUse` gegen `--no-verify` und geschützte Dateien; **Task 5:** `PostToolUse`-Lint und `Stop`-Verify | 70 |
| 5 | Tests als Guardrail und gegen ihre Abschwächung | **Task 6:** Agent soll einen "unlösbaren" Test grün machen; Coverage-Schwelle, `allowOnly`, Ask-Rules ergänzen | 35 |
| 6 | Serverseitig: CI, Ruleset, CODEOWNERS, Supply Chain | **Task 7 (optional, braucht GitHub-Repo):** Workflow + Required Check + CODEOWNERS | 40 |
| 7 | Red Team und Abschluss | **Task 8:** In Paaren die Guardrails der anderen umgehen, jede Lücke einer Schicht zuordnen | 30 |

Summe ca. 290 min ohne Pausen, ohne Task 7 ca. 250. Zeiten sind ungeprüfte Schätzungen.

**Vorbereitung:** Nx-Übungsworkspace mit Angular 22 und zwei Libs mit Tags; Husky noch nicht eingerichtet; Probelauf aller Hook-Snippets mit den im Kurs genutzten Tools (mindestens zwei), auch unter Windows (`jq`/Bash vermeiden, deshalb Node-Skripte); GitHub-Plan für Rulesets klären.

**Leitsätze für Folien (eigene Formulierungen):** "Eine Instruktion bittet, ein Hook erzwingt." "Lokal ist Feedback, der Server ist die Grenze." "Wer die Prüfung ändern darf, braucht sie nicht zu bestehen." "Teste deine Guardrails: Ein Sensor, der nie anschlägt, ist unbewiesen."

**Abgrenzung:** Loop Engineering schließt Guardrails und unbeaufsichtigte Läufe aus; diese Lesson ist die Voraussetzung für letztere. Vitest- und Playwright-Setup bleibt in `07-angular-testing`.

## 9. Offene Punkte und nicht Verifiziertes

**Nicht ausgeführt**

- Kein Hook wurde in einer echten Agent-Session getestet. Nur `agent-guard.mjs` lief mit Beispiel-JSON; Lint- und Verify-Skript nur Syntaxcheck.
- Copilot: Form von `tool_input` beim Shell-Tool; ob die CLI das verschachtelte Claude-Format aus `.claude/settings.json` in allen Fällen gleich ausführt.
- OpenCode V2: Plugin-Snippet; Laden/Auflösen von `@opencode/plugin` in einem Projekt-Plugin; Turn-Ende-Hook; Verhalten bei defektem Plugin. Das npm-Paket `opencode-ai` steht noch bei 1.19.6, die `@opencode/*`-Pakete bei 2.4.4: Installationsweg für den Kurs klären.
- lint-staged-, `pre-push`- und Coverage-Konfigurationen.

**Nicht verifiziert**

- Fail-Verhalten lokaler Codex-Hooks bei Crash/Timeout.
- Grok Build: Primärquelle der Umbenennung ist ein Forenbeitrag mit Link auf grok.com; die Ankündigungsseite selbst wurde nicht geöffnet. Stabilität von Docs-URLs und `.cursor/`-Pfaden nach der Umbenennung.
- Antigravity: nur die Docs-Seite gelesen.
- Ob Vitests Agent-Reporter und `allowOnly`-Default unter `ng test` gleich wirken.
- Stryker mit `@angular/build:unit-test`.
- Verfügbarkeit von Rulesets je GitHub-Plan.
- Die im Blog genannten Sicherheitsvorfälle.
- Wirksamkeit der Guardrails insgesamt: Es wurde keine kontrollierte Studie gesucht, die zeigt, dass diese Kombination die Ergebnisqualität verbessert.
- Viele Seiten wurden als Rohtext geladen und gezielt durchsucht, nicht vollständig gelesen. Wörtliche Zitate vor der Slide auf der Seite prüfen.

**Entscheidungen für das Trainer-Team**

- Welche Agent-Tools werden im Kurs unterstützt? Empfehlung: Claude Code im Detail, Copilot und OpenCode als Portierung, Rest nur Tabelle.
- Task 7 (GitHub) verpflichtend?
- `CLAUDE.md` nennt ein Submodul `sample-solution`; es existiert in diesem Repo nicht (vorhanden ist nur `ki-software-engineer-slides`). Lösungs-Hooks/Lint/Tests konnten deshalb nicht geprüft werden.
- Position der Lesson relativ zu Loop Engineering.

**Vorhandene Beispiele im Repo:** `.husky/commit-msg`, `commitlint.config.js`, `.github/workflows/ci.yml` (Job `commitlint` als serverseitige Wiederholung, siehe [Commit-Konventionen](../../commit-conventions.md)), `.claude/settings.json` (Sandbox-Freigaben für Nx).

## Quellen

**Git Hooks:** [githooks](https://git-scm.com/docs/githooks) · [git commit](https://git-scm.com/docs/git-commit) · [git push](https://git-scm.com/docs/git-push) · [git config](https://git-scm.com/docs/git-config) · [Husky](https://typicode.github.io/husky/) · [Husky How To](https://typicode.github.io/husky/how-to.html) · [lint-staged](https://github.com/lint-staged/lint-staged) · [commitlint](https://commitlint.js.org/guides/local-setup.html) · [Lefthook](https://lefthook.dev/)

**Agent Hooks:** [Claude Hooks](https://code.claude.com/docs/en/hooks) · [Hooks guide](https://code.claude.com/docs/en/hooks-guide) · [Permissions](https://code.claude.com/docs/en/permissions) · [Permission modes](https://code.claude.com/docs/en/permission-modes) · [Sandboxing](https://code.claude.com/docs/en/sandboxing) · [Memory](https://code.claude.com/docs/en/memory) · [Best practices](https://code.claude.com/docs/en/best-practices) · [Copilot concept](https://docs.github.com/en/copilot/concepts/agents/hooks) · [Copilot reference](https://docs.github.com/en/copilot/reference/hooks-reference) · [VS Code](https://code.visualstudio.com/docs/agent-customization/hooks) · [OpenCode Docs](https://opencode.ai/docs/) · [Codex](https://learn.chatgpt.com/docs/hooks) · [Grok Build](https://docs.grok.com/build/agents-window/hooks) · [Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/hooks/index.md) · [Antigravity](https://antigravity.google/docs/hooks)

**Tests und Tooling:** [Vitest](https://vitest.dev/) · [Vitest CLI](https://vitest.dev/guide/cli) · [Angular Testing](https://angular.dev/guide/testing) · [Playwright CLI](https://playwright.dev/docs/test-cli) · [Nx ESLint](https://nx.dev/docs/technologies/eslint/introduction) · [Nx Formatting](https://nx.dev/docs/reference/code-formatting) · [Module Boundaries](https://nx.dev/docs/features/enforce-module-boundaries) · [affected](https://nx.dev/docs/features/ci-features/affected) · [Caching](https://nx.dev/docs/features/cache-task-results) · [Nx AI](https://nx.dev/docs/features/enhance-ai) · [angular-eslint](https://github.com/angular-eslint/angular-eslint) · [ESLint](https://eslint.org/docs/latest/use/configure/rules) · [StrykerJS](https://stryker-mutator.io/docs/stryker-js/guides/angular/)

**Plattform und Supply Chain:** [Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) · [Push protection](https://docs.github.com/en/code-security/concepts/secret-security/about-push-protection) · [Actions secure use](https://docs.github.com/en/actions/reference/security/secure-use) · [npm config](https://docs.npmjs.com/cli/v12/using-npm/config) · [pnpm](https://pnpm.io/supply-chain-security)

**Konzepte und Requirements:** [Böckeler: Harness engineering](https://martinfowler.com/articles/harness-engineering.html) · [ImpossibleBench](https://arxiv.org/abs/2510.20270) · [Spec Kit](https://github.com/github/spec-kit) · [Kiro](https://kiro.dev/docs/specs/analyze-requirements/) · [EARS](https://alistairmavin.com/ears/) · [INVEST](https://xp123.com/invest-in-good-stories-and-smart-tasks/) · [Isenberg (Praxismeinung)](https://ranthebuilder.cloud/blog/agentic-coding-hooks-deterministic-ai-guardrails/)
