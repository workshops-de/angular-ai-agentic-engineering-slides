# Angular and web feedback signals for AI coding agent loops (as of 2026-12-03)

## What is the current Angular major version?

### Takeaway
Angular 22 is the current major. There is no v23 yet; it is scheduled for about June 2027.

### Cited Findings
- v22 is Active (released 2026-06-03, active until 2027-06, LTS until 2028-06). v21 is LTS (until 2027-06). v2 to v20 are unsupported. — [Angular releases](https://angular.dev/reference/releases)
- Upcoming (approximate): v22.3 about November 2026, v22.4 about January 2027, v22.5 about March 2027, v23.0 about June 2027. — [Angular releases](https://angular.dev/reference/releases)
- The Angular CLI release marked "Latest" is 22.3.0 (19 Nov). Patch 21.2.31 followed on 23 Nov. — [angular-cli releases](https://github.com/angular/angular-cli/releases)

### Inferences
- A lesson written now should target Angular 22. Older material that expects a v23 in November 2026 is outdated.

### Gaps
- No official announcement of the move to one major per year was fetched. The releases page schedule is consistent with it.

## What does the Angular CLI MCP server offer, and what is stable vs experimental?

### Takeaway
In Angular 22 there are nine default (stable) tools and no experimental ones. Build, test, lint and e2e go through one `run_target` tool, and the dev server has its own start / wait / stop tools.

### Cited Findings
Setup: `npx -y @angular/cli mcp`. — [angular.dev/ai/mcp](https://angular.dev/ai/mcp)

| Tool | Description (docs) | Loop role (my classification) |
|---|---|---|
| `run_target` | "Executes a configured target (e.g., build, test, lint, e2e, deploy)." | verify |
| `devserver_start` | "Asynchronously starts a dev server (`ng serve`). Returns immediately." | verify |
| `devserver_wait_for_build` | "Returns the logs of the most recent build in a running dev server." | verify |
| `devserver_stop` | "Stops the dev server." | housekeeping |
| `list_projects` | Lists apps and libraries from `angular.json` | orient |
| `get_best_practices` | Retrieves the Angular Best Practices Guide | feed-forward |
| `search_documentation` | Searches angular.dev | feed-forward |
| `onpush_zoneless_migration` | Analyzes code and plans migration to OnPush / zoneless | analysis |
| `ai_tutor` | Interactive Angular tutor | learning |

Source for names and descriptions: [angular.dev/ai/mcp](https://angular.dev/ai/mcp)

- On the 22.3.x branch, `STABLE_TOOLS` holds exactly these nine, `EXPERIMENTAL_TOOLS` is an empty array, and the experimental groups `all` and `devserver` are effectively empty. — [mcp-server.ts, 22.3.x](https://github.com/angular/angular-cli/blob/22.3.x/packages/angular/cli/src/commands/mcp/mcp-server.ts)
- On 21.2.x it was different: stable were `ai_tutor`, best practices, doc search, find-examples, list projects and zoneless migration. Experimental were separate build, e2e, modernize, test and devserver tools. — [mcp-server.ts, 21.2.x](https://github.com/angular/angular-cli/blob/21.2.x/packages/angular/cli/src/commands/mcp/mcp-server.ts)
- Flags: `--read-only` registers only tools that do not modify the project; `--local-only` only tools that need no internet. The docs page does not mention `--experimental-tool` / `-E`. — [angular.dev/ai/mcp](https://angular.dev/ai/mcp)
- For unit tests, `run_target` forces a one-off headless run (`--watch false`; `--headless true` for the Vitest-based `@angular/build:unit-test` builder; `ChromeHeadless` for Karma) and returns `{status: success|failure, logs}`. — [unit-test-strategy.ts, 22.3.x](https://github.com/angular/angular-cli/blob/22.3.x/packages/angular/cli/src/commands/mcp/tools/run-target/unit-test-strategy.ts)
- For builds it returns status, logs and the output path. — [build-target-strategy.ts (main)](https://github.com/angular/angular-cli/blob/main/packages/angular/cli/src/commands/mcp/tools/run-target/build-target-strategy.ts)
- `run_target` rejects `serve` and `watch: true` and points to `devserver_start` / `devserver_wait_for_build` (the error text calls them "legacy"). `e2e`, `lint` and custom targets are passed to `ng`. — [generic-target-strategy.ts (main)](https://github.com/angular/angular-cli/blob/main/packages/angular/cli/src/commands/mcp/tools/run-target/generic-target-strategy.ts)
- `devserver_wait_for_build` blocks until the build completes or times out (default 180 s). Its description tells the agent to call it instead of any other build tool or command while a dev server is running. — [devserver-wait-for-build.ts](https://github.com/angular/angular-cli/blob/22.3.x/packages/angular/cli/src/commands/mcp/tools/devserver/devserver-wait-for-build.ts)

### Inferences
- Loop recipe: `devserver_start`, edit, `devserver_wait_for_build` (fast inner loop), then `run_target test`, `lint`, `build`, `e2e` before declaring done.
- `--read-only` would likely remove `run_target`-style tools and so weaken verification; this was not checked.
- Slides that mention separate `build` / `test` / `e2e` / `modernize` / `find_examples` MCP tools describe v21 and are outdated.

### Gaps
- Which exact 22.x minor stabilized `run_target` and the devserver tools was not determined.
- The "legacy" wording suggests a successor for the devserver tools may be planned; nothing confirms it.

## What do angular.dev AI pages and angular/skills say about verification? Is there a Web Codegen Scorer or similar?

### Takeaway
Angular's explicit agent verification rule is narrow: run `ng build` and fix errors. The accessibility bar (AXE, WCAG AA) is in the best-practices instructions. Web Codegen Scorer existed but is now archived.

### Cited Findings
- `angular-developer` SKILL.md: "Once you finish generating code, run `ng build` to ensure there are no build errors." / "If there are errors, analyze the error messages and fix them before proceeding." / "Do not skip this step, as it is critical for ensuring the generated code is correct and functional." No comparable instruction for `ng test`, lint or e2e in SKILL.md. — [SKILL.md](https://github.com/angular/skills/blob/main/angular-developer/SKILL.md)
- `angular-new-app`: "You can always run `npx ng build` to check for errors and repair them." Do not start the app until some features are built; ask the user first. — [SKILL.md](https://github.com/angular/skills/blob/main/angular-new-app/SKILL.md)
- The repo offers two skills (`angular-developer`, `angular-new-app`), installed with `npx skills add https://github.com/angular/skills`. — [Agent Skills](https://angular.dev/ai/agent-skills), [angular/skills](https://github.com/angular/skills)
- The best-practices system instructions say: "It MUST pass all AXE checks." and "It MUST follow all WCAG AA minimums, including focus management, color contrast, and ARIA attributes." The page also links `llms.txt` and `llms-full.txt`. No test instructions there. — [Develop with AI](https://angular.dev/ai/develop-with-ai)
- The AI overview recommends human-in-the-loop verification, aimed at building AI features more than at coding agents. — [angular.dev/ai](https://angular.dev/ai)
- The "Build with AI" section lists: develop-with-ai, agent-skills, mcp, ai-tutor, design-patterns, webmcp. — [angular.dev/ai](https://angular.dev/ai)
- Runtime introspection: Angular core registers two in-page AI tools, `angular:signal_graph` and `angular:di_graph`, answering a `devtoolstooldiscovery` event. — [registration.ts, 22.0.x](https://github.com/angular/angular/blob/22.0.x/packages/core/src/debug/ai/registration.ts)
- They are registered only in dev mode (`ngDevMode`). — [platform.ts, 22.0.x](https://github.com/angular/angular/blob/22.0.x/packages/core/src/platform/platform.ts)
- Agents reach them through Chrome DevTools for agents 0.25.0+ with the experimental flag `--categoryExperimentalThirdParty` (`list_3p_developer_tools`, `execute_3p_developer_tool`). The signal graph helps find causes of loops or failed updates; the DI graph shows where a provider is provided or missing, which static analysis cannot. (2026-06-18) — [Chrome blog](https://developer.chrome.com/blog/devtools-for-agents-3p-tools), [tool reference](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md)
- Web Codegen Scorer (Angular GitHub org): evaluates LLM-generated web code with checks for build success, runtime errors, accessibility, security, LLM rating and coding best practices; automatic build repair (`--max-build-repair-attempts`, default 1); `eval`, `init`, `run` commands; runners include ai-sdk, gemini-cli, claude-code, codex. — [angular/web-codegen-scorer](https://github.com/angular/web-codegen-scorer)
- The repo was "archived by the owner on Nov 3, 2026" and is read-only. No successor is named. (GitHub API: last push 2026-05-05.) — [angular/web-codegen-scorer](https://github.com/angular/web-codegen-scorer)

### Inferences
- Teams should add test, lint, e2e and a11y steps to their own `AGENTS.md` / hooks; the official skill's main file only demands a build.
- Web Codegen Scorer is still useful as a design example (a scorer with several deterministic ratings plus a repair attempt), but should not be recommended as a maintained tool. It evaluated models/prompts, not the day-to-day edit loop.

### Gaps
- The skill's `references/` files (testing, e2e) were not read; they may contain more verification guidance.
- The WebMCP and design-patterns pages were not read.
- No official successor to Web Codegen Scorer was found (no exhaustive search).
- No angular.dev page documenting the in-page AI tools was found.

## Testing and runtime signals: test runner, Vitest Browser Mode, Playwright, browser MCP/CLI, accessibility, static checks

### Takeaway
Vitest (with jsdom) is the default runner for new Angular projects. Around it sits a layered set of signals: compiler/lint, unit, browser-mode, e2e, live-browser inspection, accessibility, visual and budgets.

### Cited Findings
Unit tests
- New CLI projects use Vitest with `jsdom` (`happy-dom` is the other supported option). — [angular.dev testing](https://angular.dev/guide/testing)
- `ng test` watches by default; with `CI=true` it runs once non-interactively; otherwise use `--no-watch --no-progress`. `--coverage` writes to `coverage/`. — [angular.dev testing](https://angular.dev/guide/testing)
- Vitest has a `minimal` reporter (alias `agent`), auto-enabled when it detects an AI coding agent: only failures and errors are printed, and passing-test console logs and the summary are suppressed. — [Vitest reporters](https://vitest.dev/guide/reporters)
- Component harnesses let tests interact with components like a user through a stable API, are less brittle against DOM changes, work in unit and e2e tests; Angular Material ships harnesses for its components. — [Component harnesses](https://angular.dev/guide/testing/component-harnesses-overview)

Vitest Browser Mode
- In Angular: install `@vitest/browser-playwright` + `playwright` (or webdriverio / preview) and set `browsers` or `--browsers`; headless under `CI`, or use e.g. `chromiumHeadless`. `preview` is not for CI. — [angular.dev testing](https://angular.dev/guide/testing)
- Vitest recommends the Playwright provider; Trace View captures DOM snapshots per test. — [Vitest Browser Mode](https://vitest.dev/guide/browser/)
- Visual regression: `toMatchScreenshot` (pixelmatch). The first run creates a baseline and fails; rendering varies by OS, GPU, fonts and browser, so generate references in CI. — [Vitest VRT](https://vitest.dev/guide/browser/visual-regression-testing)

E2E and Playwright
- `ng e2e` prompts to add a package if no target exists: `playwright-ng-schematics`, Cypress, Nightwatch, WebdriverIO or Puppeteer. — [Angular e2e](https://angular.dev/tools/cli/end-to-end)
- `toMatchAriaSnapshot` compares the accessibility tree against a YAML template. With no update flag, missing snapshots are created but the test fails; `-u` updates mismatches. — [ARIA snapshots](https://playwright.dev/docs/aria-snapshots)
- Playwright Test Agents: planner (writes a Markdown plan to `specs/`), generator (writes tests to `tests/`), healer (replays failures, patches, reruns; skips the test if it judges the functionality broken). Setup: `npx playwright init-agents --loop=vscode|claude|codex|opencode`. — [Test agents](https://playwright.dev/docs/test-agents)
- Playwright MCP works on the accessibility tree (`browser_snapshot`, `browser_find`), offers `browser_console_messages`; with `--caps=testing` `browser_verify_element_visible/text_visible/list_visible/value` and `browser_generate_locator`; with `--caps=network` request inspection and mocking. README: "Playwright MCP is not a security boundary." — [playwright-mcp](https://github.com/microsoft/playwright-mcp)
- Playwright CLI (`playwright-cli`, Node 20+) is positioned as more token-efficient for coding agents; MCP for persistent state and exploratory or long-running loops. Has `snapshot`, `console`, `requests`, `screenshot`, tracing; `playwright-cli install --skills`. No benchmarks in the README. — [playwright-cli](https://github.com/microsoft/playwright-cli)

Chrome DevTools MCP
- Relevant tools: `list_console_messages`, `get_console_message`, `list_network_requests`, `get_network_request`, `take_snapshot`, `take_screenshot`, `evaluate_script`, `lighthouse_audit`, `performance_start_trace` / `_stop_trace` / `_analyze_insight`, `emulate`, plus input and navigation tools. Third-party, WebMCP, network-mock and other categories are off by default. — [tool reference](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md)
- Flags `--headless`, `--isolated`, `--slim`; there is also a `chrome-devtools` CLI. Usage statistics are on by default (`--no-usage-statistics` to opt out); `--no-performance-crux` stops sending trace URLs to the CrUX API. — [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

Accessibility
- `@axe-core/playwright`: `expect((await new AxeBuilder({ page }).analyze()).violations).toEqual([])`, filterable with `.withTags(['wcag2a','wcag2aa',...])`. Automated scans find only some problems; manual testing is still needed. — [Playwright a11y](https://playwright.dev/docs/accessibility-testing)
- `@angular-eslint/eslint-plugin-template` accessibility preset: `alt-text`, `click-events-have-key-events`, `elements-content`, `interactive-supports-focus`, `label-has-associated-control`, `mouse-events-have-key-events`, `no-autofocus`, `no-distracting-elements`, `role-has-required-aria`, `table-scope`, `valid-aria`. — [angular-eslint template plugin](https://github.com/angular-eslint/angular-eslint/blob/main/packages/eslint-plugin-template/README.md)

Static and build signals
- Extended diagnostics flag template patterns that compile but are often bugs; need `strictTemplates`; default severity is warning. `"defaultCategory": "error"` makes the build fail (and upgrades may add new checks). — [Extended diagnostics](https://angular.dev/extended-diagnostics)
- Bundle budgets: `maximumWarning` / `maximumError`; types include `initial` and `anyComponentStyle`. — [Angular build](https://angular.dev/tools/cli/build)
- Architecture rules / guardrails (later lesson): Nx project tags and graph give agents ownership and dependency information. — [Nx AI](https://nx.dev/docs/features/enhance-ai)

### Inferences
Suggested ladder, cheapest and most deterministic first (my synthesis, not from any source):

| Layer | Signal | Typical trigger |
|---|---|---|
| 1 | Formatter, ESLint incl. template a11y rules | after each edit (hook) |
| 2 | TypeScript / strict templates / extended diagnostics as errors (`devserver_wait_for_build`, `ng build`) | after each edit or turn |
| 3 | Vitest unit/component tests (harnesses; agent reporter) | end of turn |
| 4 | Vitest Browser Mode, Playwright e2e, axe, ARIA / screenshot snapshots | before "done" / CI |
| 5 | Live browser: console, network, Lighthouse, traces, signal/DI graph | debugging, UI acceptance |
| 6 | CI, budgets, human review | PR |

- Warnings (budgets, extended diagnostics) do not turn a loop red unless raised to errors.
- Loops can be gamed: healer may skip tests, and snapshot updates (`-u`, `--update`) can bless a regression. Forbid updating baselines or skipping tests without human approval.

### Gaps
- Whether the Vitest agent reporter is applied automatically under `ng test` (the CLI controls parts of Vitest config) is unverified.
- Vitest Browser Mode page (v5.1.2) shows no explicit stability label; which Vitest major Angular 22 ships with was not checked.
- Lighthouse CI and performance-budget tooling beyond Angular budgets were not researched.
- Angular runtime error / hydration error pages were not researched.

## Nx: AI features for feedback loops

### Takeaway
Nx contributes scoping (`nx affected`), agent setup (`configure-ai-agents`), an MCP server with CI and task-monitoring tools, and Self-Healing CI as an outer loop.

### Cited Findings
- `npx nx configure-ai-agents` adds CLAUDE.md / AGENTS.md guidance, skills (categories: workspace exploration, code generation, task execution, CI monitoring, package linking) and the Nx MCP server. Agents can monitor a pipeline, receive failures and suggested fixes, and repeat until it passes. — [Nx AI](https://nx.dev/docs/features/enhance-ai)
- `nx affected -t <targets>` runs only tasks affected by changed files (by task inputs); default base `main`, head the working tree; CI should use the last successful commit on main (`nrwl/nx-set-shas`). `--graph`, `--explain`, `--files`. — [nx affected](https://nx.dev/docs/features/ci-features/affected)
- Nx MCP default tools: `nx_docs`, `nx_current_running_tasks_details`, `nx_current_running_task_output`, `nx_visualize_graph` (needs IDE with Nx Console), `ci_information`, `ci_task_output`, `update_self_healing_fix`. With `--no-minimal`: `nx_workspace`, `nx_workspace_path`, `nx_project_details`, `nx_available_plugins`, `nx_generators`, `nx_generator_schema`. `--minimal` defaults to true. — [Nx MCP](https://nx.dev/docs/reference/nx-mcp)
- Self-Healing CI: needs Nx Cloud with VCS integration (GitHub, GitLab, Azure DevOps, Bitbucket), enabled in settings; add `npx nx fix-ci` as an always-run final step. Auto-apply only if the task matches include patterns, the agent is highly confident, and the fix was verified; otherwise apply via PR comment, editor, Cloud UI or `nx apply-locally`. — [Self-Healing CI](https://nx.dev/docs/features/ci-features/self-healing-ci)

### Inferences
- `nx affected -t lint test build e2e` is a natural single "done" command for agents in a monorepo. With default `base=main`, work committed directly on local main needs an explicit `--base`.

### Gaps
- Exact installed skill names are not on the fetched page.
- Pricing/plan requirements for Self-Healing CI are not stated on the page.

## Agent-side mechanisms that enforce loops (tool-neutral comparison)

### Takeaway
Claude Code, Codex, Copilot and Cursor all have an end-of-turn hook that can force another turn with feedback, plus post-tool/post-edit hooks. Each needs a loop limit; goal commands use a model as judge instead of a script.

### Cited Findings
Claude Code
- Hooks are shell commands at lifecycle points; exit 2 blocks / feeds stderr back (behavior varies per event). Types include command, `prompt` (single-turn LLM check) and `agent` (multi-turn with tools, experimental), plus HTTP. — [Hooks guide](https://code.claude.com/docs/en/hooks-guide)
- A Stop hook is overridden after eight consecutive blocks with no tool call in between; check `stop_hook_active`. — [Hooks guide](https://code.claude.com/docs/en/hooks-guide)
- `/goal <condition>`: a small fast model judges after each turn (not met / met / impossible). It runs no commands and sees only the conversation, so the condition should name a check ("`npm test` exits 0"). Bound with "or stop after 20 turns". Works headless: `claude -p "/goal ..."`. `/loop` is interval-based instead. — [/goal](https://code.claude.com/docs/en/goal)
- Headless: `claude -p`, `--allowedTools`, `--permission-mode`, `--output-format json|stream-json`, `--json-schema`; non-zero exit on failed run. `--bare` skips hooks, skills, MCP and CLAUDE.md, and is said to become the `-p` default in a future release. — [Headless](https://code.claude.com/docs/en/headless)

OpenAI Codex
- Events include `PreToolUse`, `PostToolUse`, `Stop`; `Stop` continues with `{"decision":"block","reason":...}` or exit 2 + stderr; `stop_hook_active` available. Config: `~/.codex/hooks.json` or trusted `.codex/hooks.json`; hooks must be trusted via `/hooks`. — [Codex hooks](https://learn.chatgpt.com/docs/hooks)
- Headless is `codex exec`. — [Non-interactive mode](https://developers.openai.com/codex/noninteractive) (search result only, page not fetched)

GitHub Copilot
- `preToolUse`, `postToolUse` (can add `additionalContext`), `agentStop`; `decision: "block"` forces another turn with `reason` as prompt; after 8 consecutive blocks the CLI ends the turn. Repo config `.github/hooks/*.json`. CLI supports all events; cloud agent a subset (including `agentStop`). Prompt hooks do not fire in `-p`; there is an autopilot mode. — [Copilot hooks reference](https://docs.github.com/en/copilot/reference/hooks-configuration)

Cursor
- `afterFileEdit` and `stop` hooks; `stop` can return `followup_message`, submitted as the next user message; `loop_limit` default 5 (`null` removes it); exit 2 blocks; other failures are fail-open unless `failClosed: true`. `.cursor/hooks.json`. — [cursor.com/docs/hooks](https://cursor.com/docs/hooks) / [docs.grok.com hooks](https://docs.grok.com/build/agents-window/hooks)
- Caveat: `cursor.com/docs/agent/hooks` returned a 308 redirect to `docs.grok.com`, and the page is branded "Grok Build" while using Cursor identifiers. The reason (e.g. rebranding) is unverified; check before putting product names on a slide.
- Cursor treats Claude-Code-style Stop `decision: "block"` as a follow-up. — [Third-party hooks](https://cursor.com/docs/reference/third-party-hooks) (search snippet only)

Comparison

| | After edit/tool | End of turn can force continue | Built-in cap | Headless |
|---|---|---|---|---|
| Claude Code | `PostToolUse` | `Stop` (exit 2 / block); `/goal` | 8 blocks without tool call | `claude -p` |
| Codex | `PostToolUse` | `Stop` (block / exit 2) | not found | `codex exec` |
| Copilot | `postToolUse` | `agentStop` (block) | 8 consecutive | `-p` / cloud agent |
| Cursor | `afterFileEdit` | `stop` (`followup_message`) | `loop_limit` 5 | not researched |

### Inferences
- Tool-neutral pattern: one project script (e.g. `npm run verify` or `nx affected ...`) that all hooks, goal conditions and CI call. Hooks give deterministic enforcement; goal commands give model-judged persistence.
- `--bare` in CI would silently drop hook-based verification, so CI should run the checks as separate pipeline steps.

### Gaps
- Codex `/goal`: only search results seen ([follow goals](https://developers.openai.com/codex/use-cases/follow-goals), [exec discussion](https://github.com/openai/codex/discussions/21764), [issue 52950](https://github.com/openai/codex/issues/52950)); support in `codex exec` is unclear/conflicting. Unverified.
- Copilot and Cursor goal commands and Cursor headless CLI were not researched.
- Most pages were read through a summarizing fetch tool; verify any quote before using it verbatim on slides.
