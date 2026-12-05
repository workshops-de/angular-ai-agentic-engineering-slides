# Adoption of and trust in AI tools among software developers (2025-2026)

Research date: 2026-12-05.

Verification labels used below:
- **[PDF]** text extracted directly from the original PDF. Quotes are exact apart from line breaks.
- **[PAGE]** original page opened with a fetch tool that summarizes through a small model. Numbers come from the original, but spot-check quotes before putting them on a slide.
- **[SECONDARY]** opened, but not the primary source.
- **[SNIPPET]** seen only in search results. Do not put on a slide without checking.

blog.jetbrains.com and adtmag.com refused automated fetches (HTTP 403), so JetBrains 2026 is [SNIPPET] only. These pages can be opened by hand in a browser.

## Adoption, daily use and coding agent use

### Takeaway
General AI use is the majority case in every survey opened (about 80-90%), but "daily use" and "agent use" differ strongly by question, base and year. The newest large primary numbers are Stack Overflow 2026 (fielded June-August 2026) and Octoverse 2026.

### Cited Findings

**Stack Overflow Developer Survey 2025**
- Meta: fielded May 29 - June 23, 2025; 49,009 responses used, 177 countries; recruited mainly through Stack Overflow channels. Stated limitation: "highly-engaged users on Stack Overflow were more likely to notice the prompts to take the survey." [PAGE] — [Methodology](https://survey.stackoverflow.co/2025/methodology)
- Press release dated July 29, 2025: "84% saying they use or plan to use AI tools in their development process" (2024: 76%). [PAGE] — [Press release](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/)
- "Do you currently use AI tools in your development process?" n=33,662, all respondents: daily 47.1%, weekly 17.7%, monthly or infrequently 13.7%, no but plan to 5.3%, no and don't plan to 16.2%. Professional developers: daily 50.6%, weekly 17.4%, monthly 12.8%. [PAGE] — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)
- "Are you using AI agents in your work (development or otherwise)?" n=31,877: daily 14.1%, weekly 9%, monthly 7.8%, no but plan to 17.4%, "No, I use AI exclusively in copilot/autocomplete mode" 13.8%, no and don't plan to 37.9%. Professional developers daily: 14.9%. [PAGE] — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)

**Stack Overflow Developer Survey 2026**
- Meta: responses "June 23, 2026 through August 5, 2026"; 39,266 rows, 30,903 valid; 169 countries; promoted on stackoverflow.com, the blog and an opt-in email list. [PAGE] — [Methodology](https://survey.stackoverflow.co/2026/methodology). Press release dated October 6, 2026. [PAGE] — [Press release](https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional/)
- "Do you currently use AI tools or AI agents in your role at work?" n=17,464 (multi-select): AI coding assistants or coding agents 65.9%, general-purpose AI chat tools 62.5%, AI agents or automated workflows 26.2%, internal AI tools 17.8%, "I don't use AI tools" 17.2%. [PAGE] — [AI data 2026](https://survey.stackoverflow.co/2026/ai/data)
- "How often do you use each of these AI tools or AI agents in your role at work?" (n=14,478; base = users of each tool type): coding assistants/agents daily 73.0%, weekly 20.1%; chat tools daily 65.6%; agents/automated workflows daily 63.1%. [PAGE] — [AI data 2026](https://survey.stackoverflow.co/2026/ai/data)
- "How much of your workday do you use AI tools to help you work?" n=10,926: 4+ hours 30.9%, 2-4 hours 24.1%, 1-2 hours 25.3%, <1 hour every day 12.2%, <1 hour not every day 7.0%, none 0.5%. [PAGE] — [AI data 2026](https://survey.stackoverflow.co/2026/ai/data)
- "Have you used any of the following coding agents or assistants in the past year?" n=12,255: Claude Code 65.5%, GitHub Copilot 58.7%, OpenAI Codex 29.5%, Cursor 25.5%, Google Antigravity 16.0%. Base is people who named at least one tool, and the question mixes agents and assistants. [PAGE] — [AI data 2026](https://survey.stackoverflow.co/2026/ai/data)
- "When you receive an AI-generated answer for a development task, what do you usually do before using it?" n=13,162, multi-select: run it locally 76.5%, compare against codebase context 63.9%, inspect tests/security implications 53.0%, read official docs 38.0%, use as-is 9.6%. [PAGE] — [AI data 2026](https://survey.stackoverflow.co/2026/ai/data)
- "Which parts of your workflow are you currently integrating into AI or using AI agents to accomplish?" n=12,547, "current use": generating code in a familiar area 69.3%, debugging/refactoring 63.8%, writing or improving tests 58.1%, code review 40.5%, deploying/operating production 19.9%. [PAGE] — [AI data 2026](https://survey.stackoverflow.co/2026/ai/data)

**DORA 2025, State of AI-assisted Software Development (published September 23, 2025)**
- Meta: "a global survey conducted between June 13 and July 21, 2025"; "a total of 4,867 respondents". [PDF] — [Report PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf); date from [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/)
- "The majority of survey respondents (90%) use AI as part of their work and believe (more than 80%) it has increased their productivity." [PDF] — [Report](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf). Question: "Do you currently use AI tools as part of your work?" (Yes/No). [PAGE] — [Questions](https://dora.dev/research/2025/questions/)
- Google calls this "a 14% increase from last year". [PAGE] — [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/)
- "Survey respondents report spending a median of two hours of their most recent workday interacting with AI". [PDF] — [Report, p. 25](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- Reflexive use ("In the last three months, when you encountered a problem to solve or a task to complete at work, how frequently did you use AI?"): always 7%, most of the time 27%, about half 26%, sometimes 39%, never 1% (AI users). [PDF] — same report, p. 26
- Reliance: "Only 5% of AI users in our sample report relying on AI at work “not at all”, while 65% report relying on AI a “moderate amount” (37%), “a lot” (20%), or a “great deal” (8%)." [PDF] — p. 27
- Agent mode: "a majority (61%) of respondents reporting “never” interacting with AI tools in an agentic mode." Definition: "Agent mode: AI autonomously operating in the background, possibly making changes without direct oversight". [PDF] — p. 29
- Population: median age 41; roles include engineering managers, so this is "technology professionals", not only developers. Countries: US 29%, UK 14%, India 7%, Germany 6%. Recruitment was organic (including snowball sampling) plus panel. [PDF] — same report, pp. 103-111 and methodology

**JetBrains Developer Ecosystem 2025 (published October 2025)**
- Meta: April-June 2025; 24,534 developers, 194 countries; weighted by region, employment, languages and JetBrains usage. Stated limitation: "Despite these measures, some bias is likely present". [PAGE] — [Methodology](https://lp.jetbrains.com/developer-ecosystem-2025-methedology/)
- "85 percent use AI coding tools" (The Register, October 21, 2025). [SECONDARY] — [The Register](https://www.theregister.com/2025/10/21/massive_jetbrains_dev_survey). Original wording is reported as "regularly use AI tools for coding"; the [primary page](https://devecosystem-2025.jetbrains.com/artificial-intelligence) loaded without the percentage values.
- 62% rely on at least one AI coding assistant, agent or code editor. [SNIPPET] — [daily.dev](https://app.daily.dev/posts/the-state-of-developer-ecosystem-2025-coding-in-the-age-of-ai-new-productivity-metrics-and-changi-basmjrpk0)

**JetBrains 2026 (all [SNIPPET])**
- Fielded May-July 2026: 90% of professional developers use AI coding agents at work at least weekly, 68% daily; sample for these figures reported as 15,000+ professional developers. — [JetBrains blog, August 2026](https://blog.jetbrains.com/research/2026/08/ai-coding-agent-adoption-2026/)
- Claude Code at work about 39% (January 2026: 18%), Copilot 21% (a year earlier: 29%), Codex 16% (January: 3%), Cursor 12%. — same URL
- Professional developers report on average about 47% of their code is fully written by agents; about 22% have over 80% agent-generated. — [JetBrains blog](https://blog.jetbrains.com/research/2026/08/how-much-code-do-developers-really-let-agents-write/)
- Total 2026 sample reported as 28,945 developers, 198 countries and regions. — [daily.dev](https://daily.dev/posts/state-of-developer-ecosystem-2026-key-findings-g6nmtabou); [Key findings post](https://blog.jetbrains.com/research/2026/11/state-of-developer-ecosystem-2026/) (not opened)

**GitHub Octoverse** (platform telemetry, not a survey)
- 2026: dated October 28, 2026, edited November 6; "The Octoverse year runs October 1, 2025 to September 30, 2026". By September 2026 "more than 40% of pull requests on GitHub started with an agent's first draft" (March: 17%). Definition: "A pull request whose first draft came from a coding agent that we can detect." Copilot monthly active users: "55% now use agentic features, up from 35% a year ago." Copilot cloud agent grew 230% year over year. [PAGE] — [Octoverse 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
- 2025: October 28, 2025 (updated February 28, 2026); data September 1, 2024 - August 31, 2025, mostly public activity. About 80% of new GitHub developers use Copilot in their first week; Copilot coding agent created over 1 million pull requests May-September 2025; TypeScript became the most used language by monthly contributors in August 2025 (2,636,006, +66.6%). [PAGE] — [Octoverse 2025](https://blog.github.com/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/)

### Inferences
- Derived, not published: SO 2025 "uses AI tools" = 47.1+17.7+13.7 = 78.5%; SO 2025 agent users = 30.9%; SO 2026 users of any AI tool = 100-17.2 = 82.8%.
- SO 2026 "73% daily" must be labelled "of those who use coding assistants/agents", not "73% of developers".
- DORA 2025 agent figures (mid-2025) are probably outdated relative to the 2026 agent numbers and are useful mainly as a "before" picture; the definitions differ, so no trend line.
- Octoverse is vendor data from a company selling Copilot; "agent-started" depends on what GitHub can detect.

### Gaps
- DORA 2026: no 2026 annual report found. A vendor article (September 4, 2026) states "there will be no 2026 State of AI-assisted Software Development report" [SECONDARY] — [Waydev](https://waydev.co/dora-pauses-the-annual-survey/). No primary announcement found; [dora.dev/survey](https://dora.dev/survey/) still mentions waiting for a 2026 survey (possibly stale). DORA published a model-based ROI report in 2026 instead [SNIPPET] — [InfoQ](https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/).
- JetBrains 2026 question wording, weighting and regional values could not be verified.

## Sentiment and trust

### Takeaway
High use coexists with limited trust: in 2025 more Stack Overflow respondents distrusted (about 46%) than trusted (about 33%) AI accuracy, and DORA found only 24% with a lot of trust. In 2026, only 6.6% of Stack Overflow respondents trust AI output for many tasks including important work decisions.

### Cited Findings

**Stack Overflow 2025** (survey May 29 - June 23, 2025; published July 29, 2025)
- "How much do you trust the accuracy of the output from AI tools as part of your development workflow?" n=33,244: highly trust 3.1%, somewhat trust 29.6%, somewhat distrust 26.1%, highly distrust 19.6%. Professional developers (n=25,701): 2.7 / 29.6 / 26.3 / 19.7%. [PAGE, wording and values also checked in raw HTML] — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)
- Exact page quote: "More developers actively distrust the accuracy of AI tools (46%) than trust it (33%), and only a fraction (3%) report "highly trusting" the output." — same URL. The four published options sum to 78.4%; the remaining 21.6% is not shown (presumably a neutral option).
- Press release: 46% don't trust the accuracy, "a significant increase from 31% last year." [PAGE] — [Press release](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/)
- "How favorable is your stance on using AI tools as part of your development workflow?" n=33,412: very favorable 22.9%, favorable 36.8%, indifferent 17.6%, unsure 2.3%, unfavorable 10.8%, very unfavorable 9.6%. [PAGE] — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)
- "When using AI tools, which of the following problems or frustrations have you encountered? Select all that apply." n=31,476: "AI solutions that are almost right, but not quite" 66%; "Debugging AI-generated code is more time-consuming" 45.2%; less confident in own problem-solving 20%; hard to understand how or why the code works 16.3%. [PAGE] — same URL

**Stack Overflow 2026** (survey June 23 - August 5, 2026; published October 6, 2026)
- "How much do you trust the output from AI tools or AI agents as part of your workflow?" single select, n=14,304: "I trust it when I can easily verify the output" 48.0% (6,872); many tasks but not important work decisions 16.3%; low-risk work tasks only 16.3%; "I do not trust it for most work tasks" 12.3%; "I trust it for many tasks, including important work decisions" 6.6% (949); not sure / don't use 0.5%. [PAGE] — [Trust data 2026](https://survey.stackoverflow.co/2026/ai/data/ai-trust)
- "How would you describe your attitude toward using AI tools or agents as part of your work?" n=14,428: very favorable 31.6%, somewhat favorable 30.4%, neutral 15.3%, somewhat unfavorable 14.6%, very unfavorable 6.9%, not sure 1.2%. Favorable total 62%; by experience 1-5 years 53%, 16+ years 69%. [PAGE] — [Sentiment data 2026](https://survey.stackoverflow.co/2026/ai/data/ai-sentiment)
- "How well do the AI tools or AI agents you use in your development workflow handle complex tasks?" n=14,341: very well 16.0%, good but not great 38.8%, neither 14.4%, bad 16.0%, very poor 8.0%, don't use/know 6.9%. [PAGE] — [AI data 2026](https://survey.stackoverflow.co/2026/ai/data)

**DORA 2025** (June 13 - July 21, 2025; n=4,867 total)
- Question: "In the last 3 months, how much did you trust the quality of AI-generated output at work?" [PAGE] — [Questions](https://dora.dev/research/2025/questions/)
- Results: a great deal 4%, a lot 20%, somewhat 46%, a little 23%, not at all 7%. "a clear majority of respondents (70%) expressing some degree of confidence in its quality. This includes nearly a quarter of respondents (24%) who report having "a great deal" or "a lot" of trust." [PDF] — [Report, p. 31](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- Executive summary: "a notable portion (30%) currently report little to no trust in the code generated by AI". [PDF] — p. 4. Note the executive summary says "code" while the question and chart say "AI-generated output".
- Google's announcement: 30% is "a slightly lower percentage than last year"; 59% report a positive influence of AI on code quality. [PAGE] — [Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report), [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/)
- Delivery: "AI adoption does continue to have a negative relationship with software delivery stability", while the relationship with throughput turned positive. Correlational. [PAGE] — [Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)

### Inferences
- DORA's "30% little or no trust" and "70% some trust" are the same data framed two ways ("somewhat" 46% is counted as trust). A slide should show the five-point distribution or name the cut.
- DORA's and Stack Overflow's trust figures measure different things (quality of output vs. accuracy vs. conditions for trust) and should not be averaged or compared.

### Gaps
- No JetBrains trust figure verified. A "29% trust AI outputs, down from 40% in 2024" claim circulates in blogs attributed to a January 2026 JetBrains AI Pulse survey; unverified, origin unclear, do not use.
- A JetBrains post "Dynamics of Sentiment and Attitudes Toward AI Among Developers" (October 2026) exists but returned 403: [link](https://blog.jetbrains.com/research/2026/10/dynamics-of-sentiment-and-attitudes-toward-ai-among-developers/). Worth reading by hand.

## Change from 2025 to 2026 and comparability

### Takeaway
Stack Overflow's 2025 and 2026 trust numbers are **not comparable**: the question and the answer options were replaced. Sentiment and adoption questions also changed, so no "trust rose/fell from 2025 to 2026" claim is supportable from this source.

### Cited Findings
- Trust 2025: "How much do you trust the accuracy of the output from AI tools as part of your development workflow?" with trust/distrust levels. — [SO 2025](https://survey.stackoverflow.co/2025/ai). Trust 2026: "How much do you trust the output from AI tools or AI agents as part of your workflow?" with conditions and task scope. — [SO 2026](https://survey.stackoverflow.co/2026/ai/data/ai-trust)
- Sentiment 2025: "How favorable is your stance..." with "Indifferent". 2026: "How would you describe your attitude..." now including agents, with "Neutral" and "Somewhat" options. — [SO 2025](https://survey.stackoverflow.co/2025/ai), [SO 2026](https://survey.stackoverflow.co/2026/ai/data/ai-sentiment)
- Adoption 2025 was a frequency question; 2026 is a multi-select of tool types followed by a separate frequency question. — [SO 2025](https://survey.stackoverflow.co/2025/ai), [SO 2026](https://survey.stackoverflow.co/2026/ai/data)
- The 2026 pages opened show no 2025 comparison for AI questions. — [SO 2026 AI](https://survey.stackoverflow.co/2026/ai)
- 2024 to 2025 (comparable per Stack Overflow's own reporting): distrust 31% to 46%. — [Press release](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/). Favorable sentiment 72% (2024) to 59.7% (2025) [SNIPPET] — [Stack Overflow blog](https://stackoverflow.blog/2025/07/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/)
- Year-over-year series that do exist: State of JavaScript AI-generated code share 20% to 29% (see next section); State of Web Dev AI median 54% to 63%; Octoverse Copilot agentic features 35% to 55%.

### Inferences
- Derived favorable totals are 59.7% (2025) and 62.0% (2026). Showing these as "slightly more positive" would be misleading because of the changed wording and scale.
- The press release headline "Positive Sentiment Towards AI, but Trust Remains Conditional" is a 2026 snapshot, not a measured change.
- Sample also shrank (49,009 to 30,903), so composition may differ; Stack Overflow's recruitment is self-selected in both years.

### Gaps
- Whether DORA or JetBrains trust changed in 2026 could not be established (no DORA 2026 survey; JetBrains pages refused).

## Web/Angular developers and Germany/Europe

### Takeaway
No Angular-specific AI adoption or trust data was found. The best web-developer sources are State of JavaScript 2025 and State of Web Dev AI 2026 (both self-selected); Germany/Europe data is thin.

### Cited Findings

**State of JavaScript 2025** (conducted November 2025, published February 2026 per [InfoQ](https://www.infoq.com/news/2026/03/state-of-js-survey-2025) [SECONDARY])
- "What proportion of the code you produce is AI-generated?" n=10,770, median 25%; share reported as rising from 20% to 29% year over year. Bucket counts: 0%: 1,126; 12.5%: 3,224; 25%: 2,783; 37.5%: 1,090; 50%: 1,153; 62.5%: 557; 75%: 627; 87.5%: 187; 100%: 23. [PAGE] — [Usage](https://2025.stateofjs.com/en-US/usage/)
- Tool usage: Claude 22% to 44%, Cursor 11% to 26%, ChatGPT 68% to 60%. [SECONDARY] — [InfoQ](https://www.infoq.com/news/2026/03/state-of-js-survey-2025)

**State of Web Dev AI 2026** (Devographics; April 8 - May 8, 2026; 7,258 developers) — [Overview](https://2026.stateofai.dev/en-US/)
- Stated limitation: open surveys carry "inherent selection bias"; an AI survey likely attracts people who already use and care about AI. [PAGE] — same URL
- "What proportion of the code you produce is AI-generated?" n=6,420, median 63% (2025: 54%); 532 answered 0%, 498 answered 100%. [PAGE] — [Usage](https://2026.stateofai.dev/en-US/usage/)
- "How frequently do you use AI tools to generate or refactor code?" n=6,401; 61% cited as using AI for code generation daily. [PAGE] — same URL
- "What are the main reasons that require you to refactor AI-generated code?" n=5,457, multi-select: poor code style 3,197; hallucination and inaccuracies 3,121; poor readability 2,816; excessive repetition 2,543; faulty code 2,336. [PAGE] — same URL
- "What kind of code do you generate using AI tools?" n=6,281: helper functions 4,715; frontend components 4,434; tests 4,416. [PAGE] — same URL
- Other write-ups quote "28% to 54%" for AI-generated code from this survey [SNIPPET] — [DEV Community](https://dev.to/sachagreif/the-most-concerning-ai-risk-of-2026-3m0d). This differs from the page's median 54% to 63%, probably mean vs. median; check before use.

**State of Devs 2026** (Devographics; period not stated)
- AI-generated code share n=4,846, median 63%; "AI tools have had a positive impact overall on my mental state": about 46% disagree or strongly disagree, about 23% agree (n=4,855). No trust question. [PAGE] — [AI section](https://2026.stateofdevs.com/en-US/ai/)

**Germany / Europe**
- GitHub: Germany has 6.30 million developers on GitHub (September 2026), eighth in the country table, fifth by pushes to public repositories. Not an AI metric. [PAGE] — [Octoverse 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
- JetBrains 2026: about 16% of developers in Europe and the UK generate over 80% of code with agents; East Asia about twice that. [SNIPPET] — [JetBrains blog](https://blog.jetbrains.com/research/2026/08/how-much-code-do-developers-really-let-agents-write/)
- Stack Overflow 2025 Germany: a search summary gave 22% trust and 42% distrust for Germany. [SNIPPET, source page unidentified; do not use unless confirmed in the public SO dataset]

### Inferences
- State of JS/Web Dev AI numbers can be presented to Angular developers as "web/JavaScript developers", not as Angular developers; the two medians (25% vs. 63%) show how strongly an AI-themed survey's audience differs from a general JavaScript audience (timing, Nov 2025 vs. April-May 2026, also contributes).
- Slide-safe headline set: SO 2026 trust distribution (6.6% / 48%); DORA 2025 90% use vs. 24% high trust; SO 2025 66% "almost right, but not quite"; State of JS 2025 median 25% AI-generated code.

### Gaps
- No "State of Angular" or Angular team survey with AI results found in two searches.
- No developer-specific German trust/adoption study from 2025-2026 verified (Bitkom hits were company- or population-level and not opened).
- Germany breakdowns for SO 2025/2026 would require analysing the public raw data.
