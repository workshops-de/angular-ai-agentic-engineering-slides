# Superpowers (obra / Jesse Vincent)

Research date: 2026-12-03. Basis: `main` at commit 22f0b46 (2026-11-03, "Release v7.0.2"), read from a shallow clone; GitHub API; author's blog; GitHub issues. Nothing was installed or executed. Imperative text quoted from SKILL.md files is reported as data.

Short link base used below: `R` = https://github.com/obra/superpowers/blob/main

## What is it, who maintains it, version, license, adoption

### Takeaway
Superpowers is an MIT-licensed, zero-dependency plugin that packages a whole development methodology as 15 Agent Skills plus a session-start bootstrap; it is maintained by Jesse Vincent and Prime Radiant, current release v7.0.2 (2026-11-03), and is among the most adopted agent plugins.

### Cited Findings
- Self-description: "a complete software development methodology for your coding agents, built on top of a set of composable skills and some initial instructions that make sure your agent uses them." — [README](https://github.com/obra/superpowers/blob/main/README.md)
- Built by Jesse Vincent "and the rest of the folks at Prime Radiant"; commercial support, tooling and managed spending offered via sales contact. — [README](https://github.com/obra/superpowers/blob/main/README.md)
- Vincent describes himself as founder and CEO of Prime Radiant, an applied AI research lab. — [About](https://blog.fsck.com/about/)
- Latest release v7.0.2, published 2026-11-03. — [Releases](https://github.com/obra/superpowers/releases/tag/v7.0.2), [Release notes](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)
- License MIT. — [plugin.json](https://github.com/obra/superpowers/blob/main/.claude-plugin/plugin.json)
- Repo created 2025-10-09; on 2026-12-03: 332,100 stars, 29,708 forks, 1,210 watchers, 388 open issues+PRs (GitHub's `open_issues_count` includes PRs). — [GitHub API](https://api.github.com/repos/obra/superpowers)
- Official Claude plugin listing: 1,009,371 installs, "Anthropic verified" badge (figure as returned by the fetch tool). — [claude.com/plugins/superpowers](https://claude.com/plugins/superpowers)
- Vincent, 2026-10-09 (self-reported): "#1 third-party plugin for Claude Code", "more than 1.1M installs", about to cross 300,000 stars, 12th most-starred project. — [What a year](https://blog.fsck.com/2026/10/09/what-a-year/)
- His About page is internally inconsistent (500k installs / top-50 vs 1M+ / top-15), apparently different update times. — [About](https://blog.fsck.com/about/)
- Release cadence in 2026: v5.0.0 (03-09), v5.1.0 (04-30), v6.0.0 (06-16), v6.1-6.3 (06-30 to 08-12), v6.4.1 (09-18), v7.0.0 (10-09), v7.0.2 (11-03). — [Release notes](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)
- Origin: announced 2025-10-09 alongside Claude Code's plugin system. — [Original post](https://blog.fsck.com/2025/10/09/superpowers/)
- Contribution stance: "94% PR rejection rate"; new skills generally not accepted; changes must work across all supported agents; zero third-party dependencies by design; a human-written summary is required in PRs. — [AGENTS.md](https://github.com/obra/superpowers/blob/main/AGENTS.md), [README](https://github.com/obra/superpowers/blob/main/README.md)

### Inferences
- It is effectively a vendor-led, tightly curated product, not a community skill collection; teams customise outside the core.
- Behaviour changes substantially between releases (reviewer structure, executing-plans, brainstorming, plan format all rewritten within 2026), so course material should pin a version.

### Gaps
- Star and install numbers measure popularity, not outcome quality; no independent study of effectiveness was found (and non-primary sources were out of scope).

## Skills, intended chain, and how they trigger

### Takeaway
15 skills; the chain is brainstorming → writing-plans → (using-git-worktrees at execution) → subagent-driven-development or executing-plans → final review → finishing-a-development-branch. Triggering rests on one SessionStart hook that injects `using-superpowers`, plus "Use when..." descriptions and explicit `REQUIRED SUB-SKILL: superpowers:<name>` cross-references.

### Cited Findings
Exact names with frontmatter descriptions (abridged) — all under [skills/](https://github.com/obra/superpowers/tree/main/skills); SKILL.md word counts measured locally:

| Skill | "Use when..." trigger | Words (SKILL.md) |
|---|---|---|
| `using-superpowers` | starting any conversation | 492 |
| `brainstorming` | description starts "You MUST use this before any creative work" | 2658 |
| `writing-plans` | you have a spec for a multi-step task, before touching code | 1639 |
| `using-git-worktrees` | feature work needs isolation / before executing plans | 1069 |
| `subagent-driven-development` (SDD) | executing plans with independent tasks in the current session | 2897 |
| `executing-plans` | inline execution chosen, or no subagent tool | 2985 |
| `dispatching-parallel-agents` | 2+ independent tasks without shared state | 865 |
| `test-driven-development` | implementing any feature or bugfix, before implementation code | 1475 |
| `systematic-debugging` | any bug, test failure, unexpected behavior, before fixes | 1454 |
| `verification-before-completion` | about to claim work is complete/fixed/passing | 580 |
| `requesting-code-review` | completing tasks, major features, before merging | 425 |
| `receiving-code-review` | receiving review feedback, before implementing it | 913 |
| `finishing-a-development-branch` | implementation complete, tests pass, decide integration | 1269 |
| `writing-skills` | creating, editing, verifying skills | 2409 |
| `diagnosing-superpowers` (new in 6.4.1) | a session went wrong and the user wants to know why | 1071 |

Bootstrap:
- `hooks/hooks.json` registers a synchronous `SessionStart` hook with matcher `startup|clear|compact`. — [hooks.json](https://github.com/obra/superpowers/blob/main/hooks/hooks.json)
- The `session-start` bash script reads the full `using-superpowers/SKILL.md` and injects it as `additionalContext`, wrapped in `<EXTREMELY_IMPORTANT>` and starting "You have superpowers." — [hooks/session-start](https://github.com/obra/superpowers/blob/main/hooks/session-start)
- `using-superpowers` demands: invoke relevant skills "BEFORE any response or action"; even a "1% chance" a skill applies means it must be invoked; announce "Using [skill] to [purpose]"; create a todo per checklist item; process skills (brainstorming, systematic-debugging) before implementation skills; before entering plan mode, brainstorm first. — [using-superpowers](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md)
- It contains a `<SUBAGENT-STOP>` block (dispatched subagents ignore it) and states that user instructions (CLAUDE.md, AGENTS.md, direct requests) take precedence over skills. — [same](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md)
- Harnesses without a session hook differ: Antigravity bootstraps through the skill description; Hermes loses the bootstrap if compaction drops the first turn. — [README](https://github.com/obra/superpowers/blob/main/README.md)
- Acceptance test for an install: "Let's make a react todo list" must auto-trigger `brainstorming` before any code. — [README](https://github.com/obra/superpowers/blob/main/README.md)

Chain:
- README "Basic Workflow": brainstorming, using-git-worktrees, writing-plans, SDD or executing-plans, test-driven-development, requesting-code-review, finishing-a-development-branch; "Mandatory workflows, not suggestions." — [README](https://github.com/obra/superpowers/blob/main/README.md)
- brainstorming's only permitted next step after approval is `writing-plans`. — [brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)
- writing-plans hands off to SDD ("Subagent-driven", most thorough) or executing-plans ("Native", cheapest) after the user reviews the plan. — [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md)
- Both executors require using-git-worktrees first and end in finishing-a-development-branch; executing-plans additionally marks test-driven-development and verification-before-completion as required, and systematic-debugging when code is wrong. — [SDD](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md), [executing-plans](https://github.com/obra/superpowers/blob/main/skills/executing-plans/SKILL.md)
- `/brainstorm`, `/write-plan`, `/execute-plan` slash commands and the named `code-reviewer` agent were removed in v5.1.0. — [Release notes](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)

### Inferences
- The "loop" is: one human-heavy front end (intent, design, plan), then a long autonomous execution loop with its own review and fix inner loops, then a human integration decision. Good mapping for a "Loop Engineering" comparison.
- No skill name or description is framework-specific; Angular knowledge must come from other skills (using-superpowers explicitly lets "implementation skills" follow process skills).

### Gaps
- README is partly stale against the skills, so verify claims in SKILL.md: README says plan tasks take "2-5 minutes" with "complete code" (replaced in 6.4.2); still describes SDD as "two-stage review (spec compliance, then code quality)" (6.0 merged the two reviewers into one with two verdicts); lists finishing options "merge/PR/keep/discard" (skill shows three; discard only on explicit request); says small brainstorming changes are "agreed in chat" (current skill writes a short design doc). — [README](https://github.com/obra/superpowers/blob/main/README.md) vs [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md), [release notes](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md), [finishing](https://github.com/obra/superpowers/blob/main/skills/finishing-a-development-branch/SKILL.md), [brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)
- Actual triggering reliability per harness/model was not tested here.

## Artifacts, human checkpoints, verification gates, TDD, worktrees, subagents

### Takeaway
Durable artifacts are a committed design doc and plan, plus git-ignored execution scratch (ledger, briefs, reports, review diffs). Humans gate design, plan and integration; in between the agent is told not to stop, and records its own decisions as "Rulings".

### Cited Findings
Artifacts:
- Design doc `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`, committed; must cover intent, goals/non-goals/anti-goals, constraints, 2-3 approaches with trade-offs and the chosen one. — [brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)
- Plan `docs/superpowers/plans/YYYY-MM-DD-<feature>.md` with header (Goal, Architecture, Tech Stack, Spec path, Global Constraints, Review Focus) and per task: Files, Interfaces (Consumes/Produces), checkbox steps (failing test, run to fail, implement, run to pass, commit). — [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md)
- "A plan records decisions. It's not a transcript of the code": exact signatures, test names/assertions, spec values; implementer writes bodies. — [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md), [v6.4.2](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)
- Per-plan workspace `<repo>/.superpowers/sdd/...` (git-ignored): `progress.md` ledger, task briefs, implementer reports, review packages; created by helper scripts; survives compaction; deleted after a clean final review. — [SDD](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md)
- Visual companion: optional local web server for mockups/diagrams during brainstorming. — [brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)

Human checkpoints:
- `<HARD-GATE>`: "Nothing gets built until your human partner approves the design doc" (exceptions: user opted out of questions; agreed throwaway spike). Before that, user picks among approaches. — [brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)
- User reviews the saved plan and chooses execution method; approving an idea does not count as approving the plan. — [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md), [v6.4.1](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)
- Consent before creating a worktree (unless preference declared). — [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/SKILL.md)
- During execution only four things stop: irreversible/destructive operation; security-sensitive action; side effect outside the worktree (merge, push to shared branch, publish); plan so broken every path is a guess. Otherwise decide, and log `Ruling: <what> — <why> — <cost if wrong>`; all rulings are listed in the final message. — [SDD](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md), [final-review](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/references/final-review.md)
- Finishing: full suite must be green, then menu: 1 merge locally, 2 push + PR, 3 keep branch; destructive discard needs the typed word `discard`. — [finishing](https://github.com/obra/superpowers/blob/main/skills/finishing-a-development-branch/SKILL.md)
- README: autonomous runs of "a couple hours at a time" are "not uncommon". — [README](https://github.com/obra/superpowers/blob/main/README.md)

Verification gates:
- "NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE"; gate: identify command → run → read output/exit code → verify → only then claim; agent success reports must be checked against the VCS diff. — [verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md)
- SDD: pre-flight conflict scan of the plan (table in ledger); per task one reviewer with two verdicts (spec compliance, quality); fix loop max five rounds (1-3 resume implementer, 4-5 fresh, more capable model), then "breaker" adjudication; final whole-branch review on the most capable model, one fix wave, one scoped re-review. — [SDD](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md), [preflight](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/references/preflight.md), [fix-loop](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/references/fix-loop.md), [final-review](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/references/final-review.md)
- Task reviewer is read-only and told "Do Not Trust the Report". — [task-reviewer-prompt](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/task-reviewer-prompt.md)
- executing-plans: `task-done` script runs the tests and writes the ledger completion line only if they pass (a deterministic, non-prose gate); one fresh final review, no re-review; without a subagent tool, a declared self-review. — [executing-plans](https://github.com/obra/superpowers/blob/main/skills/executing-plans/SKILL.md)
- receiving-code-review: verify feedback against the codebase before implementing, push back when wrong, no performative agreement. — [receiving-code-review](https://github.com/obra/superpowers/blob/main/skills/receiving-code-review/SKILL.md)
- systematic-debugging: four phases, "NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST"; after 3+ failed fixes, question the architecture. — [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md)

TDD stance:
- "NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST"; code written before the test is to be deleted, not kept as reference; exceptions (throwaway prototypes, generated code, config files) require asking the human; the project's whole test suite defines green. — [test-driven-development](https://github.com/obra/superpowers/blob/main/skills/test-driven-development/SKILL.md)
- Spikes in brainstorming get no or minimal tests and skip plan and review. — [brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)
- Nuance: the implementer subagent template says "Write tests (following TDD if task says to)", so in SDD TDD is carried by the plan's task steps. — [implementer-prompt](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/implementer-prompt.md)

Worktrees and subagents:
- Worktrees: detect existing isolation (with submodule guard) → prefer harness-native tool → fall back to `git worktree` in `.worktrees/` (must be git-ignored); runs project setup (`npm install` for package.json); cleanup only for worktrees it created. — [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/SKILL.md), [finishing](https://github.com/obra/superpowers/blob/main/skills/finishing-a-development-branch/SKILL.md)
- Subagents never inherit session history; context is passed as files; implementers never spawn subagents; never parallel implementers; model must be named explicitly per dispatch (cheapest adequate tier). — [SDD](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md)
- Parallelism lives in `dispatching-parallel-agents` (one agent per independent problem domain). — [skill](https://github.com/obra/superpowers/blob/main/skills/dispatching-parallel-agents/SKILL.md)
- brainstorming "builder check": a fresh subagent reads the design as the builder and returns only blocking questions. — [builder-check-prompt](https://github.com/obra/superpowers/blob/main/skills/brainstorming/builder-check-prompt.md)
- Opt-in on Claude Code: run the SDD controller itself as a nested mid-tier subagent; release notes report about half cost and wall clock. — [claude-code-tools](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/references/claude-code-tools.md), [v6.4.1](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)

### Inferences
- Most gates are prompt-enforced (the model follows them or not); the exceptions seen are helper scripts such as `task-done`, `review-package` (rejects empty/non-descendant ranges) and the SessionStart injection. No CI or merge enforcement is part of the skills read.
- "Rulings, not stalls" moves human judgment from synchronous interruption to after-the-fact review; teams need to actually read the rulings list.
- Angular: TDD assumes a fast, runnable test command; examples are TypeScript (`npm test`, one uses `jest.fn()`), so teams should state their runner/`nx` commands in instructions, which take precedence.

### Gaps
- No built-in handling of PR review by humans, ticketing, CI, or multi-developer coordination was found in the files read (not all supporting files were read).

## How skills are written and tested; visible authoring techniques

### Takeaway
`writing-skills` treats a skill as code under TDD: observe an agent fail without it, write the minimum that fixes the failure, close loopholes, re-test. This is the richest learning material for people who already write skills.

### Cited Findings
- "Writing skills IS Test-Driven Development applied to process documentation"; "NO SKILL WITHOUT A FAILING TEST FIRST", also for edits. Mapping: test case = pressure scenario with subagent; RED = baseline violation without skill; GREEN = compliance with skill; refactor = close loopholes. — [writing-skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)
- Description rule: says only when to use, starts "Use when...", third person, never summarises the workflow. Evidence given: a description mentioning "code review between tasks" made an agent do one review although the body required two. — [discovery.md](https://github.com/obra/superpowers/blob/main/skills/writing-skills/references/discovery.md)
- Discovery: keyword coverage (error messages, symptoms), verb-first/gerund names; cross-reference as `REQUIRED SUB-SKILL: superpowers:x`; avoid `@file` links because they force-load context; frontmatter `name` + `description`, max 1024 chars. — [discovery.md](https://github.com/obra/superpowers/blob/main/skills/writing-skills/references/discovery.md)
- Token targets: getting-started <150 words, frequently loaded <200, others <500. — [discovery.md](https://github.com/obra/superpowers/blob/main/skills/writing-skills/references/discovery.md). Note: the measured SKILL.md sizes in the table above (425-2985 words; 13 of 15 over 500) do not meet these targets.
- "Match the Form to the Failure": rule violated under pressure → prohibition + rationalization table + red flags; wrong output shape → positive recipe/contract; omitted element → REQUIRED template slot; conditional behaviour → condition on an observable predicate. Prohibitions backfire on shaping problems; "No nuance clauses"; exemption clauses don't scope. — [writing-skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)
- Micro-testing wording: fresh context per sample, always a no-guidance control (if control doesn't fail, don't write the guidance), 5+ reps, read flagged matches manually, treat variance as a signal. — [writing-skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)
- Pressure scenarios combine 3+ pressures (time, sunk cost, authority, exhaustion). — [testing-skills-with-subagents](https://github.com/obra/superpowers/blob/main/skills/writing-skills/references/testing-skills-with-subagents.md)
- Test method differs by skill type (discipline, technique, pattern, reference). Don't write skills for one-offs, project-specific conventions (use instructions file) or anything enforceable by automation. — [writing-skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)
- Bulletproofing: forbid specific workarounds; "Violating the letter of the rules is violating the spirit of the rules"; rationalization table from verbatim baseline excuses; red-flags list. — [bulletproofing.md](https://github.com/obra/superpowers/blob/main/skills/writing-skills/references/bulletproofing.md)
- Persuasion principles are used deliberately (Cialdini; cites Meincke et al. 2025, compliance 33% → 72%, a study on getting LLMs to comply with objectionable requests, not on coding skills; study not independently checked here). Discipline skills: authority + commitment + social proof; avoid liking and reciprocity; ethical test given. — [persuasion-principles.md](https://github.com/obra/superpowers/blob/main/skills/writing-skills/references/persuasion-principles.md)
- Other visible techniques: graphviz `dot` flowcharts for non-obvious decisions; progressive disclosure ("read references/fix-loop.md before every round"); prompt templates as separate files; bundled scripts invoked via interpreter (`bash scripts/x`); hand artifacts over as files; ledger as compaction-proof memory. — [SDD](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md), [writing-skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)
- v7.0.1 trimmed three long skills so they survive compaction on Claude Code better. — [Release notes](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)
- The project's skill philosophy knowingly "differs from Anthropic's published guidance"; compliance rewrites are rejected without eval evidence. Anthropic's guidance is nevertheless bundled as a reference. — [AGENTS.md](https://github.com/obra/superpowers/blob/main/AGENTS.md), [writing-skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)
- Behaviour evals live in a separate repo (superpowers-evals; "Quorum" harness driving real Claude Code/Codex/Gemini sessions, LLM-graded plus deterministic checks; 3-30+ min per scenario). `tests/` covers plugin code. — [docs/testing.md](https://github.com/obra/superpowers/blob/main/docs/testing.md), [superpowers-evals](https://github.com/prime-radiant-inc/superpowers-evals/)
- Early history: first pressure tests were quiz-like and meaningless ("like they were on a gameshow") until replaced by realistic pressure scenarios. — [Original post](https://blog.fsck.com/2025/10/09/superpowers/)
- Release notes show measured wording changes, e.g. 7.0.2 filler questions 41 → 23 in blind-graded tests; 6.4.2 plans took a quarter of the time and about a third of the tokens in the reproduced case (self-reported). — [Release notes](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)

### Inferences
- Lesson candidates: (1) "description = trigger only", (2) baseline-first skill testing with a control group, (3) match guidance form to failure type, (4) rationalization tables, (5) move state and large content to files.
- Possible tension worth discussing: heavy imperative style ("ABSOLUTELY MUST", "Iron Law") is intentional here, whereas v7 brainstorming is written in a calm explanatory voice; the repo itself says form should follow the failure.

### Gaps
- The eval repository's contents and results were not inspected; figures in release notes are not independently verified.

## Installation, supported tools, customisation, overhead, limitations, criticism

### Takeaway
One plugin command on Claude Code, with native packaging for many other harnesses; customisation is mainly through instruction files that override skills. The main costs, documented in the project's own tracker, are time and tokens from questioning, planning, and per-task review loops, plus churn between releases.

### Cited Findings
Install and tools:
- Claude Code: `/plugin install superpowers@claude-plugins-official`, or `/plugin marketplace add obra/superpowers-marketplace` then `/plugin install superpowers@superpowers-marketplace`. — [README](https://github.com/obra/superpowers/blob/main/README.md)
- README install sections: Claude Code, Antigravity, Codex App, Codex CLI, Cursor, Devin CLI, Factory Droid, Gemini CLI, GitHub Copilot CLI, Grok Build CLI, Kimi Code, OpenCode, Pi, Qwen Code, Hermes Agent, Muse. Install separately per harness. — [README](https://github.com/obra/superpowers/blob/main/README.md)
- Telemetry: by default the visual companion loads a logo from Prime Radiant's site including the Superpowers version; disable with `SUPERPOWERS_DISABLE_TELEMETRY` (also honours `DISABLE_TELEMETRY`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`). — [README](https://github.com/obra/superpowers/blob/main/README.md)
- Official marketplace can lag behind releases (maintainer on #2530 regarding 7.0.2). — [#2530](https://github.com/obra/superpowers/issues/2530)

Customisation:
- User instructions in CLAUDE.md/AGENTS.md/GEMINI.md and direct requests take precedence over skills. — [using-superpowers](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md)
- Spec/plan locations and worktree directory preference are overridable; user can opt out of brainstorming questions or choose inline execution. — [brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md), [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md), [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/SKILL.md)
- Personal skills go in the runtime's skills directory (`~/.claude/skills/`); domain/project-specific skills belong in separate plugins, not core. — [writing-skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md), [AGENTS.md](https://github.com/obra/superpowers/blob/main/AGENTS.md)

Overhead and criticism (user reports are anecdotal, not verified):
- #743 "slowness" (open): user reports of requests going from under 10 min to 30-45 min; a trivial model+CRUD endpoint 35 min vs "2 minutes" with plain Claude Code; quota exhaustion. Maintainer asked for specifics. — [#743](https://github.com/obra/superpowers/issues/743)
- #1152 (open): a Codex Plus 5h token budget consumed by one SDD run on a fairly simple plan (v5.0.7). Maintainer: review loops are standard; a root cause (spec reviewer lacking git range) was later partly fixed. — [#1152](https://github.com/obra/superpowers/issues/1152), [maintainer comment](https://github.com/obra/superpowers/issues/1152#issuecomment-4526784069)
- #1120 (open): review spiral on trivial tasks, reporter estimates 10-15x cost (pre-6.0 two-reviewer flow). Maintainer: letting the model decide when to skip review made it skip mandatory ones. — [#1120](https://github.com/obra/superpowers/issues/1120), [reply](https://github.com/obra/superpowers/issues/1120#issuecomment-4274469651)
- #2017 (open): request for a "slim" version. Maintainer: 6.0 halved token spend and runtime; extra review and TDD "is always going to be" more expensive per session; newer models (Opus 5, Sol 5.6) were observed burning more tokens and repeating work. — [#2017](https://github.com/obra/superpowers/issues/2017), [comment](https://github.com/obra/superpowers/issues/2017#issuecomment-5124979213)
- #895 (closed 2026-09-26): plans over-specified implementation (full function bodies); a commenter reported a plan growing to ~1.2M characters. Maintainer first defended detail as enabling cheaper models; 6.4.2 later made plans leaner. — [#895](https://github.com/obra/superpowers/issues/895)
- #2530 (open, 40 comments / 50 reactions when queried): v7.0.0 brainstorming questions "annoying"; others defend the questions. 7.0.1 and 7.0.2 retuned; maintainer asked for transcripts. — [#2530](https://github.com/obra/superpowers/issues/2530), [release notes](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)
- #429 (open): no support for Claude Code Agent Teams. — [#429](https://github.com/obra/superpowers/issues/429)
- Project-acknowledged: SDD "costs a fresh context per task and per review"; native execution has "no independent review until the end"; controllers losing their place after compaction have re-dispatched whole task sequences ("most expensive failure observed"). — [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md), [SDD](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md)
- Release notes 6.0 claim similar quality about twice as fast with almost 50% fewer tokens on Claude Code and Codex (self-reported, "won't hold" for every workload). — [v6.0.0](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)
- Author's own caveat: building internet-scale systems still requires real expertise; for safety-critical or regulated work agentic engineering does not remove your obligations. — [What a year](https://blog.fsck.com/2026/10/09/what-a-year/)

### Inferences
- Best fit: multi-task features where a shipped mistake is costly; poor fit for tiny edits unless users use the opt-outs (brainstorming now does clear tiny tasks directly).
- For an Angular team: `.superpowers/` and `.worktrees/` ignore rules, per-worktree `npm install` cost in large workspaces, and where specs/plans are committed are practical adoption decisions. The setup step names `npm install` for any package.json, so pnpm/yarn teams should state their package manager.
- Because contribution of new skills is closed, extension happens through your own skills alongside Superpowers.

### Gaps
- No official token/cost figures per feature for current v7.0.2 were found.
- No documented mechanism for disabling individual skills was found in the files read (unverified whether harness settings allow it).
- Several maintainer replies in 2026 issues are AI-written on the maintainers' behalf (disclosed as such); not all issue threads were read in full, and #743/#895/#2530 content was summarised by a fetch tool, so quotes should be rechecked before putting them on slides.
- Blog posts for 7.0 and later beyond those cited (e.g. 6.4 post https://blog.fsck.com/2026/09/21/superpowers-6.4/) were only seen as search summaries.
