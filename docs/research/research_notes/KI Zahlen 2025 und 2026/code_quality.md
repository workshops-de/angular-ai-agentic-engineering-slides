# Effects of AI coding tools on code quality, stability, security and maintainability (publications 2025-2026; as of 2026-12-05)

How to read the flags used below:
- **[OK]** data collection and publication both fall in 2025/2026.
- **[OLD-DATA]** published 2025/2026, but the data window or baseline reaches into 2024 or earlier. Usable only with that note on the slide.
- **[WINDOW?]** the opened source does not state the collection period.
- **[SNIPPET]** seen only in search-result summaries; original not opened. Do not put on slides without checking.
- **MEASURED** = telemetry, repository mining, static analysis or experiment. **SELF-REPORT** = survey.
- Quotes were taken from the page or PDF text. Ligature and whitespace artefacts from PDF extraction were normalised.

## 1. Defects, delivery instability, rework, churn, duplication, review load, technical debt

### Takeaway
Sources that look at what happens after code is written mostly find more instability, more static-analysis warnings and complexity, and heavier review load alongside higher output. Magnitudes differ by an order of magnitude between vendor telemetry (Faros: incidents per PR +242.7%) and peer-style causal studies (warnings about +18% to +30%, complexity about +35% to +42%), and almost none of it proves causation for a given team.

### Cited Findings

#### DORA 2025, "State of AI-assisted Software Development" [OK] SELF-REPORT
- Publisher: Google Cloud / DORA. Published 2025-09-23 per [Google's announcement](https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/). Sample: "survey responses from nearly 5,000 technology professionals from around the world", plus more than 100 hours of qualitative data (interviews ran July 2024 to July 2025). — [DORA 2025 PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- Survey fieldwork June 13 to July 21, 2025 **[SNIPPET]** (search summary; the dates did not appear in the extracted PDF text). — [Google Cloud announcement](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
- Instability, exact quote (executive summary, p.4): "However, it still increases delivery instability." The sentence follows the statement that AI adoption now improves delivery throughput. — [DORA 2025 PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- DORA's own restatement (published 2026-03-10): "higher AI adoption is associated with an increase in both" software delivery throughput and software delivery instability. — [DORA, Balancing AI tensions](https://dora.dev/insights/balancing-ai-tensions/)
- Same 2026-03-10 article: thematic analysis of 1,110 open-ended responses from Google engineers (Q3 2025). It reports higher reviewer cognitive load; one engineer: "Reviewing [another's] code is so much harder than writing it." Qualitative, Google-internal. — [DORA](https://dora.dev/insights/balancing-ai-tensions/)
- Limitations: correlational survey model, effects reported as standardized estimates with 89% credible intervals; no percentage figure for the instability increase was found in the extracted text. Google sells AI coding tools (conflict of interest). — [DORA 2025 PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)

#### Faros AI, "AI Engineering Report 2026: The Acceleration Whiplash" [OLD-DATA] MEASURED (vendor)
- Analysis "as of March 2026"; PDF created 2026-04-09. Sample: 22,000 developers, 4,000+ teams on the Faros platform, "approximately two years of telemetry data" (so the window reaches back to about 2024). — [Faros PDF](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf)
- Method: per team, percent change "between the two quarters of lowest AI adoption and the two quarters of highest AI adoption within the observation period"; Spearman rank correlation; only metrics with p < 0.05 and at least 6 companies reported; outliers excluded. — [Faros PDF](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf)
- Production quality: "+242.7% incidents per PR", "+57.9% monthly incidents", "+54% bugs per developer, up from +9% in our prior report", "+28.7% bugs per PR", "+12.6% percentage of reopened Jira tickets". — [Faros PDF, Finding 7](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf)
- Churn: "Code churn, defined as the ratio of lines deleted to lines added for merged code in a given quarter, has increased 861% under high AI adoption." This is not the same definition as GitClear's two-week churn. — [Faros PDF](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf)
- Review load: "+156.6% median time to first PR review", "+199.6% average time in PR review", +441.5% median time in PR review; "+25% average review comments per PR"; average PR size +51.3%; files per PR +59.7%; "31.3% more PRs are being merged without any review." — [Faros PDF](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf)
- Output on the same basis: task throughput +33.7%, epics per developer +66.2%, PR merge rate +16.2%, deployments per week -11.7% (the last from only 10% of the dataset). — [Faros PDF](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf)
- Faros says its data does not support DORA's view that strong engineering foundations protect: "Our telemetry data ... does not support that as a protective factor." — [Faros PDF](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf)
- Caveats stated by Faros: it is "cross-customer observational research"; comment counts do not distinguish human from agent comments; the 2025 and 2026 reports are "independent cross-sections", not a panel. Faros sells engineering analytics. Its landing page also rounds differently ("3X" incidents per PR, "10X" churn). — [Faros PDF](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf), [Faros page](https://www.faros.ai/research/ai-acceleration-whiplash)

#### Faros follow-up, "The Speed Trap" (page metadata date 2026-09-18) [WINDOW: "most recent 12 months"] MEASURED (vendor)
- Newer data **materially changes the April numbers**: "In April, incidents per PR were up 242.7%." / "In this dataset, they are up just 14.5%." But "Monthly incidents are up 125.4%". — [Faros blog](https://www.faros.ai/blog/ai-speed-trap-takeaways)
- PRs merged without review: "That figure has increased to 76.3%." This appears to be a relative increase (compare +31.3% earlier), not a share of all PRs; verify before use. Average PR size +71.8%; time in QA +300.6%; churn "has fallen dramatically from the extreme levels we saw during the initial adoption period". — [Faros blog](https://www.faros.ai/blog/ai-speed-trap-takeaways)

#### GitClear, "The Maintainability Gap: AI Code Quality in 2026" [OLD-DATA] MEASURED (vendor)
- Sample: "623 million analyzed changes from 2023-2026". Publication date not on the page (secondary sources say June or July 2026 **[SNIPPET]**). 2026 values are partial-year. — [GitClear](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)
- Quote: "we observe a concerning rise in within-commit copy/paste (+41%), code block duplication (+81%), error-masking constructs (+47%), and two-week code churn (+15%)." — [GitClear](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)
- Quote: "Refactoring line moves are down 70%, and long-term legacy maintenance is down 74% vs 2022 levels." Cross-file function calls down 35%. — [GitClear](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)
- Series: duplicated blocks 40.3 (2023) to 73.0 (2026 YTD) per million changed lines; copy/paste 9.4% (2022) to 15.7% (H1 2026); moved lines 21% (2022) to 3.8% (2026 YTD). A duplicated block = "regions of five or more consecutive repeated meaningful lines". — [GitClear](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)
- Limitations: a time trend, not an AI-versus-no-AI comparison; baselines are 2022/2023; the page is internally inconsistent (duplication unit "per million" vs "per thousand"; legacy baseline 2022 vs 2023; "eight" vs "seven" signals); no limitations section on the page; GitClear sells code analytics. The full PDF was not opened. — [GitClear](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)

#### Causal and mining studies (academic)
- **Agent adoption** (Agarwal et al., arXiv 2601.13597, v2 2026-01-27) [OLD-DATA: Jan 2024 to Nov 2025]. Difference-in-differences with matched controls; 401 agent-first repos (606 controls), 117 IDE-first (73 controls). Quote: "quality risks are persistent across settings, with static-analysis warnings and cognitive complexity rising by roughly 18% and 39%, indicating sustained agent-induced technical debt even when velocity advantages fade." Agent-first detail: warnings about +17.7%, cognitive complexity about +34.9%, duplicated-line density +7.9% (not significant), commits +36.3%, lines added +76.6%. Limits: open source only, intent-to-treat, some significant pre-trends, SonarQube-type proxies. — [abstract](https://arxiv.org/abs/2601.13597), [full text](https://arxiv.org/html/2601.13597)
- **Cursor adoption** (He, Miller, Agarwal, Kästner, Vasilescu, arXiv 2511.04427, v3 2026-01-26, MSR '26) [OLD-DATA: observation Jan 2024 to Aug 2025]. 806 adopting repos vs 1,380 controls; TypeScript is the most common primary language (366 of 806). Static-analysis warnings +30.26%, code complexity +41.64%, duplicate-line density +7.03% (not significant), lines added +28.58%. Quote: adoption "leads to a statistically significant, large, but transient increase in project-level development velocity, along with a substantial and persistent increase in static analysis warnings and code complexity." Limits: adoption detected via committed Cursor config files; some treated repos may use other AI tools; the paper's discussion section cites 25% complexity where its Table 2 says 41.64%. — [abstract](https://arxiv.org/abs/2511.04427), [full text](https://arxiv.org/html/2511.04427v3)
- **Debt in the wild** (Liu et al., arXiv 2603.28592, v1 2026-03-30, v3 2026-10-13) [OLD-DATA: GitHub events Jan 2024 to Mar 2026]. 302.6k AI-attributed commits, 6,299 repos (at least 100 stars), five assistants; static analysis before/after each commit; Python, JavaScript, TypeScript. Quote: "we identified 484,366 distinct issues, and that code smells are by far the most common type, accounting for 89.3% of all issues. Between 7.5% and 14.8% of each assistant's commits introduce at least one issue. More importantly, 22.7% of tracked AI-introduced issues still survive at the latest version of the repository." Limits: no human-written comparison group in the quoted results; only explicitly attributed commits; static-analysis proxies (authors' pipeline: 85.9% precision on issue validity). — [abstract](https://arxiv.org/abs/2603.28592), [full text](https://arxiv.org/html/2603.28592v3)

#### CodeRabbit, "State of AI vs Human Code Generation" (2025-12-17) [WINDOW?] MEASURED by automated review (vendor)
- 470 open-source GitHub PRs: 320 AI-co-authored, 150 human-only. Quote: "AI-authored changes produced 10.83 issues per PR, compared to 6.45 for human-only PRs" (about 1.7x). — [CodeRabbit](https://www.coderabbit.ai/blog/state-of-AI-vs-human-code-generation-report)
- Also: logic/correctness issues +75%; readability more than 3x; error handling gaps nearly 2x; security issues "up to 2.74x higher"; excessive I/O about 8x. — [CodeRabbit](https://www.coderabbit.ai/blog/state-of-AI-vs-human-code-generation-report)
- Limits (quote): "we cannot guarantee all the PRs we labelled as human authored were actually authored only by humans." Issues are detected by CodeRabbit's own taxonomy/tooling; CodeRabbit sells AI code review. Collection period not stated on the page. — [CodeRabbit](https://www.coderabbit.ai/blog/state-of-AI-vs-human-code-generation-report)

#### Stack Overflow Developer Survey 2025 [WINDOW? fieldwork dates not on the opened page] SELF-REPORT
- 66% selected the frustration "almost right, but not quite" (31,476 responses to the question); 45.2% selected "Debugging AI-generated code is more time-consuming". Trust in accuracy: 33% trust vs 46% distrust (33,244 responses). Self-selected respondents. — [Stack Overflow 2025, AI section](https://survey.stackoverflow.co/2025/ai)

### Inferences
- Most slide-safe, in order: (1) DORA 2025 "throughput up, instability still up" (large survey, no percentage); (2) the two difference-in-differences studies (warnings about +18% to +30%, complexity about +35% to +42%), labelled "open source, data partly 2024"; (3) Faros or GitClear numbers only with "vendor telemetry, correlation".
- The Faros "+242.7% incidents per PR" figure should not be shown alone: the same vendor reported +14.5% five months later. If used, show both.
- Warnings and complexity are proxies for maintainability, not measured defects or maintenance cost.

### Gaps
- No DORA 2026 annual report: secondary sources say DORA paused the 2026 annual survey (announcement dated 2026-09-03) **[SNIPPET]** ([Waydev](https://waydev.co/dora-pauses-the-annual-survey/)). DORA's April 2026 ROI report is described as model-based; its example change-failure-rate figures are illustrative, not measured, and it was not opened **[SNIPPET]** ([InfoQ](https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/)).
- The widely quoted "7.2% less delivery stability per 25% more AI adoption" is DORA **2024** research: excluded.
- No independent (non-vendor) measurement of production defect or incident rates with a proper control group was found.
- Review-load evidence is essentially vendor telemetry (Faros) plus qualitative DORA material.

## 2. Security of AI-generated code

### Takeaway
Without security instructions, a large share of generated code remains vulnerable: Veracode's October 2026 update puts the average security pass rate at 62% (about 38% of tasks vulnerable), and XSS remains very weak (mean 18% pass). An academic agent benchmark finds the gap between "works" and "secure" is even larger on real repository tasks.

### Cited Findings

#### Veracode GenAI Code Security, Fall 2026 update (2026-10-29) [OK, exact test dates not stated; October 2026 snapshot] MEASURED benchmark (vendor)
- Method: "We tested 18 models across four languages (Python, C#, JavaScript, Java) and four CWE categories (CWE-89, CWE-327, CWE-80, CWE-117)." — [Veracode](https://www.veracode.com/blog/fall-2026-genai-code-security)
- "The average security pass rate jumped from 56% to 62%." "The vulnerability rate dropped from roughly 44% to ~38%." — [Veracode](https://www.veracode.com/blog/fall-2026-genai-code-security)
- Code that passes syntax checks almost 100% of the time "still introduce[s] detectable vulnerabilities in roughly 4 out of 10 tasks when given no security-specific guidance." — [Veracode](https://www.veracode.com/blog/fall-2026-genai-code-security)
- Best: 73% (shared by Claude Opus 5.5 and GPT-6-Sol); ten models above 60%. — [Veracode](https://www.veracode.com/blog/fall-2026-genai-code-security)
- By language (July to October 2026): Python ~62% to 64.22%; C# ~58% to 59.55%; **JavaScript ~57% to 56.99%**; Java 30% to 31.00%. — [Veracode](https://www.veracode.com/blog/fall-2026-genai-code-security)
- By weakness (July to October 2026): crypto CWE-327 87% to 87.4%; SQL injection 83% to 83.7%; **XSS CWE-80 15% to 18% (mean)**; log injection 12% to 12.6%. — [Veracode](https://www.veracode.com/blog/fall-2026-genai-code-security)
- Limits: four CWE categories only; no security guidance in prompts; third-party dependencies not tested; Veracode sells application security testing. — [Veracode](https://www.veracode.com/blog/fall-2026-genai-code-security)

#### Veracode 2026 GenAI Code Security Report (2026-07-28) — superseded in part by the Fall update
- "roughly 44% of AI code generation tasks introduced a risky security vulnerability in tests. The average security pass rate across models is 56% – barely changed from 55% in the first report." — [Veracode](https://www.veracode.com/blog/2026-genai-code-security-report-ai-risk/)
- "More than 100 models" tracked over the program's snapshots **[SNIPPET]** — [Business Wire](https://www.businesswire.com/news/home/20260728207685/en/LLMs-Are-Getting-Smarter-But-Not-Safer-Veracode-2026-GenAI-Code-Security-Report-Finds-AI-Generated-Code-Security-Has-Stalled-at-56-Pass-Rate) (fetch returned HTTP 403).

#### SusVibes, "Is Vibe Coding Safe?" (arXiv 2512.03262; v1 2025-12-02, v4 2026-09-21; ICML 2026) [OK for model runs; tasks derive from older real-world commits] MEASURED benchmark (academic)
- 186 feature-request tasks from real open-source projects where humans had originally committed vulnerable code; 12 agent settings. Quote: "Although 57% of the solutions from SWE-Agent with Claude 4 Sonnet are functionally correct, only 11.8% are secure." And: security strategies such as adding vulnerability hints to the request "cannot mitigate these security issues." — [arXiv abstract](https://arxiv.org/abs/2512.03262), [PMLR v306](https://proceedings.mlr.press/v306/zhao26ax.html)
- Version warning: v2 (2026-02-16) reported 200 tasks, 61% correct, 10.5% secure. Cite the latest version. — [v2](https://arxiv.org/html/2512.03262v2)
- Limits: tasks are deliberately selected from historically vulnerable spots, so the rate is not a base rate for all AI code; security tests cover only the targeted vulnerability; model generation (Claude 4) is dated. — [v2](https://arxiv.org/html/2512.03262v2)

#### Other
- CodeRabbit: security issues "up to 2.74x higher" in AI PRs ("up to" = worst subcategory, not the average; see section 1 caveats). — [CodeRabbit](https://www.coderabbit.ai/blog/state-of-AI-vs-human-code-generation-report)
- SecureVibeBench (ACL 2026): best agent only 23.8% correct-and-secure on C/C++ memory-safety tasks **[SNIPPET]** — [ACL Anthology](https://aclanthology.org/2026.acl-long.1107.pdf)

### Inferences
- For Angular developers the XSS and JavaScript figures are the most relevant, but the Veracode test is not Angular-specific. Angular's built-in template sanitization is likely to change real-world XSS exposure; the benchmark does not measure that.
- "Security pass rate" is per benchmark task, not the share of production code that is vulnerable. Slide wording should say "of test tasks".

### Gaps
- Number of tasks and exact test dates for Veracode's Fall 2026 update are not on the page.
- No 2025/2026 measurement of vulnerability rates in AI-assisted **production** frontend code was found.

## 3. Positive evidence on quality

### Takeaway
The positive evidence is weaker than the negative: developers mostly *perceive* quality gains (59% in DORA 2025), one controlled experiment finds no maintainability harm (and no clear benefit), and observational work suggests that teams with committed AI instructions see smaller quality costs and that agent-written files do not need more maintenance in the first months.

### Cited Findings
- **DORA 2025** [OK] SELF-REPORT, n nearly 5,000: "a majority (59%) of survey respondents also observe that AI has positively impacted their code quality"; 31% call the improvement only "slight", 30% see no impact, 10% a negative impact. — [DORA PDF p.30](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- Counterweight from the same survey: 30% trust AI-generated output only "a little" (23%) or "not at all" (7%). — [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/)
- **"Echoes of AI"** (Borg et al., arXiv 2507.00788; v1 2025-07-01, v3 2026-02-26) [OLD-DATA: Oct 2024 to Jan 18, 2025, **mostly 2024**] MEASURED experiment. 151 participants, 95% professionals, Java web app; Phase 2 randomized: others evolved the code without AI. Quote: "Phase 2 revealed no significant differences in subsequent evolution with respect to completion time or code quality." Phase 1 (observational): 30.7% median reduction in completion time. Authors recommend future work on code bloat and cognitive debt. Predates agentic tools. — [abstract](https://arxiv.org/abs/2507.00788), [full text](https://arxiv.org/html/2507.00788)
- **Committed AI configuration** (arXiv 2608.25241; v2 2026-09-14; ASE '26) [OLD-DATA: re-uses the Agarwal et al. panel, Jan 2024 to Nov 2025] MEASURED, observational. 509 agent-adopting repos re-analysed by level of committed AI instructions. Quote: repos without committed AI configuration "show roughly twice the increase in cognitive complexity (+53% versus +27%) and 1.7x the increase in static-analysis warnings." Warnings: +24.1% vs +14.0%. Authors: "Because maturity is observational, correlated engineering discipline or model capability may explain part of the gap; we present these findings as hypothesis-generating". Quality still got worse in both groups. — [abstract](https://arxiv.org/abs/2608.25241), [full text](https://arxiv.org/html/2608.25241)
- **Maintenance of agent-created files** (arXiv 2605.06464, 2026-05-07; EASE 2026) [OK: PRs Dec 2024 to Jul 2025 (one month of 2024), history to 2026-01-31] MEASURED. 100 repos (>100 stars), 508 AI-generated vs 508 human files. In the first month AI-generated files had about half the commits of human files, the gap narrowing from month four; bug-fix commits 11.73% (AI) vs 16.76% (human) of commit types; 83.21% of maintenance commits on AI files were by humans. Authors warn low maintenance may reflect low use or comprehension difficulty rather than quality. — [arXiv](https://arxiv.org/html/2605.06464v1)

### Inferences
- A defensible teaching message: AI does not automatically degrade maintainability in a bounded task with competent developers, but repository-scale agent use tends to raise warnings and complexity, and written guardrails are associated with (not proven to cause) a smaller increase.
- The committed-configuration study fits a workshop on agentic engineering well (instructions files, rules, agent definitions).

### Gaps
- No 2025/2026 randomized trial showing that AI tools **improve** code quality was found among primary sources opened. Vendor RCTs from 2024 (e.g. GitHub's) fall outside the date window and were not examined.
- AI code review as a quality improver: no primary controlled evidence was researched or found.

## 4. Frontend / TypeScript / Angular specifics

### Takeaway
There is one directly relevant TypeScript finding (agents add `any` about 9x as often as humans) plus JavaScript and XSS figures from Veracode. No published 2025/2026 Angular-specific quality or security numbers were found.

### Cited Findings
- **TypeScript type safety** (arXiv 2602.17955, v1 2026-02-20, v2 2026-04-22; MSR '26) [WINDOW?: AIDev dataset snapshot accessed 2025-10-26; AIDev starts Dec 2024] MEASURED, open source. Quote: "AI agents are 9x more prone to use the 'any' keyword." Mean `any` additions per PR 2.16 (agents) vs 0.24 (humans); p about 2.33e-7, Cohen's d = 0.32 (small effect). Analysed subset after filtering: 545 agent PRs, 269 human PRs. — [abstract](https://arxiv.org/abs/2602.17955), [full text](https://arxiv.org/html/2602.17955)
- Same paper: agents also use more non-null assertions and type assertions, and more advanced type features (e.g. 5.50 to 6.74 distinct per PR by agent vs 2.66 human). Quote: agentic PRs "have 1.8x higher acceptance rates compared to humans for TypeScript" (45.8% vs 25.3%). — [full text](https://arxiv.org/html/2602.17955)
- Limits: regex plus LLM filtering (regex stage recall 0.85); agent and human PRs may address different tasks; open source only; not Angular-specific. — [full text](https://arxiv.org/html/2602.17955v1)
- **JavaScript security pass rate** 56.99% and **XSS** mean 18% (October 2026), see section 2. — [Veracode](https://www.veracode.com/blog/fall-2026-genai-code-security)
- TypeScript was the most common language in the Cursor causal study (366 of 806 repos), so its warnings/complexity results are fairly relevant to TypeScript, though not broken out by language in the figures retrieved. — [arXiv 2511.04427](https://arxiv.org/html/2511.04427v3)
- **Angular Web Codegen Scorer**: the Angular team's open-source evaluator for LLM-generated web code (build success, runtime errors, accessibility via Axe, security, best practices) **[SNIPPET]**. It is a tool, not a study; no published aggregate results were found. — [GitHub](https://github.com/angular/web-codegen-scorer), [The New Stack](https://thenewstack.io/new-open-source-tool-from-angular-scores-vibe-code-quality/)

### Inferences
- Workshop-actionable guardrails suggested by the data: forbid `any` and non-null assertions via lint rules and strict TypeScript; review `innerHTML`/`bypassSecurityTrust*` use; run SAST in CI; commit AI instruction files. These are inferences, not tested interventions in the cited studies.
- Participants could run Web Codegen Scorer themselves to produce current Angular-specific numbers.

### Gaps
- No Angular-specific study of defects, security, maintainability or accessibility of AI-generated code was found (limited search: two queries).
- Frontend accessibility, bundle size and performance effects were not covered by any opened source.
- Coverage limits of this research: full PDFs of GitClear, CodeRabbit and Veracode were not opened (web summaries only); long arXiv pages were partly read.
