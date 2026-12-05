# Measured effects of AI coding tools on developer productivity and speed (2025-2026)

## What do randomized controlled trials and field experiments from 2025/2026 find?

### Takeaway
The best-known RCT (METR, data Feb-Jun 2025) measured a 19% slowdown for experienced open-source maintainers while they believed they were 20% faster. METR's late-2025 follow-up points towards a speedup, but both intervals cross zero and METR itself calls the signal unreliable. I found no 2025/2026-data company RCT of coding agents on speed.

Slide labels used below: **[M]** measured, **[S]** self-report, **[RCT]** randomized, **[Q]** quasi-experimental or observational. Quotes marked "(verified)" were checked against the downloaded page or PDF text. Other statements come from a fetch tool's summary of the page and are paraphrases.

### Cited Findings

**A. METR early-2025 RCT [RCT][M]**
- Quote (verified): "When developers are allowed to use AI tools, they take 19% longer to complete issues—a significant slowdown that goes against developer beliefs and expert forecasts." — [METR blog](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- Quote (verified): "developers expected AI to speed them up by 24%, and even after experiencing the slowdown, they still believed AI had sped them up by 20%." — [METR blog](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- Sample: 16 experienced developers, 246 real issues, own large repositories (avg 22k+ stars, 1M+ lines), tasks about 2h, $150/h, mainly Cursor Pro with Claude 3.5/3.7 Sonnet. Method: each issue randomized to AI allowed or disallowed. — [METR blog](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- Data collection: February-June 2025. Published 10 July 2025. — [arXiv 2507.09089](https://arxiv.org/html/2507.09089), [METR blog](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- 95% CI of the slowdown: +2% to +39%. — [METR update](https://metr.org/blog/2026-02-24-uplift-update/)
- Limitations: small sample, selection of participants, experienced developers in familiar codebases, early-2025 tools. The page now says (verified) "These results are out of date." — [METR blog](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)

**B. METR late-2025 follow-up [RCT][M, with severe selection bias]**
- Quote (verified): "For the subset of the original developers who participated in the later study, we now estimate a speedup of -18% with a confidence interval between -38% and +9%. Among newly-recruited developers the estimated speedup is -4%, with a confidence interval between -15% and +9%." Negative means less time. — [METR, 24 Feb 2026](https://metr.org/blog/2026-02-24-uplift-update/)
- Sample: 10 returning plus 47 new developers (57), 143 repositories, 800+ tasks, $50/h, started August 2025 (end date not stated). Published 24 Feb 2026. — [METR update](https://metr.org/blog/2026-02-24-uplift-update/)
- Quote (verified): "we believe that the data from our new experiment gives us an unreliable signal of the current productivity effect of AI tools." — [METR update](https://metr.org/blog/2026-02-24-uplift-update/)
- Quote (verified): "30% to 50% of developers told us that they were choosing not to submit some tasks because they did not want to do them without AI." — [METR update](https://metr.org/blog/2026-02-24-uplift-update/)
- METR believes the true speedup could be much higher among the selected-out developers and tasks. Time tracking was also unreliable when developers worked on other things while agents ran. — [METR update](https://metr.org/blog/2026-02-24-uplift-update/)

**C. METR self-report survey, early 2026 [S]**
- Quote (verified): "Participants self-reported a median 1.4–2x change in the value in their work due to AI tools. The median self-reported speed change (which we expect to be higher than value change) is 3x." — [METR, 11 May 2026](https://metr.org/blog/2026-05-11-ai-usage-survey/)
- Sample: 349 technical workers (87 software engineers, 71 researchers, 129 academics/PhD students, 48 founders/managers), Feb-Apr 2026. Convenience sample, about 2% response among emailed invitees. — [METR survey](https://metr.org/blog/2026-05-11-ai-usage-survey/)
- Quote (verified): "survey results are not necessarily grounded in reality" and "our study in early 2025 found that people overestimated AI's effect on their time spent on tasks by 40 percentage points on average." — [METR survey](https://metr.org/blog/2026-05-11-ai-usage-survey/)

**D. Skill formation RCT (Anthropic) [RCT][M]**
- Quote (verified, abstract): "We find that AI use impairs conceptual understanding, code reading, and debugging abilities, without delivering significant efficiency gains on average." — [arXiv 2601.20245](https://arxiv.org/abs/2601.20245)
- Quote (verified): "AI-enhanced productivity is not a shortcut to competence" — [arXiv 2601.20245](https://arxiv.org/abs/2601.20245)
- Sample: 52 completed the main study (26 control, 26 AI), crowd-recruited freelance/professional Python developers, learning the Trio library in a 35-minute task block with a GPT-4o chat assistant. Quiz: control 4.15 points higher of 27 (d = 0.738, p = 0.010). No significant time difference. — [arXiv HTML](https://arxiv.org/html/2601.20245)
- Dates: v1 28 Jan 2026, v3 23 Nov 2026. **FLAG: data collection period not stated** (could be 2025 or earlier). — [arXiv abs](https://arxiv.org/abs/2601.20245)
- Limitations: one short task, chat interface, no agentic tools, no long-term measurement. Vendor: authors affiliated with Anthropic / Anthropic Fellows. — [arXiv HTML](https://arxiv.org/html/2601.20245)

### Inferences
- For slides, the safest message is the perception gap (measured -19% speed vs believed +20%), clearly labelled "16 experts, early-2025 tools, METR itself calls it out of date".
- "METR now shows 18% speedup" would be wrong: the CI includes zero, the subgroup is 10 people, and METR disowns the estimate.
- None of these studies is about Angular or frontend work specifically.

### Gaps
- Google enterprise RCT ([arXiv 2410.12944](https://arxiv.org/pdf/2410.12944v1), 96 engineers) excluded: published October 2024.
- Microsoft/Accenture/Fortune-100 field experiments (Cui et al., the often-quoted 26% more tasks) excluded: they test Copilot autocomplete from the pre-2025 period (NBER 35275 describes Cui et al. as the same tool in the same period as its 2022 autocomplete cohort; [NBER PDF](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf)). I did not open the original.
- METR published a 30 Nov 2026 pilot on a [fixed research task](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/) (model vs model, not statistically significant) and a 5 Nov 2026 [self-report-based assessment of Anthropic](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/). **Seen only in search snippets**; neither is about typical software development.

## What do large telemetry and survey studies say (DORA, DX, Faros, GitClear, Stack Overflow, JetBrains)?

### Takeaway
Surveys report that most developers feel more productive (DORA: more than 80%, often only "slightly"). Vendor telemetry shows more throughput alongside more instability, review load and churn, and the size of the gain ranges widely (DX: +7.76% median PR throughput through Feb 2026).

### Cited Findings

**DORA 2025, State of AI-assisted Software Development (Google Cloud) [S, survey; correlational]**
- Nearly 5,000 technology professionals, survey 13 June-21 July 2025, published 23 Sep 2025. — [report PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf), [Google blog](https://blog.google/technology/developers/dora-report-2025/)
- Quote (verified): "More than 80% of this year's survey respondents report a perception that AI has increased their productivity. Although more than 40% report that their productivity has increased only “slightly,” fewer than 10% of respondents perceive AI contributing to any decrease in their productivity." — [report PDF, p. 30](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- 90% use AI at work; 59% perceive a positive effect on code quality; 30% report little to no trust in AI-generated code. — [report PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- Quote (verified): "AI adoption now improves software delivery throughput, a key shift from last year. However, it still increases delivery instability." — [report PDF, p. 4](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- Agents (mid-2025): 61% of respondents reported "never" interacting with AI in agentic mode. — [report PDF, p. 29](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- Median 2 hours per day working with AI. — [Google blog](https://blog.google/technology/developers/dora-report-2025/)
- Limitations/conflict: self-reported, associations rather than causal proof ("increases" is the report's wording); Google sells AI tools.

**DORA 2026, ROI of AI-assisted Software Development**
- The [report landing page](https://dora.dev/ai/roi/report/) (last updated 22 Apr 2026) presents no measured data. Secondary coverage says the ROI figures (e.g. 39% ROI) are an illustrative calculation ([InfoQ](https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/), **search snippet only**). Do not put them on slides as findings.

**DX longitudinal analysis [M, vendor telemetry]**
- Quote (verified): "DX analyzed PR throughput from November 2024 to February 2026 across a sample of more than 400 companies where AI adoption rose sharply. During the study period, AI tool usage increased by an average of 65%, while median PR throughput increased by an average 7.76%." — [DX report](https://getdx.com/report/ai-and-engineering-velocity-a-longitudinal-analysis/)
- Quote (verified): "For most organizations, a 5–15% throughput gain is what the current generation of AI coding tools is delivering." — [DX report](https://getdx.com/report/ai-and-engineering-velocity-a-longitudinal-analysis/)
- **FLAG:** window starts Nov 2024. Publication date not stated (©2026). PR count is a proxy; DX sells measurement tooling; not causal.

**DX 2026 benchmarks [mixed]**
- Verified quotes: "PR Throughput (systems-based) increased by nearly 20%"; "Defect ratio (systems-based) improved by 16.9%"; "AI time savings (self-reported) increased by 60%, from 3.9 to 6.2 hours per developer per week." — [DX blog, last updated 21 Jul 2026](https://getdx.com/blog/2026-dx-benchmarks-are-now-available/)
- Compares 2025 and 2026 benchmark datasets (DX customers plus research panel; segments of at least 30,000 individuals and/or 200 organizations). Exact collection dates and total N not stated. The hours-saved figure is self-reported. — [DX blog](https://getdx.com/blog/2026-dx-benchmarks-are-now-available/)

**Faros AI Engineering Report 2026, "Acceleration Whiplash" [M, vendor telemetry]**
- 22,000 developers, 4,000+ teams, "two years of telemetry", compares each organization's lowest vs highest AI adoption periods. Published 12 Apr 2026 (metadata: modified 26 Oct 2026). — [Faros](https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways)
- Verified quotes: "Epics completed per developer are up 66%. Task throughput per developer is up 33.7%. PR merge rate per developer is up 16.2%." — [Faros](https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways)
- Verified quotes: "The incidents-to-PR ratio is up 242.7% as teams move from low to high AI adoption."; code churn "has increased 861% under high AI adoption"; "Pull requests merged without any review, human or agentic, are up 31.3%."; bugs per developer rose to +54% (vs +9% in the 2025 report). — [Faros](https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways)
- Median time in review +441.5%, average time in review +199.6%, median time to first review +156.6%. — [Faros](https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways)
- **FLAG:** exact start/end dates not stated; "two years" before April 2026 would include 2024 data. Correlational, population selection not described, vendor sells engineering analytics. The incidents figure is a ratio, not a probability.

**GitClear, "The Maintainability Gap" 2026 [M, vendor code analysis]**
- 623 million analyzed code changes, 2023-2026 (2026 year-to-date). — [GitClear](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)
- Code block duplication +81% vs 2023 (40.3 to 73.0 per million changed lines); moved/refactored code -70% (21% in 2022 to 3.8% in 2026 YTD); within-commit copy/paste +41%; two-week churn +15%; error-masking constructs +47%. — [GitClear](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)
- Productivity (verified quote, referring to January 2026 research): "heavy AI users out-produce non-users by 4–10x, but most of that gap pre-dated AI — compared to their past selves, heavy AI users enjoyed a more modest 25% velocity gain." — [GitClear](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)
- **FLAG:** baselines are 2022/2023, so excluded for slides under the 2025/2026 rule unless labelled. Publication date and developer/repo count not on the page. Time trends, not attributable to AI by design. The January 2026 report itself was not opened.

**Stack Overflow Developer Survey 2026 [S]**
- 30,903 valid responses, 169 countries, 23 June-5 Aug 2026 ([methodology](https://survey.stackoverflow.co/2026/methodology)); results announced 6 Oct 2026 ([blog](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/)).
- Quote (verified): "The overwhelming majority of respondents now use coding assistants and agents daily (73%)". The base is users of these tools, not all respondents ([blog](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/)). — [AI section](https://survey.stackoverflow.co/2026/ai)
- Quote (verified): "48% indicate they trust AI when they can easily validate the answers and only 16% extend that trust to most tasks that are not important work decisions." — [AI section](https://survey.stackoverflow.co/2026/ai)
- Trust for many tasks including important decisions: 7% (n = 14,304). — [AI data](https://survey.stackoverflow.co/2026/ai/data)
- Coding agents named: Claude Code 66%, GitHub Copilot 59% (among agent respondents). — [AI section](https://survey.stackoverflow.co/2026/ai)
- Limitations: self-selected sample recruited via Stack Overflow's own channels.

**JetBrains State of Developer Ecosystem 2026 [S]**
- All via secondary press (SD Times, 24 Nov 2026, verified against that article): "more than half of respondents use coding agents in more than 60% of their work tasks, 58% also said they are spending more time reviewing that code, and 42% said they are spending more time correcting or rewriting the code"; "Nearly three-quarters of developers who regularly use AI for coding and development report increased productivity." — [SD Times](https://sdtimes.com/softwaredev/state-of-developer-ecosystem-report-2026/)
- Fieldwork May-July 2026 and 15,000+ professional developers: **search snippet only**; another snippet says 28,945. Primary post (https://blog.jetbrains.com/research/2026/11/state-of-developer-ecosystem-2026/) returned HTTP 403 and was not read. Vendor sells IDEs and agents.

### Inferences
- "Felt gain" and "measured org-level gain" differ: more than 80% perceive higher productivity (DORA), 3x median self-reported speed (METR survey), versus about 8% median PR throughput gain (DX longitudinal). Populations and metrics differ, so show them side by side, not as one comparison.
- The recurring theme across DORA, Faros and JetBrains is that the bottleneck moves to review, rework and stability.

### Gaps
- Stack Overflow 2026: no productivity-impact figure found on the AI pages I read. Third-party "69% of agent users report higher productivity" is unverified; do not use.
- DX quarterly Q2/Q3 2026 figures (e.g. throughput +75.5%, 52% AI-authored code) appear only in third-party blogs (**snippets**); not used.
- No frontend- or Angular-specific productivity figure found in any source.

## Which results concern coding agents (not just autocomplete)?

### Takeaway
Agent studies show large increases in activity (commits, lines of code, PRs) that shrink sharply further downstream (releases), and quality or complexity costs in some settings. One 2026 preprint finds that better benchmark models did not raise merge rates or merged PRs. All of these are quasi-experimental or observational, not RCTs.

### Cited Findings

**E. Demirer, Musolff, Yang, NBER WP 35275 [Q, matched event study][M]**
- May 2026, revised September 2026; not peer-reviewed. — [NBER](https://www.nber.org/papers/w35275)
- Quote (verified, abstract): "autocomplete, interactive coding agents, and autonomous coding agents each significantly increase coding activity (“commits”), with respective cumulative effects of 30%, 180%, and 240%. These gains, however, attenuate sharply across the production hierarchy: the 240% cumulative effect falls to 80% for the number of projects, and to 30% for actual releases." — [NBER PDF](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf)
- Quote (verified): "Sync agents raise lines of code by 958% and pull requests by 86%, but releases by only 20%." (Sync = local agents such as Claude Code or Copilot agent mode.) — [NBER PDF](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf)
- Cumulative multipliers in Figure 1 (all three generations): lines of code 25.5x, commits 3.4x, PRs 2.7x, releases 1.3x. — [NBER PDF](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf)
- Quote (verified): after adopting sync agents, developers "add 7.0 times as many lines of code but delete 12.2 times as many". — [NBER PDF](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf)
- Sample: more than 500,000 GitHub developers (521,329 adopters after filters) plus Microsoft Copilot telemetry. GitHub histories Jan 2020-May 2026; Copilot usage Apr-Dec 2025; agent adoptions in calendar 2025. — [NBER PDF](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf)
- **FLAG:** the autocomplete cohort adopted in **2022**, so the 30% autocomplete figure is out of scope and the "cumulative" 180%/240% build on it. Controls are drawn from one year earlier. Prefer the sync-agent numbers (2025 adoptions), noting their 2024 control baseline.
- Limitations: public open-source activity only, little enterprise coverage. Conflict: two authors are paid Microsoft research consultants (former Microsoft postdocs). — [NBER PDF](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf), [NBER page](https://www.nber.org/papers/w35275)
- The paper says firm-level studies find smaller effects: agent adoption raises commits or merges by 20% and 39% (Chen and Stratton 2026; Sarkar 2026). **Cited second-hand.** — [NBER PDF](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf)

**F. Microsoft command-line agents (Claude Code, Copilot CLI) [Q][M]**
- Quote (verified): "adopters merged roughly 24% more pull requests than they would have otherwise." — [arXiv 2607.01418](https://arxiv.org/html/2607.01418v1)
- CausalImpact estimate +24.0% PRs per engineer per day, 95% CI +14.5% to +33.7%; within-engineer weeks with 5+ tool-use days +50.1% vs zero-use weeks (association). — [arXiv 2607.01418](https://arxiv.org/html/2607.01418v1)
- Population: "tens of thousands" of Microsoft engineers (exact N not reported). Rollout window 5 Jan-29 Apr 2026, pre-period from 1 Oct 2025 (a second analysis uses a pre-period from 1 Oct 2024, **flag**). Submitted 1 Jul 2026, preprint. — [arXiv 2607.01418](https://arxiv.org/html/2607.01418v1)
- Limitations: self-selected adopters, one company; quote (verified) "Merged PRs are an imperfect proxy for throughput and reward small, frequent PRs". Conflict: authors are Microsoft employees; Microsoft owns GitHub. — [arXiv 2607.01418](https://arxiv.org/html/2607.01418v1)

**G. Agarwal, He, Vasilescu (CMU): "AI IDEs or Autonomous Agents?" [Q, diff-in-diff][M]**
- Quote (verified): "large, front-loaded velocity gains only when agents are the first observable AI tool in a project; repositories with prior AI IDE usage experience minimal or short-lived throughput increases." — [arXiv 2601.13597](https://arxiv.org/abs/2601.13597)
- Quote (verified): "static-analysis warnings and cognitive complexity rising by roughly 18% and 39%" — [arXiv 2601.13597](https://arxiv.org/abs/2601.13597)
- Agent-first repos: commits +36.25%, lines added +76.59% (401 treated, 606 controls). IDE-first repos: commits +3.06%, lines -6.34% (117 treated, 73 controls). — [arXiv HTML v2](https://arxiv.org/html/2601.13597v2)
- Data: PRs parsed Jan 2024-Nov 2025 (**FLAG: includes 2024**). v1 20 Jan 2026, v2 27 Jan 2026. Open-source repos with at least 10 stars; usage intensity unmeasured; some pre-trend imbalance. — [arXiv HTML v2](https://arxiv.org/html/2601.13597v2)

**H. Hua (Harvard): "Higher-Scoring Coding Models Did Not Get More Work Done" [Q, natural experiment][M]**
- 7-day merge rate with Fable 5 access: +1.4 pp (95% CI -1.4 to +4.3). Across five model upgrades: -0.9 pp (-1.9 to +0.2). Weekly merged PRs after upgrades: +2.4% (-4.9% to +10.2%). All not significant. — [arXiv 2611.23216](https://arxiv.org/html/2611.23216)
- 297 treated vs 8,908 control developers (19-day suspension, 12 June-1 July 2026); upgrade analysis 1,208 developers, 15,442 PRs; PR windows 20 Nov 2025-5 Oct 2026. Public GitHub Claude Code PRs. Preprint dated 17 Nov 2026, single author. — [arXiv 2611.23216](https://arxiv.org/html/2611.23216)
- Limitations: only PRs naming the model (about 1% of merged Claude Code PRs), nearly all self-merged, short window. It compares models with each other, **not AI vs no AI**. — [arXiv 2611.23216](https://arxiv.org/html/2611.23216)

**I. Cursor agent study (Sarkar, University of Chicago) [Q][M, vendor-published]**
- Quote (verified): "the rate of merged PRs increased by 39% relative to time trends in the baseline group." PR revert rate unchanged, bugfix rate slightly down. Tens of thousands of users. — [Cursor blog, 11 Nov 2025](https://cursor.com/blog/productivity)
- **FLAG: data collection period not stated on the page** and may include 2024. The paper was not opened. Published by the vendor. Do not use on slides without checking the period.

### Inferences
- Best single slide chart: NBER attenuation, sync agents: lines of code +958%, PRs +86%, releases +20%. It shows measured agent effects and why code volume is not delivered value.
- Corporate setting counterpoint: Microsoft +24% merged PRs (early 2026), with vendor and self-selection caveats.
- Agent results are mostly PR/commit/LOC counts. None measures time-to-working-feature or business value, and none is a randomized agent trial.

### Gaps
- No RCT of coding agents (vs no AI) with 2025/2026 data beyond METR's compromised follow-up was found; the search was not exhaustive.
- Chen and Stratton (2026) was not located in primary form.
- Longitudinal study [arXiv 2605.23135](https://arxiv.org/html/2605.23135) surfaced in search but was not opened.
