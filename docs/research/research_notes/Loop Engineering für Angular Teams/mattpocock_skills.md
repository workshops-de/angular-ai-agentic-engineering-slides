# Matt Pocock's Engineering Skills ("Skills For Real Engineers")

Research date: 2026-12-03. Repository state read: `main` at commit `1f8d61c` (2026-12-03), latest release v1.3.2. Repo links below point to `main`, so they may drift.

## 1. Which skills exist today (exact names, renames, deprecations)

### Takeaway
The plugin ships 27 "promoted" skills (20 engineering, 7 productivity). The names the user mentioned are today `/grill-me` (plus `/grill-with-docs`), `/to-spec` (formerly `to-prd`), `/to-tickets` (absorbed `to-issues` and `to-plan`) and `/triage`.

### Cited Findings
- Version 1.3.2; the plugin manifest lists exactly 27 skills — [plugin.json](https://github.com/mattpocock/skills/blob/main/.claude-plugin/plugin.json)
- Skills split by who can invoke them. "**User-invoked** skills are reachable only when you type them (e.g. `/grill-me`); their job is to orchestrate. **Model-invoked** skills can be invoked by you _or_ reached for automatically by the agent when the task fits; they hold the reusable discipline. A user-invoked skill may invoke model-invoked skills, but never another user-invoked one." — [README](https://github.com/mattpocock/skills/blob/main/README.md)

Full list with one-line purpose (all from the [README](https://github.com/mattpocock/skills/blob/main/README.md)):

| Bucket / invocation | Skill | Purpose |
|---|---|---|
| Engineering, user | `ask-matt` | Router: which skill or flow fits |
| Engineering, user | `grill-with-docs` | Grilling that also updates `GLOSSARY.md` and ADRs |
| Engineering, user | `triage` | Move issues through a state machine of triage roles |
| Engineering, user | `improve-codebase-architecture` | Scan for "deepening opportunities", HTML report, then grill one |
| Engineering, user | `setup-matt-pocock-skills` | Per-repo config: tracker, labels, doc layout |
| Engineering, user | `to-spec` | Synthesize conversation into a spec on the tracker |
| Engineering, user | `to-tickets` | Break plan/spec into tracer-bullet tickets with blocking edges |
| Engineering, user | `implement` | Build spec/tickets, drive `/tdd`, close with `/code-review` |
| Engineering, user | `implement-spec` | Whole spec on one integration branch with parallel subagents |
| Engineering, user | `wayfinder` | Huge efforts as a shared map of decision tickets |
| Engineering, user | `retro` | Suggest improvements to the agent's environment |
| Engineering, model | `prototype` | Throwaway prototype to answer a design question |
| Engineering, model | `diagnosing-bugs` | Disciplined diagnosis loop |
| Engineering, model | `research` | Background agent, primary sources, cited Markdown |
| Engineering, model | `tdd` | Red-green loop, one vertical slice at a time |
| Engineering, model | `domain-modeling` | Build/sharpen the domain model |
| Engineering, model | `codebase-design` | Vocabulary for deep modules |
| Engineering, model | `code-review` | Two-axis review (Standards + Spec) |
| Engineering, model | `pr` | Shape of a PR body |
| Engineering, model | `wizard` | Interactive bash script for human-only steps |
| Productivity, user | `grill-me` | Relentless interview about a plan |
| Productivity, user | `handoff` | Compact conversation into handoff doc |
| Productivity, user | `teach` | Multi-session teaching workspace |
| Productivity, user | `to-questionnaire` | Questionnaire for the person who can answer |
| Productivity, user | `wait-what` | Re-explain a message that didn't land |
| Productivity, model | `grilling` | Reusable interview primitive |
| Productivity, model | `writing-for-agents` | Writing skills, AGENTS.md/CLAUDE.md |

- Not promoted (not in plugin): `misc/` (`git-guardrails-claude-code`, `migrate-to-shoehorn`, `scaffold-exercises`, `setup-pre-commit`), described as "Tools I keep around but rarely use" — [misc README](https://github.com/mattpocock/skills/blob/main/skills/misc/README.md); "frozen and unmaintained" — [SCOPE.md](https://github.com/mattpocock/skills/blob/main/SCOPE.md)
- Beta `in-progress/`: `loop-me`, `writing-beats`, `writing-fragments`, `writing-shape`, `claude-handoff`, `setup-ts-deep-modules`, `software-factory`, `chief-of-staff`, `perfect-docs`. "they can change or disappear without warning" — [in-progress README](https://github.com/mattpocock/skills/blob/main/skills/in-progress/README.md)
- `software-factory` (beta) defines a factory as "a system of agents that turns tickets, PRs and schedules into merged code, deployed on remote infrastructure the user chooses" (relevant to loop engineering) — [SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/in-progress/software-factory/SKILL.md)

Renames and removals ([CHANGELOG](https://github.com/mattpocock/skills/blob/main/CHANGELOG.md)):
- 1.0.0: `diagnose` -> `diagnosing-bugs`; `write-a-skill` -> `writing-great-skills`; `caveman`, `zoom-out` removed; `ask-matt`, `codebase-design`, `domain-modeling` added
- 1.1.0: "**`to-prd` is renamed to `to-spec`** ... **`to-plan` and `to-issues` are merged into one `to-tickets` skill, and `to-issues` is deleted.**"; `review` -> `code-review`; `decision-mapping` -> `wayfinder`; `research` added
- 1.2.0: `writing-great-skills` -> `writing-for-agents` (breaking, no alias); removed `ubiquitous-language` (now `domain-modeling`), `design-an-interface` (now `codebase-design`), `qa` (now `triage` + `to-tickets`), `request-refactor-plan` (now `to-spec` + `improve-codebase-architecture`), `edit-article`, `obsidian-vault`; added `wait-what`, `to-questionnaire`, `wizard`, Claude Code plugin; `grilling` changed from one question at a time to round-by-round
- 1.3.0: added `implement-spec`, `pr`, `retro`; removed `resolving-merge-conflicts`; **`CONTEXT.md`/`CONTEXT-MAP.md` renamed to `GLOSSARY.md`/`GLOSSARY-MAP.md`**
- `skills/deprecated/` is empty: "a retired skill is deleted" — [deprecated README](https://github.com/mattpocock/skills/blob/main/skills/deprecated/README.md)
- Git tag dates: v1.0.0 2026-06-17, v1.1.0 2026-07-08, v1.2.0 2026-08-05, v1.3.0 2026-09-29, v1.3.2 2026-10-29 (tags in [repo](https://github.com/mattpocock/skills/tags)). The author's site dates v1.0 Jun 18 and v1.3 Oct 5 — [aihero.dev/skills](https://www.aihero.dev/skills)
- v1.3 rationale quote: "Writing code got cheap. Reading it did not." — [v1.3 changelog post](https://www.aihero.dev/skills-changelog-v13-implement-spec-pr-retro-and-glossary-md) (quote extracted by a summarizing fetch tool)

### Inferences
- Slide material or blog posts that mention `/to-prd`, `/to-issues` or `CONTEXT.md` are outdated. Training material should use `/to-spec`, `/to-tickets`, `GLOSSARY.md`.
- The set changes fast (four minor releases June to October 2026, with breaking renames), so a lesson should state the version it was checked against.

### Gaps
- Unreleased changesets sit on `main` (see section 2), so `main` differs slightly from the v1.3.2 plugin.
- The aihero.dev/skills page still contains the string `/domain-model` and a summarizing fetch reported "featured" links with old slugs (`/to-prd`, `/to-issues`); a raw-HTML grep found no `/to-prd` or `/to-issues` text. Treat the site's featured-link slugs as unverified.

## 2. Intended flows, artifacts, human checkpoints, verification, setup

### Takeaway
One main flow (grill -> spec -> tickets -> implement with TDD -> review -> PR -> retro), with two on-ramps for bugs/requests (`triage`, `diagnosing-bugs`) and one for huge efforts (`wayfinder`). The human drives every phase transition by typing the next skill; artifacts live in the issue tracker plus a few Markdown files in the repo.

### Cited Findings

Main flow ("idea -> ship"), source [ask-matt/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md):
1. `/grill-with-docs` (in a repo) or `/grill-me` (no repo, stateless)
2. If a question needs a runnable answer: `/handoff` -> `/prototype` -> `/handoff` back
3. Multi-session build? Yes: `/to-spec` -> `/to-tickets` -> either `/implement` per ticket with `/clear` between, or `/implement-spec`. No: `/implement` directly in the same context
4. `/pr` shapes the PR body; `/retro` "closes the loop": "Mechanical mistakes become deterministic checks; judgement calls become coding standards."
- Context hygiene: "Keep steps 1–3 in **one unbroken context window**"; "smart zone" of about 150k tokens — [same](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md)
- Phase-boundary options: Continue, `/clear`, `/handoff`, subagent, `/compact` — [same](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md)

Grilling ([grilling/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md)):
- Decisions form a "design tree"; each round asks the whole "frontier" of currently answerable questions, numbered, each with a recommended answer
- "Finding _facts_ is your job, never the user's." / "The _decisions_ are the user's"
- Confirmation gate: "Do not act on it until the user confirms you have reached a shared understanding."
- No question cap by design ("some plans need three questions, some need fifty") — [question-limits](https://github.com/mattpocock/skills/blob/main/.out-of-scope/question-limits.md)
- `grill-with-docs` and `grill-me` are one-line wrappers around `grilling` (+ `domain-modeling`) — [grill-with-docs/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md)

Spec ([to-spec/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-spec/SKILL.md)):
- No interview; synthesizes what was discussed
- Checkpoint: proposes test "seams" and checks them with the user ("the ideal number is one")
- Template: Problem Statement, Solution, User Stories ("A LONG, numbered list"), Implementation Decisions, Testing Decisions, Out of Scope, Further Notes; no file paths or code snippets (prototype exception)
- Published to the issue tracker with label `ready-for-agent`

Tickets ([to-tickets/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md)):
- "tracer bullet" vertical slices: "cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests)", demoable on its own, sized for one fresh context window; prefactoring first
- Wide refactors use expand–contract instead of vertical slices
- Checkpoint: "Quiz the user" on granularity and blocking edges; "Iterate until the user approves the breakdown."
- Published as native issues/sub-issues with native blocking links, or one file per ticket locally; labelled `ready-for-agent`

Implementation:
- `implement`: fetch ticket and state its title; use `tdd` "where possible, at pre-agreed seams"; typecheck and single test files regularly, full suite once at end; commit to current branch; then `code-review`; commit fixes on top — [implement/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md)
- The README still says `implement` closes with review "before committing" ([README](https://github.com/mattpocock/skills/blob/main/README.md)); `SKILL.md` on `main` commits first, then reviews. The changeset for this change is unreleased — [changeset](https://github.com/mattpocock/skills/blob/main/.changeset/implement-commit-before-review.md). Contradiction is due to timing/docs lag.
- `implement-spec`: tickets as a "task graph"; implementer subagents in own worktrees/branches across the ready frontier, each using `tdd`; merger subagent integrates; one `code-review` over the integration branch; findings fixed by a fresh subagent; draft PR only if the tracker closes work through PRs or the user asks — [implement-spec/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement-spec/SKILL.md)
- For truly unattended work the author points to deterministic loops instead: "a deterministic loop ([Sandcastle](https://github.com/mattpocock/sandcastle), a shell script, a CI job) is faster, cheaper, and more..." (sentence truncated in my extract) — [implement-spec docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/implement-spec.md)

Verification:
- `tdd`: "TDD is the red → green loop." "**Test only at pre-agreed seams.**" confirmed with the user before any test is written. Anti-patterns: implementation-coupled, tautological, horizontal slicing. "Refactoring is not part of the loop. It belongs to the review stage" — [tdd/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md)
- `code-review`: needs a fixed point; two parallel fresh-context subagents: Standards (repo docs such as `CODING_STANDARDS.md`/`CONTRIBUTING.md` plus a baseline of 12 Fowler smells; "The repo overrides.") and Spec (missing requirements, scope creep, wrong implementation). Results are not merged or reranked — [code-review/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md)
- `diagnosing-bugs`, six phases: (1) build a feedback loop that goes red ("**This is the skill.**"; "No red-capable command, no Phase 2."), (2) reproduce + minimise, (3) 3–5 ranked falsifiable hypotheses shown to the user (non-blocking if AFK), (4) instrument one variable at a time, (5) regression test before fix if a correct seam exists, (6) cleanup. Secrets must be redacted — [diagnosing-bugs/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/diagnosing-bugs/SKILL.md)
- `pr`: three sections: Summary (smallest visual), Evidence (before/after; screenshots "S-tier", test output "A-tier"), Merge Danger (one-way/two-way door, blast radius); visuals adapted from Dex Horthy's `show-me` — [pr/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/pr/SKILL.md)
- `retro`: categories include navigation, automated checks, coding standards, AGENTS.md, tool economy, no-ops, information access; "the review agent should be responsible for imposing coding standards, not the implementation agent." `CODING_STANDARDS.md` is read at review, not implementation; CLAUDE.md/AGENTS.md "used incredibly sparingly" — [retro/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md)

Triage on-ramp ([triage/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/triage/SKILL.md)):
- Category labels: `bug`, `enhancement`. State labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Exactly one of each per issue
- Transitions: unlabeled -> `needs-triage` -> `needs-info` | `ready-for-agent` | `ready-for-human` | `wontfix`; `needs-info` -> `needs-triage` after reporter reply; maintainer can override
- Steps: gather context (incl. redundancy and prior-rejection checks), recommend and "Wait for direction", verify the claim (reproduce), grill if needed, apply outcome
- `ready-for-agent` posts an "agent brief" comment: "The original body and discussion are context: the agent brief is the contract." — [AGENT-BRIEF.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/triage/AGENT-BRIEF.md)
- Rejected enhancements are recorded in `.out-of-scope/`; every AI-posted comment starts with "> *This was generated by AI during triage.*"; external PRs optional (off by default) — [triage/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/triage/SKILL.md)
- "Triage is only for issues **you didn't create**" ; `/to-tickets` output is already agent-ready — [ask-matt](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md)

Wayfinder on-ramp ([wayfinder/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md)):
- One `wayfinder:map` issue (Destination, Notes, Decisions so far, Not yet specified, Out of scope) with child "decision tickets" typed research / prototype / grilling / task, each HITL or AFK; claim by assignment; one ticket per session (research excepted); "Plan, don't do." Then merge into the main flow at `/to-spec`
- Bug path: `/diagnosing-bugs` -> `/retro` -> possibly `/improve-codebase-architecture`; the latter is recommended "once every few days" — [ask-matt](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md), [README](https://github.com/mattpocock/skills/blob/main/README.md)

Artifacts and storage:
- Specs and tickets: issue tracker (GitHub via `gh`, GitLab via `glab`, local Markdown, or free-form "Other") — [setup SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/SKILL.md)
- Local layout: `.scratch/<feature-slug>/spec.md`, `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, triage state as `Status:` line; wayfinder `map.md` — [local template](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md)
- `GLOSSARY.md` (or `GLOSSARY-MAP.md` + per-context files): "totally devoid of implementation details"; ADRs in `docs/adr/`, offered only if hard to reverse AND surprising without context AND a real trade-off; created lazily — [domain-modeling](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md)
- Prototypes kept on `prototype/<name>` branches; research on `research/<name>` branches — [ask-matt](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md), [wayfinder](https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md)

Setup skill ([setup SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/SKILL.md)):
- "a prompt-driven skill, not a deterministic script"; explore, confirm, write
- Asks: issue tracker, triage labels (keep defaults?), domain-doc layout
- Writes an `## Agent skills` block into `CLAUDE.md` or `AGENTS.md`, plus `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, `docs/agents/triage-labels.md`; creates missing labels on GitHub/GitLab

### Inferences
- Human checkpoints in order: grilling answers and final confirmation; seam confirmation (`to-spec`/`tdd`); ticket breakdown approval; typing each next skill (planning/implementation skills are user-invoked); triage recommendation approval; reading review findings; PR merge; selecting retro suggestions.
- It is a human-dispatched pipeline, not an autonomous loop. Only `implement-spec` (inside one session) and external loops automate dispatch.
- No skill text found that makes CI, lint or browser tests a mandatory gate; verification relies on the project's own tooling.

### Gaps
- The aihero.dev "main flow" page (`/the-main-flow-jnjkc.md`) returned 404; the flow is documented from `ask-matt/SKILL.md` instead.

## 3. Design philosophy and critique of other frameworks

### Takeaway
Small, composable, editable skills instead of a framework that owns the process; grounded in classic software engineering (Pragmatic Programmer, DDD, XP, Ousterhout). The critique of GSD/BMAD/Spec-Kit is brief and not substantiated with a comparison.

### Cited Findings
All quotes from the [README](https://github.com/mattpocock/skills/blob/main/README.md) unless noted:
- "My agent skills that I use every day to do real engineering - not vibe coding."
- "Developing real applications is hard. Approaches like GSD, BMAD, and Spec-Kit try to help by owning the process. But while doing so, they take away your control and make bugs in the process hard to resolve."
- "These skills are designed to be small, easy to adapt, and composable. They work with any model. They're based on decades of engineering experience. Hack around with them. Make them your own. Enjoy."
- Four failure modes and fixes: (1) "The Agent Didn't Do What I Want" -> grilling; (2) "The Agent Is Way Too Verbose" -> shared/ubiquitous language; (3) "The Code Doesn't Work" -> feedback loops (types, browser access, tests), `tdd`, `diagnosing-bugs`; (4) "We Built A Ball Of Mud" -> invest in design daily
- On grilling: "Use them _every_ time you want to make a change."
- On feedback: "Without feedback on how the code it produces actually runs, the agent will be flying blind."
- "Software engineering fundamentals matter more than ever."
- Curation: "This repo is the set of skills I use every day. It is curated" — [SCOPE.md](https://github.com/mattpocock/skills/blob/main/SCOPE.md)
- No new-skill contributions: "if you can compose the behaviour from existing skills, it doesn't get a new skill." — [new-skills.md](https://github.com/mattpocock/skills/blob/main/.out-of-scope/new-skills.md)
- Harness-neutral text: "The skills are harness-neutral text." — [native-question-tool.md](https://github.com/mattpocock/skills/blob/main/.out-of-scope/native-question-tool.md)
- "Skills don't have to be long to be impactful. You just need to choose the right words at the right time." and "Doing really good TDD has been the most consistent way to improve agent outputs." — [5 agent skills I use every day](https://www.aihero.dev/5-agent-skills-i-use-every-day) (page last updated 2026-03-16, so predates renames; quotes extracted by a summarizing fetch tool)
- Strictness is deliberately limited: "No instruction makes an agent comply 100% of the time, and stricter wording restricts the agent's creativity for little gain." — [tdd docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/tdd.md)

### Inferences
- Positioning for the comparison: a toolbox with a recommended route (`ask-matt`) rather than an enforced process; the human is the orchestrator.
- It nevertheless has dependencies between skills (shared `grilling`, `domain-modeling`, setup config), so "composable" does not mean every skill works alone: "Installing `grill-with-docs` alone gets you a skill that does not work." — [grill-with-docs docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/grill-with-docs.md)

### Gaps
- Found no primary source where the author elaborates the BMAD / Spec Kit / GSD critique beyond the README sentences.

## 4. Installation, tools, license, adoption

### Takeaway
MIT-licensed; install either as a managed plugin (Claude Code, Codex, Copilot) or as editable copies via skills.sh. Adoption is very large by stars and install counts.

### Cited Findings
From the [README](https://github.com/mattpocock/skills/blob/main/README.md):
- Claude Code: `claude plugin install mattpocock-skills@claude-plugins-official` (auto-updates)
- Codex: `codex plugin marketplace add mattpocock/skills` then `codex plugin add mattpocock-skills@mattpocock`
- GitHub Copilot (CLI and VS Code): `copilot plugin marketplace add mattpocock/skills`, `copilot plugin install mattpocock-skills@mattpocock`
- Gemini CLI: `gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering` (and `.../productivity`); manual updates
- Others (cursor, opencode, devin, windsurf, amp, pi): `npx skills@latest add mattpocock/skills -a <agent>`; update with `npx skills@latest update`
- "A plugin updates itself. skills.sh copies editable files into your project, and you update them by hand. Pick one per agent, because installing both gives you every skill twice."
- Then run `/setup-matt-pocock-skills` once per repo

Other:
- Listed in Claude Code's official marketplace (2026-08-05); the listing pins a commit sha, so releases reach users when the pin moves — [ADR 0002](https://github.com/mattpocock/skills/blob/main/.agents/adr/0002-ship-as-a-claude-code-plugin.md)
- License: MIT, "Copyright (c) 2026 Matt Pocock" — [LICENSE](https://github.com/mattpocock/skills/blob/main/LICENSE)
- GitHub API on 2026-12-03: 338,454 stars, 28,550 forks, 1,714 watchers, 255 open issues+PRs; repo created 2026-02-03; primary language Shell — [GitHub API](https://api.github.com/repos/mattpocock/skills)
- skills.sh on 2026-12-03: 35.5M total installs across 57 listed skills (includes removed/renamed ones). Top: `grill-me` 1.7M, `grill-with-docs` 1.4M, `improve-codebase-architecture` 1.3M, `tdd` 1.3M; `triage` 1.1M, `to-spec` 882K, `to-tickets` 877K — [skills.sh](https://skills.sh/mattpocock/skills)
- Newsletter: "join ~60,000 other devs" (self-reported) — [README](https://github.com/mattpocock/skills/blob/main/README.md)

### Inferences
- skills.sh counts are per skill install, not unique users; 35.5M must not be presented as a user count.
- For teams: plugin = uniform, read-only, auto-updating; skills.sh = copies committed to the repo, customizable, but manual updates. Given the breaking renames, the choice matters.

### Gaps
- How skills.sh counts installs was not checked.
- No independent evidence (studies, benchmarks) of effectiveness was found or searched for in depth; adoption is not proof of quality.

## 5. Environment, assumptions, limitations (incl. relevance for Angular teams)

### Takeaway
Built for one developer's daily practice: GitHub-first, agent with subagents and shell, a repo with types and tests. The docs themselves are candid about rough edges: manual dispatch and ticket bookkeeping, eager commits, token cost, review reliability.

### Cited Findings
Assumptions:
- "these skills were designed for GitHub." — [setup SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/SKILL.md)
- Only GitHub, GitLab, local Markdown are first-class; Jira, Linear, Azure DevOps are explicitly out of scope ("I use GitHub"); they go through "Other" as prose — [mainstream-issue-trackers-only](https://github.com/mattpocock/skills/blob/main/.out-of-scope/mainstream-issue-trackers-only.md)
- TypeScript background visible in extras (`setup-ts-deep-modules`, `migrate-to-shoehorn`) — [in-progress](https://github.com/mattpocock/skills/blob/main/skills/in-progress/README.md), [misc](https://github.com/mattpocock/skills/blob/main/skills/misc/README.md)
- No TypeScript layout guide for deep modules: "The skill does not ship a good answer." — [improve-codebase-architecture docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/improve-codebase-architecture.md)
- Case-insensitive search of the whole repository checkout found zero mentions of "Angular" (own check at commit `1f8d61c`) — [repo](https://github.com/mattpocock/skills)

Limitations stated in the project's own docs:
- `implement` "commits to the branch you are on. It does not create one, and it does not ask." No PR mode; it does not close tickets, tick acceptance criteria, or act on review findings (the last point conflicts with `SKILL.md` on `main`, which says "Commit any fixes on top") — [implement docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/implement.md)
- Parallel `/implement` sessions in one checkout are "worse than unsupported" — [same](https://github.com/mattpocock/skills/blob/main/docs/engineering/implement.md)
- A non-trivial ticket exceeding 100k tokens "is normal" — [same](https://github.com/mattpocock/skills/blob/main/docs/engineering/implement.md)
- Self-review bias: running `code-review` in a fresh session is a "valid alternative" — [same](https://github.com/mattpocock/skills/blob/main/docs/engineering/implement.md)
- `to-tickets`: "there is no auto-dispatch mode. Dispatch is manual" — [to-tickets docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/to-tickets.md)
- `implement-spec`: no interactive seam agreement; tracker blocked-by counts go stale mid-run ("a known problem") — [implement-spec docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/implement-spec.md)
- Review findings: "Can I trust the findings? Not without checking. Sub-agent output is a hypothesis, not evidence." — [code-review docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/code-review.md)
- Known open bug: review sub-agents can recurse; "One report reached more than 50 agents." — [code-review docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/code-review.md); the author's position is that the harness, not skills, should guard this — [subagent-recursion](https://github.com/mattpocock/skills/blob/main/.out-of-scope/subagent-recursion.md)
- `code-review` name collides with Claude Code's own `/code-review` — [code-review docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/code-review.md)
- `grill-with-docs`: decisions not captured in glossary/ADR stay only in the conversation, "the most serious open complaint"; later steps can soften precise answers — [grill-with-docs docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/grill-with-docs.md)
- `to-spec` user-story template fits architectural work "Less well, and this is a known limitation." — [to-spec docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/to-spec.md)
- `tdd`: agents may not follow it strictly; usually should not write browser/e2e tests first (state that in `CLAUDE.md`); has no view of sibling tickets — [tdd docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/tdd.md)
- `improve-codebase-architecture` "is a survey, not a rescue" — [README](https://github.com/mattpocock/skills/blob/main/README.md)
- `wayfinder` is "the most cognitively demanding flow" — [ask-matt](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md)
- Triage lacks requested states (blocked, deferred, implemented): "None of those has shipped." — [triage docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/triage.md)

### Inferences
- (Angular) The process is framework-agnostic and should apply to Angular, but nothing is Angular-specific: teams need their own `CODING_STANDARDS.md`, glossary, test seams (e.g. component harnesses, services) and pairing with Angular-specific skills.
- (Angular) The "no browser tests first" caveat matters for UI-heavy work: component-level seams are likely better for the red-green loop.
- (Teams) Enterprise Angular teams on Jira/Azure DevOps get only the free-form "Other" tracker path.
- The docs/skill mismatch on `implement` shows docs can lag `main`; `SKILL.md` is the authoritative behaviour.

### Gaps
- Author biography (e.g. Total TypeScript) was not verified from a primary source in this research; only image URLs under a `total-typescript` path in the README hint at it. Mark as unverified.
- aihero.dev v1.1 changelog URL (`/skills/skills-changelog-v1-1-...`) returned 404; v1.1 facts come from the repo CHANGELOG.
- Skills were read, not executed; no behaviour was tested.
- GitHub issues/discussions were not reviewed directly; issue-derived claims are as reported in the project docs.
