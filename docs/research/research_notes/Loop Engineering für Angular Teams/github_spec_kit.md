# GitHub Spec Kit and spec-driven development

Research date: 2026-12-03. Repository facts were read from a clone of `main` at commit `9a5f6027` (2026-12-03) and from the public GitHub API on the same day. Nothing was installed or executed from the project, so behaviour is described as documented in templates and docs, not as observed at runtime.

## 1. What is it, who maintains it, version, license, adoption

### Takeaway
Spec Kit is GitHub's MIT-licensed toolkit (CLI `specify` plus agent skills and Markdown templates) for running structured processes with coding agents, with Spec-Driven Development (SDD) as the core process. It is very popular (about 153.6k stars) and releases every few days (v1.4.7, 2026-12-02).

### Cited Findings
- Self-description: "an open source toolkit that gives AI coding agents structured processes, reusable templates, and documented outcomes." It now offers three processes: SDD (core), bug fixing and idea assessment (bundled, opt-in extensions), plus "bring your own". — [README](https://github.com/github/spec-kit/blob/main/README.md)
- Core idea of SDD as the project states it: "specifications become executable", directly generating implementations; intent-driven, multi-step refinement, "heavy reliance on advanced AI model capabilities". — [docs/how-to/sdd.md](https://github.com/github/spec-kit/blob/main/docs/how-to/sdd.md)
- Maintained "by GitHub staff and the community"; support is "as time permits" and limited to the listed resources (no product support). — [SUPPORT.md](https://github.com/github/spec-kit/blob/main/SUPPORT.md)
- History: conceived by Den Delimarsky and John Lam; initial commit 2025-08-21; Manfred Riem lead maintainer since 2026-01-22; v1.0.0 on 2026-08-21. The maintainers state 1.0.0 is "now just a number", not a stability promise. — [docs/overview/history.md](https://github.com/github/spec-kit/blob/main/docs/overview/history.md)
- GitHub's launch post (Delimarsky, 2025-09-02) called it "our experiment in making that transition real". — [GitHub Blog](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) (redirected to blog.github.com at fetch time)
- Latest release v1.4.7, published 2026-12-02. The 30 most recent releases span 2026-09-15 to 2026-12-02 (about one every 2.7 days); minor versions: 1.1.0 (10-02), 1.2.0 (10-13), 1.3.0 (11-03), 1.4.0 (11-10). 252 git tags in total. — [Releases](https://github.com/github/spec-kit/releases)
- PyPI package `specify-cli` is at 1.4.7, requires Python >=3.11. — [PyPI](https://pypi.org/project/specify-cli/)
- License MIT. 153,650 stars, 13,807 forks, 746 watchers, 260 open issues+PRs (API field `open_issues_count`), as of 2026-12-03. — [GitHub API](https://api.github.com/repos/github/spec-kit)
- About 640 commits on `main` since 2026-09-03 (own count from the clone). — [Commits](https://github.com/github/spec-kit/commits/main)
- Maintainers' September newsletter: stars grew from about 132,000 to 139,700 that month; community extensions 162 to 176. — [September 2026 newsletter](https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md)
- On 2026-12-03 the community catalog file holds 208 extensions and 44 presets; the integration catalog holds 43 entries. — [extensions catalog](https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json), [presets catalog](https://github.com/github/spec-kit/blob/main/presets/catalog.community.json), [integrations catalog](https://github.com/github/spec-kit/blob/main/integrations/catalog.json)

### Inferences
- Fast release cadence plus the "1.0 is just a number" stance means training material should pin a version and date its command list.

### Gaps
- PyPI download numbers and contributor count today were not retrieved (the history page reports 270+ contributors as of August 2026).
- No primary data on real production or enterprise adoption; stars are not usage.

## 2. Commands, order, artifacts, human checkpoints, verification

### Takeaway
The current core has nine commands: constitution, specify, clarify, plan, checklist, tasks, analyze, implement, converge (clarify, checklist, analyze are optional gates). Human review between steps is mostly a convention; the hard stops are few and are instructions to the model, not enforced by code (except workflow `gate` steps).

### Cited Findings

#### Order
- Full order: `/speckit.constitution -> specify -> clarify -> plan -> checklist -> tasks -> analyze -> implement -> converge`. "Only `/speckit.specify` is strictly required before `/speckit.plan`." — [docs/reference/agentic-sdd.md](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md)
- Documented short path: specify, plan, tasks, implement, converge (constitution once per project). Full path "for production features" adds clarify, checklist, analyze. — [docs/quickstart.md](https://github.com/github/spec-kit/blob/main/docs/quickstart.md)
- Invocation syntax varies by agent: `/speckit.*`, `/speckit-*` (skills mode, Copilot default), `$speckit-*` (Codex, ZCode), `/skill:speckit-*` (Kimi). — [agentic-sdd.md](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md)
- The nine templates in `templates/commands/` match this list. — [templates/commands](https://github.com/github/spec-kit/tree/main/templates/commands)
- `taskstoissues` was removed from core and now lives in the bundled `github` extension. — [CHANGELOG](https://github.com/github/spec-kit/blob/main/CHANGELOG.md), [extensions/github](https://github.com/github/spec-kit/tree/main/extensions/github)
- `/clarify` was formerly `/quizme`. — [agentic-sdd.md](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md)

#### What each command does and produces

| Command | Output / behaviour |
|---|---|
| constitution | `.specify/memory/constitution.md` (project principles) |
| specify | `specs/NNN-short-name/spec.md` (prioritised user stories, requirements, success criteria), `checklists/requirements.md`, `.specify/feature.json` |
| clarify | up to 5 targeted questions, answers written into `spec.md` |
| plan | `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md` |
| checklist | custom requirements-quality checklists ("unit tests for English"), not code tests |
| tasks | `tasks.md`: IDs T001..., `[P]` parallel marker, `[US1]` story label, file paths; phases Setup, Foundational, one per user story, Polish |
| analyze | read-only report on spec/plan/tasks consistency, coverage, constitution alignment |
| implement | code; ticks tasks `[X]` |
| converge | compares code with spec/plan/tasks; appends gap tasks to `tasks.md` or reports "Converged" |

Sources: [agentic-sdd.md](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md), [specify.md](https://github.com/github/spec-kit/blob/main/templates/commands/specify.md), [tasks.md](https://github.com/github/spec-kit/blob/main/templates/commands/tasks.md), [plan-template.md](https://github.com/github/spec-kit/blob/main/templates/plan-template.md)

- Feature directory prefix is sequential `NNN` or timestamp; the active feature comes from `.specify/feature.json`, not from the git branch. — [specify.md](https://github.com/github/spec-kit/blob/main/templates/commands/specify.md), [quickstart.md](https://github.com/github/spec-kit/blob/main/docs/quickstart.md)
- Git init and feature branches are handled by the opt-in `git` extension, not installed by default. — [existing-projects.md](https://github.com/github/spec-kit/blob/main/docs/how-to/existing-projects.md)

#### Human checkpoints and verification
- Documented convention: run skills "one at a time, reviewing each result before continuing". — [README](https://github.com/github/spec-kit/blob/main/README.md)
- `specify` allows at most 3 `[NEEDS CLARIFICATION]` markers, asks the user about them, and otherwise makes "informed guesses". — [specify.md](https://github.com/github/spec-kit/blob/main/templates/commands/specify.md)
- Plan template has a "Constitution Check" with "GATE: Must pass before Phase 0 research. Re-check after Phase 1 design." — [plan-template.md](https://github.com/github/spec-kit/blob/main/templates/plan-template.md)
- Custom checklists are reviewer-owned; the generating command must not mark items `[x]`. — [checklist.md](https://github.com/github/spec-kit/blob/main/templates/commands/checklist.md)
- `implement` STOPs and asks yes/no if any checklist item is unchecked; the user may proceed anyway. — [implement.md](https://github.com/github/spec-kit/blob/main/templates/commands/implement.md)
- `implement` instructs: complete phase by phase, follow TDD, halt on failed non-parallel task, validate that tests pass and coverage meets requirements. — [implement.md](https://github.com/github/spec-kit/blob/main/templates/commands/implement.md)
- But: "**Tests are OPTIONAL**: Only generate test tasks if explicitly requested in the feature specification or if user requests TDD approach." — [tasks.md](https://github.com/github/spec-kit/blob/main/templates/commands/tasks.md)
- `analyze` is "STRICTLY READ-ONLY"; remediation needs explicit approval. — [analyze.md](https://github.com/github/spec-kit/blob/main/templates/commands/analyze.md)
- `converge` is append-only, classifies gaps as `missing`, `partial`, `contradicts`, `unrequested`, treats "completion claims" as not being evidence, and treats constitution MUST violations as highest severity. It is an agent assessment of the current code, not a diff and not a test run. Loop: implement, converge, until "Converged". — [converge.md](https://github.com/github/spec-kit/blob/main/templates/commands/converge.md), [agentic-sdd.md](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md)
- The bundled "Full SDD Cycle" workflow runs specify, review-spec gate, plan, review-plan gate, tasks, implement (approve/reject, abort on reject). It has no gate after tasks and does not include clarify, analyze or converge. — [workflows/speckit/workflow.yml](https://github.com/github/spec-kit/blob/main/workflows/speckit/workflow.yml)
- Bug process: `bug-assess`, `bug-fix`, `bug-test`; reports in `.specify/bugs/<slug>/`; verdict `verified`, `partial` or `failed`. Assessment process: intake, research, define, shape, decide; `.specify/assessments/<slug>/`; decision `go`, `needs-clarification` or `kill`. — [README](https://github.com/github/spec-kit/blob/main/README.md)

#### Spec lifecycle after delivery
- Spec Kit "does not force one artifact maintenance strategy". Four documented models: flow-back, flow-forward, living spec, constitution-only; none is default. Spec Kit's own repository gitignores `specs/` and tracks only the constitution. — [persisting-specs.md](https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md)
- "Core has no dedicated command that automatically reconciles differences among `spec.md`, `plan.md`, and `tasks.md`." — [evolving-specs.md](https://github.com/github/spec-kit/blob/main/docs/how-to/evolving-specs.md)

### Inferences
- Verification is largely LLM-checks-LLM (analyze, converge, checklists). Deterministic verification (Angular build, unit, e2e, lint) has to be demanded in constitution/spec/tasks or added through hooks, extensions or CI.
- In loop-engineering terms, implement/converge is the one explicit closed loop; it is manually triggered in the core docs.
- Doc inconsistency: [agentic-sdd.md](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md) still says constitution "keeps dependent templates in sync", while [upgrade.md](https://github.com/github/spec-kit/blob/main/docs/upgrade.md) and [constitution.md](https://github.com/github/spec-kit/blob/main/templates/commands/constitution.md) say it no longer edits templates. Trust the latter two.

### Gaps
- No runtime test of how reliably agents obey the STOP/gate instructions.

## 3. Installation, supported agents, customisation for organisations

### Takeaway
Install with `uv tool install specify-cli`, then `specify init --integration <key>`; about 40+ agents are supported. Organisations customise through presets, extensions, workflows, bundles, project overrides and private catalogs.

### Cited Findings
- Prerequisites: Python 3.11+, uv (or pipx), a supported agent; Linux, macOS, Windows; git optional. — [installation.md](https://github.com/github/spec-kit/blob/main/docs/installation.md)
- Quick start: `uv tool install specify-cli`, `specify init my-project --integration copilot`. — [README](https://github.com/github/spec-kit/blob/main/README.md)
- Only two official distribution channels: the github/spec-kit repository (pinned tag, recommended) and the `specify-cli` PyPI package. — [installation.md](https://github.com/github/spec-kit/blob/main/docs/installation.md)
- Existing repo: `specify init --here --force --integration <key>`; commit first, because `--force` may overwrite conflicting managed paths. Adds `.specify/` and agent command/skill files. — [existing-projects.md](https://github.com/github/spec-kit/blob/main/docs/how-to/existing-projects.md)
- Script variants Bash, PowerShell, Python. Non-interactive init defaults to Copilot. — [quickstart.md](https://github.com/github/spec-kit/blob/main/docs/quickstart.md), [core.md](https://github.com/github/spec-kit/blob/main/docs/overview/core.md)
- The old `--ai` flags were removed in 0.10.0; use `--integration`. — [CHANGELOG](https://github.com/github/spec-kit/blob/main/CHANGELOG.md)
- Integrations include Claude Code, GitHub Copilot, Codex CLI, Cursor, Gemini CLI, Kiro CLI, opencode, Junie, Cline, Kilo Code, Qwen Code, Zed, Goose and others, plus `generic` and `none`. Mixed-agent teams can commit an agent-neutral (`none`) baseline. — [integrations index](https://github.com/github/spec-kit/blob/main/docs/integrations/index.md)
- Extensions add capabilities; presets change how existing ones work (templates, commands, scripts), e.g. to enforce organisational or regulatory standards. Resolution precedence: `.specify/templates/overrides/`, then presets, then extensions, then core. — [presets overview](https://github.com/github/spec-kit/blob/main/docs/presets/overview.md)
- Further mechanisms: extension hooks (before/after commands), runtime events, workflows with gates and overlays, custom workflow steps, bundles for a role or team, private catalogs, authentication, air-gapped installation. — [README capabilities](https://github.com/github/spec-kit/blob/main/README.md), [air-gapped](https://github.com/github/spec-kit/blob/main/docs/install/air-gapped.md)
- Bundled `lean` preset: "Minimal core workflow commands - just the prompt, just the artifact" (constitution, specify, plan, tasks, implement). — [presets/lean](https://github.com/github/spec-kit/blob/main/presets/lean/preset.yml)
- Trust warning: community catalog entries are not reviewed, audited or endorsed; catalog priority is not a fail-closed security control. — [catalogs.md](https://github.com/github/spec-kit/blob/main/docs/overview/catalogs.md)
- Monorepos: each directory with `.specify/` is its own project (own constitution, specs, numbering); the nearest `.specify/` wins; `SPECIFY_INIT_DIR` targets a member from the root. — [monorepo.md](https://github.com/github/spec-kit/blob/main/docs/how-to/monorepo.md)
- Upgrades: `specify integration upgrade` does not update the constitution; customised files in `.specify/scripts/` or `.specify/templates/` should be committed or backed up first. — [upgrade.md](https://github.com/github/spec-kit/blob/main/docs/upgrade.md)
- Experimental read-only local MCP server since October 2026. — [history.md](https://github.com/github/spec-kit/blob/main/docs/overview/history.md)
- Microsoft for Developers published an enterprise customisation article (Apoorv Gupta, 2026-10-07; title and topic verified, body not read). — [article](https://developer.microsoft.com/blog/from-spec-first-to-enterprise-ready-extending-github-spec-kit/)

### Inferences
- For Angular/Nx teams, natural customisation points are the constitution (signals, standalone, testing, a11y rules), a preset that makes tests mandatory in `tasks`, and hooks running `nx affected`. This is a design suggestion, not documented Angular support.
- Nx workspaces need a decision: one `.specify/` at the root or one per app.
- A keyword search of the community extension and preset catalogs (id and description) found no entry mentioning "angular"; it did find brownfield and Jira entries.

### Gaps
- No official Angular-specific guidance, preset or walkthrough found.
- The `specify init` output tree was taken from docs/templates, not generated.

## 4. Greenfield vs brownfield, limitations, criticism

### Takeaway
Officially it targets greenfield, parallel exploration and brownfield; brownfield means specifying the next bounded change, not reverse-engineering the system. Recurring criticisms are Markdown volume and review burden, time and token cost, overkill for small tasks, ignored instructions and unclear spec evolution.

### Cited Findings

#### Positioning
- Three stated phases: 0-to-1 (greenfield), creative exploration, iterative enhancement (brownfield). The same page lists "Experimental Goals". — [sdd.md](https://github.com/github/spec-kit/blob/main/docs/how-to/sdd.md)
- Brownfield: "You do not need to recreate an existing system from specifications"; init does not infer specs; do not make "document the entire existing system" the first feature; use existing README, ADRs, CI config as constitution evidence; "unrealistic rules create noise". — [existing-projects.md](https://github.com/github/spec-kit/blob/main/docs/how-to/existing-projects.md)
- GitHub's launch post calls feature work in existing systems the most powerful use case, and also names greenfield and legacy modernisation; "your role isn't just to steer. It's to verify." — [GitHub Blog](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)
- Large features: implement in stages to avoid overwhelming the agent's context; the "spec of specs" approach "adds the most overhead". — [agentic-sdd.md](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md), [complex-features.md](https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md)

#### First-hand review: Birgitta Böckeler (Thoughtworks), 2025-10-15 (predates 1.0, converge and the bug process)
Source for all four points: [martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- Three SDD levels: spec-first, spec-anchored, spec-as-source. She judged Spec Kit effectively spec-first despite aspirations to more (partly because of the then branch-per-spec model).
- Overkill for small problems; many repetitive, verbose Markdown files; "she would rather review code" (paraphrase).
- The agent ignored or misread instructions (generated duplicates of existing classes, over-applied a constitution article); unclear functional vs technical boundary; harder to evaluate on brownfield.
- Broader concern: SDD may combine the inflexibility of model-driven development with LLM non-determinism; the term "spec-driven" is already diffuse.

#### First-hand review: Colin Eberhardt (CTO, Scott Logic), 2025-11-26 (one author, one small SvelteKit app, Copilot with Claude Sonnet 4.5)
Source: [Scott Logic blog](https://blog.scottlogic.com/2025/11/26/putting-spec-kit-through-its-paces-radical-idea-or-reinvented-waterfall.html)
- Feature 1 with Spec Kit: 33.5 min agent time, 689 LOC, 2,577 Markdown lines, about 3.5 h review. His usual iterative approach: 8 min agent time, about 1,000 LOC, 15 min review plus 9 min testing. (Per-step table values as extracted did not fully reconcile with totals; verify before quoting on a slide.)
- One bug slipped through the Spec Kit implementation. Verdict: about ten times slower; "For now, the fastest path is still iterative prompting and review, not industrialised specification pipelines."

#### Issues (primary, user voices)
- "SpecKit creates the illusion of work, generating a bunch of text" (2025-09-08, 26 comments, closed as completed 2026-03-09): files ignoring project structure, hundreds of unnecessary tests, overengineering. — [issue 75](https://github.com/github/spec-kit/issues/75)
- "Can't Easily Update or Refine Existing Specs" (2025-11-15, 115 reactions, closed as completed 2026-04-08), notably affecting brownfield. — [issue 1191](https://github.com/github/spec-kit/issues/1191)
- Related historical requests: post-implementation debugging/fixing workflow ([442](https://github.com/github/spec-kit/issues/442), closed, 52 reactions), reverse engineering command ([264](https://github.com/github/spec-kit/issues/264), closed, 39 reactions), brownfield bootstrap ([1436](https://github.com/github/spec-kit/issues/1436), closed, 33 reactions).
- Still open: "Module-Level Persistent Specifications for Knowledge Retention". — [issue 1100](https://github.com/github/spec-kit/issues/1100)

#### Cost
- The maintainers' own September 2026 newsletter reports "recurring token-cost and documentation-proliferation critiques" and names token cost as Spec Kit's recurring trade-off. — [newsletter](https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md)
- The same newsletter lists a third-party article titled "GitHub Spec Kit Ships an 18,799-Token Workflow. One Preset Collapses It to 863" (versus the `lean` preset). Figures UNVERIFIED (article not read). — [Medium](https://medium.com/@chewloongnian/github-spec-kit-ships-an-18-799-token-workflow-one-preset-collapses-it-to-863-b38211e85f44)
- Own count: the nine core command templates total about 2,370 lines. — [templates/commands](https://github.com/github/spec-kit/tree/main/templates/commands)

### Inferences
- Several 2025 criticisms have partial answers now (converge, bug extension, lean preset, persistence and evolving-spec docs); present them as dated. The volume and cost critique still appears in September 2026 coverage. "Closed as completed" does not prove the complaint is resolved.
- Practical fit: multi-story features with real ambiguity; poor fit for typo-level or small fixes.

### Gaps
- No rigorous controlled study of Spec Kit's effect on quality or productivity was found (the October newsletter mentions an n=1 comparison, not read).
- Currently most-upvoted open issues could not be retrieved (anonymous API search limit).
- No first-hand review of the 1.x line was read in full.

## 5. Is https://speckit.org/ official?

### Takeaway
Treat speckit.org as a third-party, unofficial and outdated site, even though its footer presents it as GitHub's. Cite github.com/github/spec-kit and its docs site instead.

### Cited Findings
- The page footer reads "© 2025 GitHub, Inc.", lists Delimarsky and Lam as maintainers, and carries no "unofficial" disclaimer. — [speckit.org](https://speckit.org/)
- Its HTML loads Google AdSense (`adsbygoogle`, publisher `ca-pub-5737561344380756`). — [speckit.org](https://speckit.org/)
- It shows outdated content: Python 3.8+, `--ai` flags, commands without the `speckit` prefix, no converge. — [speckit.org](https://speckit.org/); compare [installation.md](https://github.com/github/spec-kit/blob/main/docs/installation.md) (3.11+) and [CHANGELOG](https://github.com/github/spec-kit/blob/main/CHANGELOG.md) (`--ai` removed)
- A text search of the whole repository clone found no reference to speckit.org. The repository's homepage field points to https://github.github.com/spec-kit/. — [GitHub API](https://api.github.com/repos/github/spec-kit)
- Official: [repository](https://github.com/github/spec-kit), [docs site](https://github.github.com/spec-kit/) (README links use https://github.github.io/spec-kit/), [PyPI specify-cli](https://pypi.org/project/specify-cli/).

### Inferences
- Ads, absence from official sources and stale instructions make it very unlikely that GitHub runs the site; the copyright line is not evidence of ownership. Do not link it in lesson material.

### Gaps
- The operator was not identified (no WHOIS lookup), and I found no GitHub statement naming speckit.org either way.

## 6. Other spec-driven tools

### Takeaway
OpenSpec is the lightweight open-source, brownfield-oriented alternative; Kiro is AWS's IDE/agent with built-in requirements, design, tasks specs; Tessl launched a spec-driven framework in 2025 but its homepage now leads with skills and agent enablement.

### Cited Findings
- OpenSpec (Fission-AI): MIT; 76,350 stars; latest release `@fission-ai/openspec@2.3.0` (2026-12-02). — [GitHub API](https://api.github.com/repos/Fission-AI/OpenSpec)
- OpenSpec default flow: optional explore, propose (change folder with proposal, specs, design, tasks), apply, archive (merges specs); expanded profile adds verify and others. Positions itself as "built for brownfield not just greenfield" and calls Spec Kit thorough but heavyweight (vendor's own comparison). — [OpenSpec README](https://github.com/Fission-AI/OpenSpec)
- Kiro specs: `requirements.md` (or `bugfix.md`), `design.md`, `tasks.md`; Requirements-First or Design-First; Quick Spec generates all three without approval gates; tasks run in dependency-based waves. Page updated 2026-11-15. — [Kiro docs](https://kiro.dev/docs/specs/)
- Tessl (2025-09-23): Tessl Framework (closed beta; specs kept in the codebase as long-term context, with tests as guardrails) and Spec Registry (open beta; 10,000+ library usage specs). — [Tessl launch post](https://tessl.io/blog/tessl-launches-spec-driven-framework-and-registry)
- Böckeler observed Tessl exploring spec-as-source with generated files marked "GENERATED FROM SPEC - DO NOT EDIT". — [martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- Tessl's homepage now describes an "agent enablement platform" built around skills, loops and a registry, without mentioning spec-driven development or the Framework. — [tessl.io](https://tessl.io/)

### Inferences
- Tessl appears to have shifted focus away from the spec-driven framework; do not present the 2025 Framework as a current product without checking.

### Gaps
- Current status of the Tessl Framework (GA, discontinued, renamed) UNVERIFIED.
- Kiro approval-gate details, pricing and version not researched.
