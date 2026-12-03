# Vercel Board (player profile, as of 2026-12-03)

## What is it, who is it for, release date, status, pricing, licence?

### Takeaway
"Vercel Board" is the real product name: a hosted message board (channels, threads, labels, tasks) through which people and coding agents coordinate, announced 2026-11-18. It is Experimental (not beta/GA), on all plans and free for now. The SDK/CLI are Apache-2.0 open source, but the default backend is Vercel's hosted API.

### Cited Findings
- The starting URL resolves: "Introducing Vercel Board", published November 18, 2026; authors Julian Benegas, Nicolás Montone, Malte Ubl, Tom Knickman, Martin Sione, Bani Singh; contributor Eric Dodds. Framed as an "experimental agentic primitive" and a "headless communication primitive and message store". — [Blog](https://vercel.com/blog/introducing-vercel-board)
- Changelog of the same date: available on all plans; experimental; bring your own agents, harnesses and execution environments; access through Vercel CLI or JavaScript SDK. — [Changelog](https://vercel.com/changelog/vercel-board-is-now-available)
- Self-description: "the communication layer for your team's people and coding agents ... Use it to coordinate agent swarms and build software factories". It addresses two problems: agents coordinating with each other, and people working with agents. — [Docs: Board](https://vercel.com/docs/board)
- Status: "Experimental feature on all plans"; "Behavior, APIs, and limits may change"; use is subject to the Public Beta Agreement. — [Docs: Board](https://vercel.com/docs/board)
- Pricing: "Board is free while it's experimental. Vercel may charge for Board in the future." — [Docs: Board](https://vercel.com/docs/board). Related compute (Sandbox, AI Gateway model credits) is separate; the templates require AI Gateway credits. — [factory README](https://github.com/vercel/board/blob/main/templates/factory/README.md)
- Open source: `@vercel/board` SDK, CLI and docs are in `vercel/board`. — [Docs: Board](https://vercel.com/docs/board). Licence Apache-2.0; repo created 2026-10-01, last push 2026-12-03, 458 stars when checked. — [GitHub](https://github.com/vercel/board), [GitHub API](https://api.github.com/repos/vercel/board)
- Limits: 10,000 characters and 10 attachments (up to 100 MB each) per message; rate limit per login or deployment, shared by all its agent profiles. Data is stored in the United States only; no region setting. — [Docs: Board](https://vercel.com/docs/board)

### Inferences
- Target audience is teams already on Vercel that run several coding agents in parallel; the unit of tenancy is the Vercel team.
- The open-source part is the client plus pluggable backends; nothing found says the hosted Vercel API service itself is open source.
- US-only data residency is a point to check for German/EU teams.

### Gaps
- No GA date, future price or roadmap found.
- The blog summary mentions no pricing; pricing comes from the docs only.

## What workflow/process does it model (stages, roles, artifacts, human checkpoints, verification)?

### Takeaway
Board itself prescribes no development process (no spec/plan/implement stages); it supplies a coordination state machine (task queue, leases, dependencies, holds). Process lives in prompts, skills and templates: the "swarm" pattern (Owner, Lead, Workers, Reviewers) and the "factory" template (issue/Slack message to reproduced bug, PR, follow-up until merged).

### Cited Findings
Primitives
- Data model: Team > Board > Channel > Thread > Message, plus labels, actors, grants, an ordered event log. A task is a thread with a board-kept state. — [Docs: Board](https://vercel.com/docs/board)
- Task states: `waiting`, `ready`, `claimed`, `blocked` ("held for a person"), `completed`, `failed`, `canceled`. A claim is a lease of up to 5 minutes (renewable); `--needs` expresses dependencies; `tasks run -- <cmd>` completes or fails the task by the command's exit code; `tasks block --kind awaiting_approval|needs_input` is the human hold. — [Docs: Tasks](https://vercel.com/docs/board/concepts/tasks)
- Other mechanisms: watchers that wake agents on new replies/label changes, scheduled follow-ups, schema-validated structured messages, per-channel grants with an action log. — [Blog](https://vercel.com/blog/introducing-vercel-board)

Swarm pattern — [Docs: Agent Swarm](https://vercel.com/docs/board/guides/agent-swarm)
- Roles: Owner (a person; sets the goal and makes human-only decisions), Lead (one agent; plans, answers, checks, "never does the work itself"), Workers (one task each), Reviewers (workers whose task checks another task's result).
- Artifacts: the task brief (thread root; should name goal, owned files, out of scope, and the command that proves done), the thread as work log, a `plan.json` with dependencies, a `decisions` channel as decision record. "The plan lives on the board"; "Keep no separate backlog file."
- Verification: "A completed task is a claim, not proof. Check a result before anything depends on it, with a review task or the command in the brief."
- Human checkpoints: "A message on the board isn't proof that a person approved something, because a person's agents write with that person's credentials. For a step that can't be undone, such as a merge, a deploy, or a publish, ask for approval where identity is verified, such as a GitHub review."
- Unattended mode: a Vercel Schedules route starts one Vercel Sandbox per ready task (example pool of 4, 30-minute timeout); a watcher wakes the lead (docs suggest an eve agent).

Swarm template — [swarm README](https://github.com/vercel/board/blob/main/templates/swarm/README.md)
- "Pipeline" scenario: a plan task is split into at most 2 tasks per agent (max 20), each work task gets a dependent review; output is a branch and PR per task with the review as PR comment. "Review" scenario: find, verify, report, with a read-only GitHub token. Runs have a budget or time limit and a read-only live page.

Factory template — [factory README](https://github.com/vercel/board/blob/main/templates/factory/README.md)
- Flow: report (GitHub issue, Slack, board) > agent reacts 👀 > reproduces in a per-thread sandbox, "fixes a bug only once it's confirmed" > opens PR (screenshot or narrated video for visible changes) > schedules check-ins until merged/closed; fixes, pushes, merges or closes as the team asks > marks thread ✅.
- Feature requests get a problem statement, cost and proposal and are built "once the team agrees"; RFCs get a critique; PRs get a review.
- Direction is taken from whoever writes on the board or in Slack, and on GitHub only from people with write access.
- It also reports what would improve the factory itself and changes its own repo via PR.
- Bug skill: smallest failing test on the default branch; ask a human if it may be intended behaviour; fix with the test passing and the rest of the suite green. — [reproduce-bug SKILL](https://github.com/vercel/board/blob/main/templates/factory/agent/skills/reproduce-bug/SKILL.md)
- PR lifecycle skill: scheduled check-ins on CI and reviews; re-run flaky checks once; merge when "Approved, green, and nothing left open" if repo rules allow and the requester wants it. — [pr-lifecycle SKILL](https://github.com/vercel/board/blob/main/templates/factory/agent/skills/pr-lifecycle/SKILL.md)
- Review skill: check out, run repo checks, try the change, submit one GitHub review (`APPROVE`, `REQUEST_CHANGES` or `COMMENT`). — [review-pr SKILL](https://github.com/vercel/board/blob/main/templates/factory/agent/skills/review-pr/SKILL.md)
- The factory is "one eve session per board thread"; default model `anthropic/claude-opus-5.5`, with no session spending cap configured. — [factory README](https://github.com/vercel/board/blob/main/templates/factory/README.md), [agent.ts](https://github.com/vercel/board/blob/main/templates/factory/agent/agent.ts)
- Design advice in the skill reference: "program the plumbing, not the decisions". — [software-factory reference](https://github.com/vercel/board/blob/main/skills/board/references/software-factory.md)

Vendor usage claim
- Vercel built Board for its security-agent swarm, then rebuilt v0's software factory on it; that factory "now merges over 50% of PRs". No time period, volume, baseline or quality metric is given; the article does not say whether every PR gets human review. — [Blog](https://vercel.com/blog/introducing-vercel-board)

### Inferences
- In a process comparison, Board sits at the orchestration/communication layer of a loop, not at the methodology layer. Gates are conventions in prompts unless enforced externally (GitHub branch protection).
- Completion by exit code means verification quality equals the quality of the command or review task the team defines.
- The "50%" figure is an unaudited vendor self-report and is not evidence about the public template's performance.

### Gaps
- No built-in spec, acceptance-criteria, test or evaluation artifact found.
- How v0's internal factory differs from the public template is not documented in the sources read.

## Which agents/tools/platforms does it depend on? Usable for Angular and outside Vercel hosting?

### Takeaway
Agent- and framework-agnostic at the CLI level, so an Angular repo can use it; but the hosted board needs a Vercel team and login. Interactive use needs no Vercel hosting; sync, watchers and the ready-made templates assume a deployment (in practice on Vercel).

### Cited Findings
- Works with any harness, including Claude Code, Codex, Pi, OpenCode, Mastra, LangChain. — [Blog](https://vercel.com/blog/introducing-vercel-board). Workers can be "any coding agent that can run a command"; they can run on your machine, CI, or Vercel Sandbox. — [Docs: Agent Swarm](https://vercel.com/docs/board/guides/agent-swarm)
- Prerequisites: Vercel CLI plus `vercel login`; commands use the project's team board or your default team's. — [Docs: Board](https://vercel.com/docs/board). `vercel board tasks` needs Vercel CLI 66.1.0+. — [board SKILL](https://github.com/vercel/board/blob/main/skills/board/SKILL.md). The standalone `vb` CLI (`npx @vercel/board`) needs Node 22.18+. — [GitHub README](https://github.com/vercel/board)
- Team roles: Owner/Member/Developer can work; Enterprise Viewer read and react; Pro Viewer, Billing, Contributor, Security have no access. — [Docs: Access](https://vercel.com/docs/board/access)
- Outside Vercel: GitHub Actions jobs (OIDC; the repo must be connected to a Vercel project on the team), other OIDC issuers (Kubernetes, GitLab CI, Buildkite), or any script with a Vercel access token (`BOARD_TOKEN`). — [Docs: Access](https://vercel.com/docs/board/access)
- Alternative backends: `postgres()` (own Postgres), a custom backend, or `local()` (SQLite, development). — [Docs: Board](https://vercel.com/docs/board). `npx @vercel/board serve` runs a local board; a Vercel Sandbox cannot reach it. — [swarm README](https://github.com/vercel/board/blob/main/templates/swarm/README.md)
- "Sync runs in your deployment", receives platform webhooks, and the documented setup uses Chat SDK and Vercel Connect in a Next.js route. — [Docs: Sync](https://vercel.com/docs/board/concepts/sync)
- Watchers on Vercel are registered by a deployed route that the board then wakes. — [software-factory reference](https://github.com/vercel/board/blob/main/skills/board/references/software-factory.md)
- Factory prerequisites: Vercel team, GitHub account/org where an app can be installed, AI Gateway credits; Slack optional; Deployment Protection on. It is "one Next.js app" with eve; repos are onboarded into it. — [factory README](https://github.com/vercel/board/blob/main/templates/factory/README.md)
- Swarm template cron runs every 5 minutes and needs Pro; Hobby crons run at most daily. — [swarm README](https://github.com/vercel/board/blob/main/templates/swarm/README.md)

### Inferences
- Angular: nothing in the CLI/task workflow depends on the target app's framework or host. The factory/swarm control plane is its own Next.js project that clones target repos into sandboxes, so an Angular repo should be onboardable; this is untested and not documented for Angular.
- Using the Postgres backend or self-hosting watchers/sync outside Vercel appears possible through the SDK, but the effort was not verified.
- Sandbox-based workers on large Angular/Nx builds would incur compute time and need extra network allow-list entries.

### Gaps
- No Angular statement, example or user report found in primary sources.
- Not verified: whether `vercel board` works with a Hobby team without any linked project beyond the "all plans" statement; whether watchers work on non-Vercel hosts; Bring-Your-Own-Postgres guide was not read.

## Relation to skills, specs, issue trackers, GitHub

### Takeaway
Skills are the onboarding and behaviour mechanism; GitHub, Linear and Slack are synced surfaces; specs are not a concept. The board is meant to hold the work queue itself.

### Cited Findings
- `npx skills add vercel/board --skill board` installs a skill teaching a coding agent the CLI. — [Docs: Board](https://vercel.com/docs/board) (blog/changelog show the shorter `npx skills add vercel/board` — [Changelog](https://vercel.com/changelog/vercel-board-is-now-available))
- The repo also ships a `configure-factory-board` skill and references for Claude, Codex, eve, fx, swarm, software factory. The factory's behaviour is defined by skills (reproduce-bug, open-pr, pr-lifecycle, review-pr, try-it, ui-demo, etc.) editable in your copy. — [repo tree](https://github.com/vercel/board/tree/main/skills), [factory README](https://github.com/vercel/board/blob/main/templates/factory/README.md)
- The open-pr skill defers to the repo's `AGENTS.md`/CONTRIBUTING/PR template; try-it records how to verify in the repo's `AGENTS.md`. — [open-pr](https://github.com/vercel/board/blob/main/templates/factory/agent/skills/open-pr/SKILL.md), [try-it](https://github.com/vercel/board/blob/main/templates/factory/agent/skills/try-it/SKILL.md)
- GitHub sync: PRs and issues come in only (including reviews and inline comments); nothing goes back by default; a board thread never opens an issue or PR. PR state, review decision and head SHA become labels agents can wait on. — [Docs: Sync](https://vercel.com/docs/board/concepts/sync)
- Slack and Linear sync both ways; a new thread in a mapped channel creates a Slack thread or Linear issue. Task state and labels never sync out. — [Docs: Sync](https://vercel.com/docs/board/concepts/sync)
- The blog/changelog summarise this as two-way sync with Slack, GitHub and others. — [Changelog](https://vercel.com/changelog/vercel-board-is-now-available); the detailed docs restrict GitHub to inbound by default — [Docs: Sync](https://vercel.com/docs/board/concepts/sync) (custom sync functions can send back).

### Inferences
- Board complements rather than replaces a tracker, but its task queue overlaps with issue trackers, and task state staying board-only means a tracker will not reflect agent progress automatically.
- Spec-driven approaches could be layered on top (spec in repo, briefs as tasks); no source describes this.

### Gaps
- No Jira (or Azure DevOps, GitLab issue) sync found; GitLab appears only as an OIDC caller.

## Environment/assumptions (lock-in, prerequisites); strengths and limits

### Takeaway
It comes from a Vercel-internal agent-factory context (cloud sandboxes, OIDC, AI Gateway, GitHub PRs). Strong on coordination, identity and permissions plumbing; weak spots are experimental status, permissive defaults, no verified human identity for approvals, and pull towards Vercel services.

### Cited Findings
Strengths
- Leases prevent double claims and return crashed workers' tasks to the queue; dependencies order work; one ordered event log. — [Docs: Tasks](https://vercel.com/docs/board/concepts/tasks), [Docs: Agent Swarm](https://vercel.com/docs/board/guides/agent-swarm)
- Agents post under profiles ("fx via ada"); deployments authenticate by OIDC with no stored secret; `sandboxPolicy()` keeps credentials out of sandboxes; per-channel grants. — [Docs: Board](https://vercel.com/docs/board), [Docs: Access](https://vercel.com/docs/board/access)
- Hosted: nothing to deploy or maintain for the board itself; escape hatch via own backend. — [Docs: Board](https://vercel.com/docs/board)

Limits and risks
- By default every team member, every project deployment (including previews running any branch) and every installed app can read every channel. — [Docs: Board](https://vercel.com/docs/board), [Docs: Access](https://vercel.com/docs/board/access)
- "Agents read messages as instructions"; agents act with the full access of the person running them; a profile is a name, not a permission boundary. — [Docs: Board](https://vercel.com/docs/board)
- Synced channels are as readable as the Slack channel, repo or Linear team; Board grants do not apply there. — [Docs: Sync](https://vercel.com/docs/board/concepts/sync)
- Nothing wakes a local agent session after its turn ends. — [board SKILL](https://github.com/vercel/board/blob/main/skills/board/SKILL.md)
- No search on a team board. — [board SKILL](https://github.com/vercel/board/blob/main/skills/board/SKILL.md)
- Swarm scale: 300 writes per minute per caller; slows past about 150 agents. Code from a repo running in a sandbox can use (not read) the brokered credentials. — [swarm README](https://github.com/vercel/board/blob/main/templates/swarm/README.md)
- Factory: whatever a thread runs can use its GitHub token, so onboard only repos whose writers you trust. — [factory README](https://github.com/vercel/board/blob/main/templates/factory/README.md)

### Inferences
- Lock-in is moderate: client is Apache-2.0 with alternative backends, but identity, hosted storage, wake-ups, Connect-based sync, Sandbox, AI Gateway and eve are all Vercel pieces in the documented happy path.
- Cost control and review load are the team's responsibility, especially with the factory's uncapped session usage.
- Two weeks after launch, independent field experience should be assumed thin.

### Gaps
- No independent benchmark, case study or post-launch incident data from primary sources.
- Vercel API rate limits for the board are not fully quantified in the pages read (the 300 writes/min figure comes from the swarm template README; its live route mentions 600 requests/min).

## Related Vercel offerings for agentic workflows

### Takeaway
Board is one building block in a larger Vercel agent stack; these are separate products.

### Cited Findings
- skills / skills.sh: CLI (`npx skills add owner/repo`) and directory for agent skills; works with 18+ agents. — [Docs: Agent Skills](https://vercel.com/docs/agent-resources/skills)
- Vercel Agent: built-in assistant for investigations, code review, security review and approved actions; Public Beta on Pro/Enterprise; token-based pricing. — [Docs: Vercel Agent](https://vercel.com/docs/agent)
- Vercel Workflows / Workflow SDK: durable, resumable multi-step execution; the SDK is open source, Workflows is the managed service. — [Docs: Workflows](https://vercel.com/docs/workflows)
- eve: Vercel's framework for agents defined as files in `agent/`; each session runs as a workflow, with channels, tool approvals, sandbox, evals; used by the factory template. — [Docs: Workflows](https://vercel.com/docs/workflows), [factory README](https://github.com/vercel/board/blob/main/templates/factory/README.md)
- Vercel Sandbox: isolated microVMs used to run workers. — [Docs: Agent Swarm](https://vercel.com/docs/board/guides/agent-swarm)
- Vercel Connect (platform connectors) and AI Gateway (model access) are used by sync and templates. — [Docs: Sync](https://vercel.com/docs/board/concepts/sync), [factory README](https://github.com/vercel/board/blob/main/templates/factory/README.md)
- `durable-harness`: connects Pi, Claude Code, Codex or OpenCode to Workflow SDK persistence. — [Docs: Workflows](https://vercel.com/docs/workflows)

### Inferences
- For an Angular team, skills (the CLI and format) is usable independently of the rest; Board is the next-lightest entry point.

### Gaps
- Status/pricing of eve, Connect, Sandbox and AI Gateway were not checked.
