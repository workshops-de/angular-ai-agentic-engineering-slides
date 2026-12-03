# BMAD Method (BMad Method): player profile

Researched 2026-12-03. Primary sources only (official docs source, GitHub repo/API, npm API, GitHub issues; Hacker News comments for first-hand reports). Docs pages were read from their Markdown source on `main`; the cited GitHub links render the same content as docs.bmad-method.org.

**Read this first:** BMad v7.0.0, a ground-up rebuild, shipped 2026-11-29, four days before this research (7.1.0 followed 2026-11-30). Most third-party tutorials, blog posts, videos and nearly all community criticism describe v6 or earlier. Skill names such as `bmad-create-story`, `bmad-dev-story`, `bmad-help`, `bmad-quick-dev`, `bmad-prd` and the Scrum Master agent are gone.

## What is it, who maintains it, current major version, license, adoption signals?

### Takeaway
BMad Method is a free, MIT-licensed set of Agent Skills (personas plus workflows) for AI-driven agile development, owned by BMad Code, LLC; current version is 7.1.0. Adoption is large for this category: about 56k GitHub stars and about 117k npm downloads in the last month.

### Cited Findings
- Tagline: "Agile Ai Driven Development: turn an idea or change request into working software without giving up the thinking." Positioned as "Not heavy ceremony, and not a loose bag of prompts" — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)
- v6.0.0 expanded the name as "Breakthrough Method of Agile AI Driven Development" and advertised "scale-adaptive intelligence that adjusts from bug fixes to enterprise systems" — [v6.0.0 README](https://github.com/bmad-code-org/BMAD-METHOD/blob/v6.0.0/README.md)
- License MIT, copyright 2025 BMad Code, LLC. "BMad", "BMAD-METHOD", "BMad Method" are trademarks NOT covered by MIT; forks must use another name — [LICENSE](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/LICENSE), [TRADEMARK.md](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/TRADEMARK.md)
- "100% free and MIT-licensed, with no paywalled workflows, paid skill packs, or gated community"; funding via donations and corporate sponsorship — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)
- Top contributors by commit count: `bmadcode` (1222; GitHub profile name "Brian"), `alexeyv` (724) — [contributors API](https://api.github.com/repos/bmad-code-org/BMAD-METHOD/contributors), [profile](https://github.com/bmadcode). npm package author: "Brian" / "BMad" — [npm registry](https://registry.npmjs.org/bmad-method)
- Releases: v7.0.0 (2026-11-29), v7.0.1 (2026-11-30), v7.1.0 (2026-11-30); v6.12.4 (2026-10-14) — [releases API](https://api.github.com/repos/bmad-code-org/BMAD-METHOD/releases). npm `latest` = 7.1.0 — [npm registry](https://registry.npmjs.org/bmad-method)
- v6.0.0 was published 2026-02-17 — [release](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v6.0.0). So two major versions within about ten months.
- v6.12 continues on the `V6.12` branch, frozen except bug fixes (`npx bmad-method@6 install`) — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)
- Adoption (2026-12-03): 56,125 stars, 6,229 forks; repo created 2025-04-13 — [repo API](https://api.github.com/repos/bmad-code-org/BMAD-METHOD)
- npm downloads: 117,252 (2026-11-03 to 2026-12-02); 34,504 in the week 2026-11-26 to 12-02 — [npm downloads API](https://api.npmjs.org/downloads/point/last-month/bmad-method)
- Community channels: Discord, YouTube (@BMadCode), GitHub Discussions — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)

### Inferences
- npm downloads undercount or distort real use in v7, since installation is also possible via `npx skills add` and plugin marketplaces. The recent week may be inflated by the v7 launch.
- Very low open issue count (13 incl. PRs) relative to 56k stars suggests aggressive triage, not necessarily absence of problems.

### Gaps
- Maintainer's full name (commonly given as Brian Madison) was not confirmed in any fetched primary source; mark as unverified if used.
- No official figures on company or team adoption.

## Phases, tracks/scale levels, personas, skills, artifacts, human checkpoints, verification, implementation loop

### Takeaway
v7 has four non-mandatory stages (Clarify, Plan, Build and verify, Learn and adjust) and sizes work as Story, Epic, Initiative, optional Program, replacing the older phase/track model. The implementation loop is one `bmad-build` run per story (investigate, plan, human approval, implement in clean subagent, subagent review and triage, local commit, status `built`); only a human marks `done`.

### Cited Findings

**Stages** — [How BMad Works](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/how-bmad-works.md)

| Stage | Question | Ends with | Skills/agents |
|---|---|---|---|
| Clarify | Why build it, is it worth it? | Clear intent: what must be true, must not change, out of scope | Mary, `bmad-brainstorming`, `bmad-deep-recon`, `bmad-ingest`, `bmad-forge-idea` |
| Plan | What exactly, how, in what order? | Requirements in ticket, shared UX/tech decisions, ready stories | John, Sofia, Sally, Winston |
| Build and verify | Does it work as intended? | Reviewed, tested, committed code a person marked done | Amelia, `bmad-build`, `bmad-build-auto`, `bmad-code-review`, `bmad-walkthrough`, `bmad-qa-generate-e2e-tests` |
| Learn and adjust | What should change? | Epic reviewed with verdict and closed | `bmad-retrospective`, then Sofia |

- Stages "describe the kind of help a skill gives, rather than a mandatory checklist" — same source.

**Routes / scale** — [How BMad Works](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/how-bmad-works.md)
- Trivial edit (typo, rename): no BMad skill. One self-contained change or small new app: `bmad-build`. Multiple connected parts: Sofia writes initiative/epic. Further routes: build from a conversation, prototype to product, feature several people must agree on, program inside an organization, existing codebase without written decisions, vague idea.
- Levels: Story (one behaviour verifiable end to end), Epic (a few stories), Initiative (several epics), Program (optional). Scope and coupling decide count of stories/epics; stakes decide how much planning and sign-off — same source.
- "Every size builds the same way: one build per story" — same source.
- A build session targets about 500 changed lines excluding tests, in a handful of files, in a fresh chat — same source.
- Stories are deliberately large; an epic often holds one to three. Tiny layer-by-layer tickets are rejected as a workaround for human coordination that exhausts the reviewer with fragmented diffs — [Why BMad Works This Way](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/why-bmad-works-this-way.md), [Plan an Epic's Stories](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/plan/plan-an-epics-stories.md)

**Historical model (what most material online still shows)**
- v6.0.0 had three tracks: Quick Flow (bug fixes, 1-15 stories, tech-spec only), BMad Method (10-50+ stories, PRD + Architecture + UX), Enterprise (30+ stories, PRD + Architecture + Security + DevOps) — [v6.0.0 getting started](https://github.com/bmad-code-org/BMAD-METHOD/blob/v6.0.0/docs/tutorials/getting-started.md)
- v6.0.0 had four phases (Analysis optional, Planning, Solutioning, Implementation) with the cycle `sprint-planning`, `create-story`, `dev-story`, `code-review`, `retrospective` — [v6.0.0 workflow map](https://github.com/bmad-code-org/BMAD-METHOD/blob/v6.0.0/docs/reference/workflow-map.md)
- v6.11.0 (2026-08-10) made the Phase 4 chain `bmad-sprint-planning → bmad-build → bmad-code-review` and deprecated create-story/dev-story — [CHANGELOG](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/CHANGELOG.md)

**Agent personas (v7)** — [Skills and Agents reference](https://docs.bmad-method.org/reference/skills-and-agents/)
- `bmad`: front door ("Chief of Staff"): help, routing, setup, updates
- Mary, Business Analyst `bmad-agent-analyst`
- John, Product Manager `bmad-agent-pm`
- Sofia, Product Owner `bmad-agent-po` (tickets, slicing, readiness, tracker sync)
- Sally, UX Designer `bmad-agent-ux-designer`
- Winston, System Architect `bmad-agent-architect`
- Amelia, Developer `bmad-agent-dev`
- Module agents: Nadia `bmad-founder-agent-advisor` (Founder), Clio `bmad-creative-agent-director` (Creative), Smithy `bmad-toolsmith` (Toolsmith); Murat is the Test Architect agent (TEA) — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)

**Skills (exact v7 names)** — [Skills and Agents reference](https://docs.bmad-method.org/reference/skills-and-agents/)
- Core tools: `bmad-advanced-elicitation`, `bmad-review`, `bmad-customize`, `bmad-brainstorming`, `bmad-deep-recon`, `bmad-forge-idea`, `bmad-facilitate`, `bmad-party-mode`, `bmad-shard-pro`, `bmad-ingest`
- Method workflows: `bmad-project-context`, `bmad-build`, `bmad-build-auto`, `bmad-code-review`, `bmad-walkthrough`, `bmad-qa-generate-e2e-tests`, `bmad-retrospective`
- Toolsmith: `bmad-toolsmith`, `bmad-eval`
- Renames in 7.0.0: `bmad-help`→`bmad`, `bmad-quick-dev`→`bmad-build`, `bmad-dev-auto`→`bmad-build-auto`, `bmad-checkpoint-preview`→`bmad-walkthrough`, `bmad-ticket`→`bmad-agent-po`, `bmad-eval-runner`→`bmad-eval` — [releases](https://github.com/bmad-code-org/BMAD-METHOD/releases)
- Removed: `bmad-spec`, `bmad-sprint-planning`, `bmad-create-epics-and-stories`, `bmad-correct-course`, `bmad-sprint-status`, `bmad-prd`, `bmad-product-brief`, `bmad-architecture`, `bmad-ux`, `bmad-create-story`, `bmad-dev-story`, agents `bmad-agent-sm`, `bmad-agent-qa`, `bmad-agent-quick-flow-solo-dev`, `bmad-agent-tech-writer`, among others — [retired.toml](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmod-method/retired.toml), [releases](https://github.com/bmad-code-org/BMAD-METHOD/releases)
- Document workflows were absorbed into the agents, running through the shared `bmad-facilitate` engine; every document is optional — [releases](https://github.com/bmad-code-org/BMAD-METHOD/releases), [Why](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/why-bmad-works-this-way.md)

**Artifacts**
- Output root `_bmad-output/`: initiative spec `initiative-<slug>.md`, optional `prd-*/`, `ux-*/` (`DESIGN.md`, `EXPERIENCE.md`, mockups), architecture folder, and a `tickets/` tree — [How BMad Works](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/how-bmad-works.md), [Set Up the Ticket Tree](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/plan/set-up-the-ticket-tree.md)
- Per epic: `epic-<slug>.md`, `tickets/tickets.toml` (ordered stories, IDs, verification, requirement coverage, prerequisites), `story-<slug>.md` (Given/When/Then acceptance criteria), `story-<slug>-plan.md` (build plan and live status) — [Plan an Epic's Stories](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/plan/plan-an-epics-stories.md), [Ticket Tree](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/reference/ticket-tree.md)
- Also `deferred-work.md`, `epic-<slug>-retrospective.md`, optional ADRs, `AGENTS.md` block — [Build a Change](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/build-a-change.md), [Finish an Epic](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/learn/finish-an-epic.md)
- "The ticket is the spec": single source of truth per level; later sessions need not re-read raw transcripts — [How BMad Works](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/how-bmad-works.md)
- `epics.md`, `sprint-status.yaml`, `stories.yaml` replaced by the `tickets/` tree in v7; `bmad migrate method` migrates — [releases](https://github.com/bmad-code-org/BMAD-METHOD/releases)
- Optional trackers: GitHub Issues, Jira, Linear, Notion, Trello; Markdown files stay the working source; no automatic webhooks; integrations "still maturing" — [Set Up the Ticket Tree](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/plan/set-up-the-ticket-tree.md)

**Implementation loop**
- Story creation: Sofia runs "epic inception" just in time for the next epic only; later epics stay thin. Check agents verify requirement coverage, no dependency cycles, no missing prerequisites; human approves the breakdown; Sofia then writes full story files by default — [Plan an Epic's Stories](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/plan/plan-an-epics-stories.md)
- `/bmad-build <ref | sentence | issue URL | spec path>`: (1) resolve target, require clean git tree and sensible branch; (2) investigate silently with subagents, score risk low/medium/high; (3) route: one-shot (≤100 lines, up to 5 simple files; no separate plan gate) or full plan; (4) Checkpoint 1: "Approve and continue", "Approve and stop" (saves `ready-for-dev` for a fresh chat), or "Review plan"; (5) implement, run tests, independent review subagents; (6) local conventional commit, status `built`. Never pushes without permission — [Build a Change](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/build-a-change.md)
- On the full route implementation runs in a clean subagent that reads only the plan and linked UX/architecture files — same source; the handoff is configurable and may use another model or external tool — [customize.toml](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-build/customize.toml)
- Statuses: `draft` → `ready-for-dev` → `in-progress` → `in-review` → `built` (then human `done`; also `blocked`, `dropped`) — [Build and Verify](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/build-and-verify.md)
- Review triage categories: `intent_gap` (loop back to human), `bad_plan` (revert code, amend plan, re-derive), `patch` (auto-fix), `defer` (pre-existing). Loopbacks are capped: above 5 iterations it halts and escalates — [step-04-review.md](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-build/step-04-review.md)
- Review depth: `quick` (single context-free reviewer; default in `bmad-build` and `bmad-build-auto`) vs `thorough` (four parallel lenses: Blind Hunter, Edge Case Hunter, Verification Gap Reviewer, Intent Alignment Auditor; default in `bmad-code-review`). Custom lenses (security, accessibility) and per-lens models possible — [Review a Change](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/review-a-change.md)
- `bmad-code-review` works on PR URL, commit, branch, file or uncommitted changes; verifies each finding at the location; never changes ticket status; can run non-interactive in CI, optionally `no-code` (read-only) — same source
- Docs advice: a third review pass still finding serious problems means the problem is upstream (design/requirements) — same source
- `bmad-walkthrough` guides human review of a commit/PR/file block by block — [Build and Verify](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/build-and-verify.md)
- `bmad-retrospective`: evidence-based epic review over commits, diffs, plans; whole-epic diff review, spec reconciliation, end-to-end behaviour check; every finding must cite evidence; verdict `accepted` / `accepted-with-open-items` / `rejected` — [Finish an Epic](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/learn/finish-an-epic.md)
- Branching: one branch/PR per epic (most common), per story, or worktrees for parallel epics — [Build and Verify](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/build-and-verify.md)

**Unattended loops** — [Autonomous Development Loops](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/autonomous-development-loops.md)
- `bmad-build-auto` handles exactly one story per run, never picks work itself, requires subagents (else `blocked`) and a clean tree, commits locally, ends `built` or `blocked`.
- Amelia can batch ready stories (one worker per story), skipping `hitl` stories and honouring approval pauses.
- Docs recommend interactive `bmad-build` for the first story of an epic, high-risk changes, and **UI work where you want to steer the visual feel**.
- Ticket fields `plan_checkpoint` / `done_checkpoint` signal an orchestrator to pause; the build skills themselves ignore them — [Ticket Tree](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/reference/ticket-tree.md)
- BMad Loop (separate repo): "deterministic ralph-loop orchestrator", plain Python control loop (no LLM), fresh session per story, separate fresh-context review, runs your `[verify]` commands before committing; supports claude, codex, gemini, copilot, antigravity, opencode; **early open beta**, v7 ticket-tree mode experimental — [bmad-loop README](https://github.com/bmad-code-org/bmad-loop). 203 stars — [API](https://api.github.com/repos/bmad-code-org/bmad-loop)

**Human checkpoints**
- "A build always stops at `built`; only you, or a script or agent session you explicitly direct, mark a story done." — [How BMad Works](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/how-bmad-works.md)
- Five formal sign-offs for organizations: PRFAQ verdict, PRD validation, shared architecture review, story breakdown approval, retrospective verdict — [Plan Inside an Organization](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/plan/plan-inside-an-organization.md)
- Assumptions and open questions are flagged in documents for review "because the next session treats written decisions as settled" — [How BMad Works](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/how-bmad-works.md)

### Inferences
- For comparison with other processes: BMad v7 is spec/ticket-driven with an inner per-story agent loop (plan, implement, review, repair, max 5) and an outer per-epic feedback loop (retrospective, replan). The outer unattended loop lives in Amelia or the separate bmad-loop tool.
- Deterministic verification (tests, lint, build) depends on what the project already provides; the main built-in quality gate is LLM review. bmad-loop adds hard `[verify]` commands.
- Test-first is not the core flow; deeper test strategy is delegated to TEA.

### Gaps
- Exact content of Amelia's, `bmad-walkthrough`'s and `bmad-qa-generate-e2e-tests`' step files was not inspected.
- No Angular-specific support or guidance was found.

## Installation, supported tools, modules, organisational customisation

### Takeaway
Install with `npx bmad-method` (or Skills CLI, or plugin marketplaces), then run `bmad setup` in the coding tool; needs Node 22+, uv and Git. Organisations customise through committed TOML and template overrides in `_bmad/custom/`, written via `bmad-customize`, and can build own modules with Toolsmith.

### Cited Findings
- Prerequisites: coding tool with skills support, [uv](https://docs.astral.sh/uv/), Node.js 22+, npm, Git — [Install BMad](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/install-bmad.md)
- Commands: `npx bmad-method` (interactive); `npx bmad-method install -m method -t claude-code -y` (headless); `npx skills add bmad-code-org/BMAD-METHOD/skills/core-tools --skill '*'` and `.../skills/method`; then `/bmad setup`, `/bmad status`, `npx bmad-method update`. Release pinning via `#<tag>` — same source
- Plugin marketplaces: Claude Code (`/plugin marketplace add bmad-code-org/bmad-plugins`), OpenAI Codex, GitHub Copilot CLI, Qwen Code, Cursor, Antigravity — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)
- Skill locations: `.claude/skills/` (Claude Code); `.agents/skills/` (Cursor, Windsurf, Codex, Auggie, Amp, most others); `.cline/skills/`; `.bob/skills/` (IBM Bob); `.agent/skills/` (Antigravity) — [reference source](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/reference/skills-and-agents.md)
- Modules: Core Tools (required), BMad Method, Toolsmith (replaces BMad Builder), Founder, Creative (replaces Creative Intelligence Suite), Test Architect (TEA), BMad Loop, Game Dev Studio (still v6.12) — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)
- TEA: risk-based test planning (P0-P3), framework/CI setup, acceptance tests, test review, traceability, PASS/CONCERNS/FAIL release decisions; TEA 4.x requires v7 — [TEA README](https://github.com/bmad-code-org/bmad-method-test-architecture-enterprise)
- Security scan note: the Skills CLI shows some BMad skills as Med/High risk because they run Python via `uv run`, customizations can add activation steps, and skills read third-party text (prompt-injection risk). "Skills run with your coding tool's permissions, so add only customizations you trust." — [Install BMad](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/install-bmad.md)
- Customisation: never edit installed skills. Team files `_bmad/custom/<skill>.toml` (committed), personal `<skill>.user.toml` (gitignored); cross-skill `rules.toml`; facilitation template extensions in `_bmad/custom/facilitate-templates/`; config in `_bmad/custom/config.toml` — [Customize BMad](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/customize/customize-bmad.md)
- Configurable: persistent facts, activation hooks, agent menus, review depth and lenses, `implementation_handoff`, route (`auto`/`oneshot`/`full`), `on_complete`, document templates, party-mode casts — same source, [bmad-build customize.toml](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-build/customize.toml)
- Team recipes: standardise MCP tools on Amelia (docs example: context7, Linear), enforce document conventions, publish to Confluence/Jira via MCP, brand/design system, review boards, knowledge sources; central knowledge sources/destinations are only partly integrated ("will soon be") — [Adopt BMad Across a Team](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/customize/adopt-bmad-across-a-team.md)
- Monorepo/polyrepo/worktree topologies documented (shared `_bmad/` at workspace root) — same source
- Toolsmith (`bmad-toolsmith`, `bmad-eval`) builds, converts, reviews, packages and benchmarks own skills/modules; shareable from any Git repo — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)
- v7 configuration moved from YAML to layered TOML; keys like `user_name`, `communication_language` are no longer read — [releases](https://github.com/bmad-code-org/BMAD-METHOD/releases)

### Inferences
- An Angular team could encode Angular conventions (signals, standalone, testing commands) via `AGENTS.md` (via `bmad-project-context`), Amelia's persistent facts, and a custom review lens (e.g. accessibility). This is an application of the generic mechanisms, not a documented Angular recipe.
- BMad composes with other skills (README names `grill-me`), so Angular agent skills can sit alongside it.

### Gaps
- Installation was not executed (per instructions); behaviour is as documented.
- Web bundles (Gemini Gems / Custom GPTs) are described in the v6.12 README but absent from the v7 README; their v7 status is unknown — [v6.12 README](https://github.com/bmad-code-org/BMAD-METHOD/blob/V6.12/README.md)

## Philosophy and environment, overhead, greenfield vs brownfield, limitations and criticism

### Takeaway
BMad comes from agile product development translated to agents: explicit human decisions, durable written context, fresh sessions per unit of work. Its recurring criticism (mostly of v6 and earlier) is token cost, ceremony and document volume; v7 responds with leaner routes and `quick` review defaults, but is too new to have independent evidence.

### Cited Findings

**Philosophy**
- "Coding assistants are effective at implementation, but they often turn unstated assumptions into code. BMad Method keeps you in control..." — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)
- v6 rationale: builds context progressively; concepts "come from agile methodologies" — [v6.0.0 workflow map](https://github.com/bmad-code-org/BMAD-METHOD/blob/v6.0.0/docs/reference/workflow-map.md)
- Right-size planning; every skill works independently; review depth follows stakes; unattended runs refuse to invent work — [Why BMad Works This Way](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/why-bmad-works-this-way.md)
- "Human attention is the tightest bottleneck in AI-assisted software development." — [Build a Change](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/build-a-change.md)
- "Ten seconds of your attention costs more than ten minutes of model compute" — [Review a Change](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/review-a-change.md)
- Enterprise fit: designed to keep existing Confluence/Notion, Jira/Linear and review meetings; planning files serve as audit trail in regulated settings — [Plan Inside an Organization](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/plan/plan-inside-an-organization.md)

**Greenfield vs brownfield**
- Claimed to cover both: "from a weekend prototype and a system with years of history" — [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)
- Brownfield: no upfront documentation pass; go straight to `bmad-build` for small changes; keep original planning docs archived because agents read source code better and prose goes stale; optional small verified `AGENTS.md` block; Winston can run an agent-readiness assessment; Build follows existing patterns by default — [Start in an Existing Codebase](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/existing-codebases/start-in-an-existing-codebase.md)
- "Too much planning produces documents nobody reads." — same source
- `AGENTS.md` block deliberately excludes repo overviews, directory trees, tech-stack summaries and framework defaults; bloated instruction files raise token use and dilute attention — [Theory of Project Context](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/existing-codebases/theory-of-project-context.md)

**Overhead (maintainer statements)**
- Thorough review "is slower and uses more tokens"; "Exhaustive on purpose". Slow reviews also come from bloated rules/huge files, or tools without parallel subagents (reviews get "slower and weaker") — [Review a Change](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/review-a-change.md)
- Docs admit plan mode "can feel faster for the first ten minutes" than `bmad-build`; skip it for throwaway work — [Build a Change](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/build-a-change.md)

**Issues (token and ceremony)**
- #1235 (Jan 2026, v6 alpha): `create-story` used 80k-100k tokens per analysis step with a ~1400-line PRD and ~4800-line architecture doc; maintainers addressed it for 6.1 — [#1235](https://github.com/bmad-code-org/BMAD-METHOD/issues/1235)
- #1188 (Dec 2025, v6 alpha): user got through "only 2 or 3 stories" before hitting usage limits; separate-context validation loops — [#1188](https://github.com/bmad-code-org/BMAD-METHOD/issues/1188). A collaborator replied that separate-context review is intentional to avoid self-bias.
- #511 (Aug 2025, v4): "big tokens cost" from re-reading files in each new window — [#511](https://github.com/bmad-code-org/BMAD-METHOD/issues/511)
- #2760 (Aug 2026, 6.11): `bmad-build` and `bmad-code-review` duplicated three identical review layers; closed 2026-11-27 as fixed in v7 (`quick` default) — [#2760](https://github.com/bmad-code-org/BMAD-METHOD/issues/2760)
- #2987 (Sep 2026, 6.11): sub-agents recursively re-delegating the same work. A contributor measured 16 of 487 `bmad-build-auto` builder runs (~3%, heuristic) re-delegating, up to depth 5. Fix merged to `dev` per maintainer on 2026-11-28 — [#2987](https://github.com/bmad-code-org/BMAD-METHOD/issues/2987); the current handoff text forbids re-delegation — [customize.toml](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-build/customize.toml)

**Open limitations at research time**
- #2999: when review finds the plan was wrong (`bad_plan`), the run amends the plan and re-derives code without asking; request for an opt-in halt is open — [#2999](https://github.com/bmad-code-org/BMAD-METHOD/issues/2999)
- #3075: plan files could claim things the diff did not do (unticked tasks fixed on `dev`; verification of "not edited" claims still open) — [#3075](https://github.com/bmad-code-org/BMAD-METHOD/issues/3075)
- #3001: request to surface active customizations and require approval for writes to `_bmad/custom/` — [#3001](https://github.com/bmad-code-org/BMAD-METHOD/issues/3001)
- #3114: rendered skills cannot render offline — [#3114](https://github.com/bmad-code-org/BMAD-METHOD/issues/3114)
- #2958: reconciling the ticket tree with an external tracker — [#2958](https://github.com/bmad-code-org/BMAD-METHOD/issues/2958)
- #3143: v6→v7 migration collision bug — [#3143](https://github.com/bmad-code-org/BMAD-METHOD/issues/3143); a field report on a 6-month v6 project (554 implementation artifacts) noted ~135 reassigned orphan entries to review manually — [#3018](https://github.com/bmad-code-org/BMAD-METHOD/issues/3018)
- v7 release slipped from an Oct 16 estimate to late November — [#3269](https://github.com/bmad-code-org/BMAD-METHOD/issues/3269)

**First-hand reports (Hacker News comments; anecdotal, versions unstated, all pre-v7)**
- Negative: BMAD training was "awful", "unnecessary ceremony around the specs", many documents filling the context window (2026-05) — [comment](https://news.ycombinator.com/item?id=47994926)
- Negative: "Basically, it's Waterfall for Agents" (2026-03; opinion, depth of use unclear) — [comment](https://news.ycombinator.com/item?id=47253518)
- Negative: generated documentation was exhausting to read before any coding (2025-09; tools including BMAD, user had not finished trying) — [comment](https://news.ycombinator.com/item?id=45237239)
- Mixed: gives a good basis but "is expensive... takes a lot of tokens and the $20 is just not enough", worth it (2026-04) — [comment](https://news.ycombinator.com/item?id=47756473)
- Mixed: gets "90% of the way" to production code, concern about the last 10% as tech debt grows (2026-01) — [comment](https://news.ycombinator.com/item?id=46755727)
- Positive: used to derive a specification from an existing codebase, then load it each session (2026-04) — [comment](https://news.ycombinator.com/item?id=47903635)
- Positive: delivering complex apps; more time refining PRD/epics/stories than code (2026-05) — [comment](https://news.ycombinator.com/item?id=48160430)
- Pain point: every story needed create → develop → test → review → fix → status; 40+ manual commands for an 8-story epic (2026-02) — [comment](https://news.ycombinator.com/item?id=47048578)

### Inferences
- Strengths for a training comparison: explicit approval gates, repo-versioned artifacts, independent-context review, strong team customisation, tool-agnostic.
- Weaknesses: large conceptual surface (6 method personas, ticket altitudes, TOML overrides), high churn (breaking changes in 6.10, 6.11, 6.12 and the 7.0 rebuild), token cost of multi-subagent review, extra runtime dependency (uv/Python) in an otherwise Node-based Angular toolchain.
- Teaching risk: any lesson task using BMad should pin a release tag, and attendees will find mostly outdated v6 material online.

### Gaps
- No official or measured token/cost figures for v7.
- No independent first-hand reports on v7 (released 2026-11-29); GitHub criticism cited above is largely about v6 and earlier or the v7 preview.
- No Angular-specific experience reports found (one web search plus HN and GitHub searches; not exhaustive). Reddit, Discord and YouTube were not searched.
- No controlled study comparing BMad outcomes against other processes was found.
- `docs.bmad-method.org/llms.txt` returns 404 (the changelog says it is no longer published since 6.12.0 — [releases](https://github.com/bmad-code-org/BMAD-METHOD/releases)).
