# Loop Engineering: concept, origin, patterns, vendor guidance, evidence

Research date: 2026-12-03.

How to read the verification level:
- Quotes from the Claude Code docs pages (best practices, `/goal`, scheduled tasks) and from Thoughtworks Radar Vol. 35 were read in the raw page or PDF text.
- Other quotes were extracted by a fetch tool that summarises pages. Re-check the wording on the page before putting it on a slide.
- "(search summary only)" means the page itself was not opened.

## 1. Who coined or popularised "loop engineering", and what do the original sources say?

### Takeaway
The term is about six months old (June 2026). Addy Osmani named and structured it on 7 June 2026, building on remarks by Peter Steinberger and Boris Cherny. Anthropic and Andrew Ng picked it up within weeks, but there is no standard definition and the evidence base is thin.

### Cited Findings
- Osmani, "Loop Engineering", 7 June 2026: "Loop engineering is replacing yourself as the person who prompts the agent." A loop is described as a goal where you define a purpose and the AI iterates until it is complete. [Osmani](https://addyosmani.com/blog/loop-engineering/)
- Osmani quotes Steinberger: "You shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents." [Osmani](https://addyosmani.com/blog/loop-engineering/); the original [X post](https://x.com/steipete/status/2063697162748260627) could not be fetched (HTTP 402).
- Osmani quotes Cherny (head of Claude Code): "I don't prompt Claude anymore. I have loops running that prompt Claude and figuring out what to do." His link is a third party's X post, not a transcript. [Osmani](https://addyosmani.com/blog/loop-engineering/)
- A WorkOS article dated 2 June 2026 on an interview with Cherny paraphrases the same idea (he writes loops that prompt Claude and decide what to build next). The often repeated wording "my job is to write loops" does not appear in it. [WorkOS](https://workos.com/blog/boris-cherny-claude-code-acquired-interview-takeaways)
- Osmani's building blocks: (1) automations (scheduled discovery and triage), (2) git worktrees, (3) skills (`SKILL.md`), (4) plugins/connectors (MCP), (5) sub-agents (one does, another verifies), plus (6) external state (markdown file or issue board) because the model forgets between runs. [Osmani](https://addyosmani.com/blog/loop-engineering/)
- Osmani places loop engineering "one floor above the harness". He says it is early and he is skeptical, warns about token cost, says a "done" claim is not proof, and names comprehension debt and cognitive surrender as risks. [Osmani](https://addyosmani.com/blog/loop-engineering/)
- Anthropic, "Loop engineering: Getting started with loops", 30 June 2026 (Delba de Oliveira, Michael Segner): the Claude Code team defines loops as "agents repeating cycles of work until a stop condition is met". [Claude blog](https://claude.com/blog/getting-started-with-loops)
- Andrew Ng, 26 June 2026, calls loop engineering a "hot buzzphrase" popularised after Cherny's and Steinberger's social media remarks. [The Batch](https://www.deeplearning.ai/the-batch/three-key-loops-for-building-great-software)
- Academic account (Lulla, Nersesyan, Mohsenimofidi, Treude, Baltes; v1 22 Aug 2026, v3 22 Oct 2026): the term was coined in early June 2026, "Osmani is the source of the naming". Precursors: Huntley's Ralph (July 2025), Claude Code `/loop` (March 2026), Codex goal objects (April 2026), `/goal` commands (May 2026). [arXiv 2608.21884](https://arxiv.org/html/2608.21884)
- The same paper's working definition: automated control structures that repeatedly invoke coding agents, triggered by schedule or events, each agent loop bounded by a machine-checkable stop condition. A well-engineered loop also persists state, verifies independently, bounds cost, restricts unattended changes and defines when humans intervene. [arXiv 2608.21884](https://arxiv.org/html/2608.21884)
- Contestation recorded by the paper: critics call loops "a renamed cron job"; some suspect commercial motives (token consumption); Hamel Husain declared loop engineering dead in favour of "graph engineering" (July 2026); many sources rest on the same seed posts, so agreement is not independent corroboration. [arXiv 2608.21884](https://arxiv.org/html/2608.21884) (these third-party statements were not checked at their origin)
- Precursor idea, Simon Willison, 30 Sept 2025: an agent "runs tools in a loop to achieve a goal"; "A critical new skill to develop is designing agentic loops." He recommends it for "problems with clear success criteria" that need trial and error, and warns about auto-approve (YOLO) mode: destructive commands, data exfiltration. [Willison](https://simonwillison.net/2025/Sep/30/designing-agentic-loops/)

### Inferences
- Two meanings are in circulation. Narrow (Osmani's opening line, the arXiv paper): automation that prompts agents without a human, on schedule or event. Broad (Anthropic's blog): any designed cycle with a stop condition, including an ordinary turn. A lesson on chaining skills into a development process fits the broad meaning; it should say so and not suggest that chaining skills is the whole of "loop engineering".
- Label the term as recent and unsettled. The underlying mechanics (checks, stop conditions, state) are older and more durable than the name.

### Gaps
- No primary transcript or video of the Cherny quote was found. Wording differs between secondary reports.
- Steinberger's post could not be opened; its date (7 June per the arXiv paper) is second-hand.
- No exhaustive search for uses of the phrase before June 2026.

## 2. Relation to prompt, context and harness engineering

### Takeaway
The four terms describe widening scopes: the instruction, everything in the context window, the environment of tools, guides and checks around the model, and the mechanism that starts, repeats and stops runs. This layering is a useful model, not a standard; the boundaries between harness and loop are blurry.

### Cited Findings
- Anthropic (29 Sept 2025): "Prompt engineering refers to methods for writing and organizing LLM instructions for optimal outcomes." Context engineering is "the set of strategies for curating and maintaining the optimal set of tokens" during inference, presented as the natural progression of prompt engineering. Same post defines agents as "LLMs autonomously using tools in a loop." [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Mitchell Hashimoto (5 Feb 2026) used "harness engineering" hesitantly: "I don't know if there is a broad industry-accepted term for this yet". The practice: "anytime you find an agent makes a mistake, you take the time to engineer a solution" so it does not recur. Also: "If you give an agent a way to verify its work, it more often than not fixes its own mistakes and prevents regressions." [Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey)
- OpenAI (Ryan Lopopolo, 11 Feb 2026), "Harness engineering": "Humans steer. Agents execute." Hardest challenges are "designing environments, feedback loops, and control systems"; custom lint messages carry remediation instructions into agent context; "give Codex a map, not a 1,000-page instruction manual". [OpenAI](https://openai.com/index/harness-engineering/)
- Birgitta Böckeler (2 April 2026): harness is broadly everything in an agent except the model; she focuses on the user-built outer harness. It has feedforward **guides** (steer before the agent acts) and feedback **sensors** (observe after, enable self-correction); each can be **computational** (tests, linters, type checkers: deterministic, fast) or **inferential** (AI review, LLM judge: slower, less deterministic). "The human's job in this is to steer the agent by iterating on the harness." [martinfowler.com](https://martinfowler.com/articles/harness-engineering.html)
- Böckeler's open problems: keeping guides and sensors coherent; knowing whether silent sensors mean quality or weak detection; AI-generated tests are not yet trustworthy enough to reduce supervision of functional behaviour. [martinfowler.com](https://martinfowler.com/articles/harness-engineering.html)
- Thoughtworks Radar Vol. 35 (Nov 2026) defines harness engineering as "everything we do to construct the environment around an AI agent, from memory and context to feedback loops and guardrails". [Radar PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf)
- Radar "Feedback flywheel" (Trial): ask after each session whether a shared artifact (AGENTS.md, skill) should change. "The flywheel needs to remove as well as add. Rules that only accumulate become agent instruction bloat". [Radar PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf)
- Osmani: a loop is a harness that runs on a timer, spawns helpers and feeds itself. [Osmani](https://addyosmani.com/blog/loop-engineering/)

### Inferences
- Teaching ladder: prompt (what to say once), context (what the model sees; Agent Skills load knowledge here), harness (guides and sensors around it), loop (what triggers the next step, what checks it, when it stops, where state lives).
- A skill is mainly a guide (feedforward). It becomes part of a loop when it ends in a sensor (a command whose result decides whether to continue).

### Gaps
- No primary source claims the four-layer ladder as a formal taxonomy.
- Origin of "context engineering" as a phrase (mid-2025 social media) was not researched.

## 3. Which loop concepts exist in primary sources?

### Takeaway
The sources describe nested loops: the agent's own tool loop, a verification loop around a task, a process loop across phases with human gates, an outer product loop, and a self-improvement loop on the harness. The differences lie in who or what decides "done".

### Cited Findings

**Agent loop**
- "Agents often operate in a specific feedback loop: gather context -> take action -> verify work -> repeat." Ways to verify: rules ("The best form of feedback is providing clearly defined rules for an output, then explaining which rules failed and why"), visual feedback (screenshots), LLM as judge ("generally not a very robust method" with latency cost). 29 Sept 2025. [Claude blog](https://claude.com/blog/building-agents-with-the-claude-agent-sdk)
- Agents are "typically just LLMs using tools based on environmental feedback in a loop"; they can pause for human feedback at checkpoints or blockers; stopping conditions such as a maximum iteration count are common. Dec 2024. [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

**Workflow patterns**
- Prompt chaining splits a task into sequential steps, with programmatic checks ("gates") between them. Evaluator-optimizer: "one LLM call generates a response while another provides evaluation and feedback in a loop." Advice: find the simplest solution, add complexity only when needed. [Anthropic](https://www.anthropic.com/engineering/building-effective-agents)

**Inner vs outer loops**
- Ng's three loops: agentic coding (agent writes, tests, iterates; minutes), developer feedback (human examines and steers; tens of minutes to hours), external feedback (alpha users, production; hours or more). "So long as the human knows something the AI does not, human-in-the-loop is needed." [The Batch](https://www.deeplearning.ai/the-batch/three-key-loops-for-building-great-software)
- Kief Morris (4 March 2026): "why loop" (idea to working software) vs "how loop" (building artefacts, itself containing nested loops). Humans can be **outside** the how loop (vibe coding), **in** it (inspecting every output, a bottleneck) or **on** it (changing the harness that produced the output). The next stage, the "agentic flywheel", has agents improve the harness. [martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html)

**Research, plan, implement**
- HumanLayer (Dex Horthy, 29 Aug 2025): research (understand files and information flow), plan (exact steps, files, test steps per phase), implement (phase by phase, compacting status back into the plan). "Frequent intentional compaction" keeps context utilisation around 40-60%. Human review belongs at the highest-leverage points: research and plan before code, because a misunderstanding in research can produce thousands of bad lines. [HumanLayer](https://www.humanlayer.com/blog/advanced-context-engineering)
- This is a vendor practitioner account without controlled evaluation.

**Plan, execute, verify with specs**
- Current Claude Code best practices: have Claude interview you, write `SPEC.md`, start a fresh session to build from it, then point a reviewer subagent at the same file. [Claude Code docs](https://code.claude.com/docs/en/best-practices)
- OpenAI long-horizon guidance: spec with a "Done when" section, milestones with acceptance criteria and validation commands, fix failures before moving on, keep a status log (search summary only). [OpenAI developers](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex)
- Radar "Grilling" (Trial): the agent interviews you about a plan before acting; surfaces assumptions and counters "codebase cognitive debt". [Radar PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf)

**Ralph loop**
- Geoffrey Huntley, 14 July 2025: "In its purest form, Ralph is a Bash loop": `while :; do cat PROMPT.md | claude-code ; done`. One task per iteration; backpressure from type system, tests, static analysis rejects bad output. [Huntley](https://ghuntley.com/ralph/)
- His limits: placeholder implementations, wrong conclusions from code search, sometimes a broken codebase by morning, needs senior guidance. "There's no way in heck would I use Ralph in an existing code base"; best for greenfield bootstrapping to about 90%. [Huntley](https://ghuntley.com/ralph/)
- OpenAI calls its iterate-until-agent-reviewers-are-satisfied practice "effectively ... a Ralph Wiggum Loop". [OpenAI](https://openai.com/index/harness-engineering/)

**Anthropic's four loop types**
- Turn-based (user prompt; stops when Claude judges it done or needs context), goal-based (`/goal`; goal met or turn cap), time-based (`/loop`, `/schedule`; until cancelled or work finished), proactive (event or schedule, no human in real time). "Not all tasks require complex loops; start with the simplest solution." [Claude blog](https://claude.com/blog/getting-started-with-loops)

**Claude Code `/goal`**
- "After each turn, a model checks whether the condition holds." Verdicts: not yet met, met, impossible. It is a wrapper around a session-scoped prompt-based Stop hook using the small fast model. [Claude Code docs](https://code.claude.com/docs/en/goal)
- The evaluator "doesn't run commands or read files independently"; it judges only what is in the conversation. A good condition has one measurable end state, a stated check (e.g. "`npm test` exits 0") and constraints (e.g. "no other test file is modified"). Bound it with a clause like "or stop after 20 turns". Goal use cases: verifiable end states such as migrations or implementing a design doc until acceptance criteria hold. [Claude Code docs](https://code.claude.com/docs/en/goal)

**Claude Code `/loop`**
- Re-runs a prompt or skill on a fixed interval, or at a self-chosen delay (1 minute to 1 hour). Bare `/loop` runs a maintenance prompt (unfinished work, PR comments and CI, cleanup) or `.claude/loop.md`. Session-scoped; recurring tasks expire after 30 days. Skills with `disable-model-invocation: true`, including bundled `/verify`, are not executed by a scheduled fire. [Claude Code docs](https://code.claude.com/docs/en/scheduled-tasks)

**Hooks**
- A Stop hook exiting with code 2 sends Claude back to work with stderr as the reason; Claude Code overrides after eight consecutive blocks with no tool call in between. Documented example: `pnpm tsc --noEmit 1>&2 || exit 2`. [Claude Code docs](https://code.claude.com/docs/en/best-practices)
- "If something has to happen every time, make it a hook, a deny rule, or a managed setting." `prompt`/`agent` hooks ask a model and so are not deterministic. [Claude Code docs](https://code.claude.com/docs/en/best-practices)
- Cursor documents the same pattern: a `stop` hook that keeps the agent working until all tests pass, with a DONE marker or iteration limit (9 Jan 2026). [Cursor](https://cursor.com/blog/agent-best-practices)

**Subagent review**
- A fresh reviewer "hasn't seen your reasoning"; merely delegating "doesn't make the answer any better". A reviewer asked to find problems "will always find *something*", and fixing everything over-engineers: restrict to gaps affecting correctness, skip style. [Claude Code docs](https://code.claude.com/docs/en/best-practices)
- "agents reliably skew positive when grading their own work"; "Separating the agent doing the work from the agent judging it proves to be a strong lever" (24 March 2026). Cost example: solo run 20 min / $9, full planner-generator-evaluator harness 6 h / $200; later version about 4 h / about $125. "every component in a harness encodes an assumption about what the model can't do on its own": re-test and remove as models improve. [Anthropic engineering](https://www.anthropic.com/engineering/harness-design-long-running-apps)

**Verification loops in skills and skill chaining (closest to the lesson)**
- Anthropic, 22 July 2026: a verification loop is a repeating cycle in which the agent checks its work and fixes failures before moving on (paraphrase); the common way to encode it is a skill. [Claude blog](https://claude.com/blog/building-verification-loops-in-claude-code-with-skills)
- Four placements: standalone (on demand), embedded (appended to the producing skill), chained (one skill calls another), PR-wide. "One skill calls another at its end, and several verified handoffs run end-to-end." The Claude Code team chains `/code-review`, `/simplify`, `/verify` and a design skill checking UI against `DESIGN.md`. [Claude blog](https://claude.com/blog/building-verification-loops-in-claude-code-with-skills)
- Pitfalls: standalone checks depend on you remembering them; built-in or plugin skills cannot be edited, so wrap them; "chained verification loops can increase token spend"; do not add PR-wide gates while the chain still changes; verify an embedded step actually runs. [Claude blog](https://claude.com/blog/building-verification-loops-in-claude-code-with-skills)

**Human checkpoints**
- Radar "Human-in-the-loop theater" (Caution): "keeping a human in an agent's loop as an empty approval step rather than a real check." "Risk-tiered human oversight" (Trial): review depth follows what a change could break. [Radar PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf)

### Inferences
- A useful comparison axis is who decides "done": the working model (plain turn), a second model reading the transcript (`/goal`), a second agent with fresh context (reviewer subagent), a script (Stop hook, CI), or a human (gate, PR approval). Independence and determinism differ and should not be conflated: `/goal` is independent but neither deterministic nor able to run checks itself.
- A skill saying "run the tests until green" is an instruction the model may follow; a Stop hook is enforcement. This is the natural next step after teaching skill authoring.
- A suitable chain for a requirement: clarify/grill, spec with acceptance criteria, human gate, plan, implement per slice with type check/lint/test sensors, fresh-context review against the spec, human approval, then feed recurring failures back into skills. This is a synthesis of the sources above, not a published or validated method.
- For Angular: the sensors would be `ng build` or the type check, lint, unit tests, e2e tests and a browser check. No source consulted gives Angular-specific loop guidance.

### Gaps
- "Inner loop / outer loop" in the classic DevOps sense was not traced to its originator.
- The current Claude Code best-practices page no longer showed an "explore, plan, code, commit" section in a text search; older material citing it may be outdated.
- Codex `/goal` and automations command reference pages were not opened.
- `SKILL.md` chaining reliability has no measured data.

## 4. Official vendor recommendations on verification and autonomy

### Takeaway
The vendors consulted agree: give the agent a runnable pass/fail signal, state "done" explicitly, demand evidence, bound unattended runs, and keep a human accountable for the merge. Autonomy should grow with verification quality and shrink with risk.

### Cited Findings

**Anthropic** ([Claude Code best practices](https://code.claude.com/docs/en/best-practices))
- "Give Claude something it can run that comes back pass or fail." Without it, "Claude stops when the work looks done" and you are the test suite.
- Strictness ladder: in the prompt, `/goal`, Stop hook, review by a fresh subagent.
- Ask for evidence: "\"All tests pass\" on its own tells you very little".
- Before unattended runs: does it know what done looks like, can it check itself, what may it touch, what stops it (`--max-turns`, `--max-budget-usd`), who signs off. The human keeps starting, defining done and approving the merge.
- "Current models usually carry on through an agreed task without being told"; "loop until done" phrases tend to cause over-work, while giving a check to pass "is different, and still worth doing".
- Subagents cost extra tokens and can be slower.
- Loop blog: encode manual checks as a skill; quantitative checks make self-verification easier; use a fresh-context second agent for review; keep the codebase clean; set clear stop criteria, pilot first, use scripts for deterministic steps; when output misses the bar, improve the system, not just that instance. [Claude blog](https://claude.com/blog/getting-started-with-loops)

**OpenAI**
- "Goals are persistent objectives in Codex that keep a thread working toward a defined outcome across turns." "A Goal should not be marked complete because the model believes it is probably done." Completion is checked against files, tests, logs. Not for one-line edits, short reviews or vague finish lines. (page undated) [OpenAI Cookbook](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)
- Harness post: pushed almost all review agent-to-agent, humans "aren't required to" review PRs; caveats that behaviour depends heavily on this repository's structure and tooling, long-term architectural coherence is unknown, and such merge practice "would be irresponsible in a low-throughput environment". [OpenAI](https://openai.com/index/harness-engineering/)

**GitHub** ([Copilot best practices](https://docs.github.com/en/copilot/how-tos/agents/copilot-coding-agent/best-practices-for-using-copilot-to-work-on-tasks))
- Assign "clear, well-scoped tasks" with acceptance criteria, including whether tests are expected.
- "If Copilot is able to build, test and validate its changes in its own development environment, it is more likely to produce good pull requests".
- Keep production-critical, security-sensitive, incident-response, ambiguous and learning tasks with humans.

**Cursor** ([blog, 9 Jan 2026](https://cursor.com/blog/agent-best-practices))
- "The most impactful change you can make is planning before coding."
- "Give the agent clear signals for whether changes are correct" (types, linters, tests); "Agents perform best when they have a clear target to iterate against."
- TDD loop: write tests, confirm they fail, implement until they pass.
- "AI-generated code can look right while being subtly wrong": read diffs.

**Vercel**
- "Green CI is no longer proof of safety." "Putting your name on a pull request means 'I have read this and I understand what it does.'" "Leverage agents, don't rely on them." High autonomy rests on standardised environments with easy verification and safe deployment. (30 March 2026) [Vercel](https://vercel.com/blog/agent-responsibly)
- When one agent writes code and tests, "passing tests demonstrate consistency between two artifacts from one source rather than correctness against intent." Review capacity limits usable autonomy; beware "merging agent-generated changes nobody has meaningfully inspected". (7 Aug 2026) [Vercel guide](https://vercel.com/i/evaluating-ai-coding-agents)

### Inferences
- The same-source problem (agent writes code and tests) argues for acceptance criteria approved by a human before implementation, and tests the implementing step may not weaken.
- OpenAI's no-mandatory-review stance is the outlier and comes with its own stated conditions; it should not be generalised to ordinary Angular teams.

### Gaps
- Tension: Anthropic's SDK post calls LLM-as-judge not very robust, while its 2026 harness post and `/goal` rely on model evaluators. These are compatible if model judgement supplements deterministic checks, but no source reconciles them explicitly.
- Vendor guidance is not independently evaluated.

## 5. Empirical evidence and criticism: process-heavy agentic workflows and spec-driven development

### Takeaway
No controlled study was found showing that loops or spec-driven development improve productivity or quality. Available evidence is observational, self-reported or small, and there are well-argued warnings about ceremony, review load, documentation sprawl and hollow oversight.

### Cited Findings

**Loops**
- Practitioner sources agree on what a good loop contains but offer "no systematic evidence" for the claimed benefits. Of 36,710 repositories mined, 217 had autonomous agent loops; nearly all committed the loop trigger configuration, almost none the recommended state files. The paper proposes, but has not run, a controlled experiment. [arXiv 2608.21884](https://arxiv.org/abs/2608.21884)
- Documented failure modes: token burn, infinite fix loops, "verifier theater", review fatigue, comprehension debt. Headline figures (e.g. Stripe ~1,300 agent PRs per week) are self-reported. [arXiv 2608.21884](https://arxiv.org/html/2608.21884)

**Spec-driven development**
- Böckeler (15 Oct 2025) distinguishes spec-first, spec-anchored and spec-as-source. Findings from trying Kiro, spec-kit, Tessl: for a small bug "like using a sledgehammer to crack a nut" (4 user stories, 16 acceptance criteria); "I'd rather review code than all these markdown files"; agents ignored or over-applied specs; non-determinism persists; risk of combining model-driven development's inflexibility with LLM non-determinism; the term is getting diffuse. Hands-on opinion about 2025 tool versions, not a study. [martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- Agarwal et al. (Aug 2026, v5 Nov 2026): Reddit analysis, 21 practitioner interviews, repository mining. Teams use SDD selectively, mostly for new features, and **report** more reliable agent behaviour with higher planning and review cost; specs with implementation detail are prone to decay; spec-code consistency is mostly checked only at completion. [arXiv 2608.25202](https://arxiv.org/abs/2608.25202)
- Radar Vol. 35, "AI-driven documentation sprawl" (Caution): agents with tools "such as Spec-kit or BMAD" produce verbose, contradictory Markdown that becomes obsolete context and degrades code generation. [Radar PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf)
- Same Radar, OpenSpec moved to Trial: teams report more predictable output and fewer unintended changes than bare prompting, including brownfield; "maintaining the persistent spec still requires discipline". [Radar PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf)
- Same Radar, "Unattended overnight agentic builds" (Trial) only for teams with sandboxing, up-front specs and feedback sensors; "One agent is enough, without a coding agent swarm". Review and delivery capacity become the bottleneck as agent count grows. [Radar PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf)
- Context grounding hooks in a spec-kit pipeline (128 runs, 32 features, 5 repos): LLM-judged quality +0.15 on a 5-point scale (p < 0.05), SWE-bench Lite +1.7% to 58.2%. Small effect, LLM judge, and it compares with/without hooks, not SDD against no SDD. [arXiv 2604.05278](https://arxiv.org/abs/2604.05278)
- Gated spec-driven Claude Code workflow, audit of 9 features: 5 completed fully; 288 of 581 planned tasks completed; the orchestrator that runs and judges its own checks was the weak point. Authors studied only their own projects. [arXiv 2611.05094](https://arxiv.org/abs/2611.05094)

**More instructions are not automatically better**
- Gloaguen et al. (v3 Sept 2026): repository context files (AGENTS.md) did not generally improve task success and raised inference cost by over 20%; agents did follow them; repository overviews did not help; useful for non-standard practices. About context files, not skills or loops. [arXiv 2602.11988](https://arxiv.org/abs/2602.11988)

**Productivity and quality of AI coding in general**
- METR early-2025 RCT: AI use made experienced open-source developers 19% slower (CI +2% to +39%) while they believed they were faster. Late-2025 follow-up: -18% time for returning developers (CI -38% to +9%), -4% for new ones (CI -15% to +9%); both intervals include zero, and METR calls the data very weak evidence because of selection effects (30-50% withheld some tasks). Neither tests loops. [METR](https://metr.org/blog/2026-02-24-uplift-update/)
- He et al. (difference-in-differences, Cursor adoption in open source; v3 Jan 2026): transient velocity gain, persistent increase in static analysis warnings and code complexity, which drive later slowdown. Predates 2026 loop features. [arXiv 2511.04427](https://arxiv.org/abs/2511.04427)

### Inferences
- "More confidence" is defensible if tied to specific mechanisms (runnable checks, independent review, human-approved acceptance criteria). A claim that a process makes delivery faster or higher quality overall is not supported by what was found.
- The lesson should teach sizing: a one-sentence change gets a plain prompt; a multi-file requirement gets spec, gates and review. Process artifacts should be pruned, and chain steps removed when they stop catching anything.
- A useful exercise criterion: for each step in a skill chain, name the input artifact, the check, the stop condition (including failure and iteration cap) and the human decision, if any.

### Gaps
- No controlled experiment on SDD, research-plan-implement, Ralph or skill chaining versus a simple prompting baseline was found (limited search, not a systematic review).
- Only the abstracts of the arXiv papers were read (2608.21884 was read in HTML up to about 100,000 of 113,000 characters). Preprints may not be peer reviewed.
- DORA reports were not consulted.
- No evidence specific to Angular or frontend work was found; none was specifically searched for.
