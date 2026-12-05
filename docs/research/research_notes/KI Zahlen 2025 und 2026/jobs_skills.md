# AI, software developer employment and skill development (publications 2025-2026, as of 2026-12-05)

Verification tags used below:
- **[RAW]** = I read the original document text myself (downloaded PDF/HTML). Quotes are exact (line breaks and hyphenation normalised).
- **[FETCH]** = original page opened through a fetch tool that summarises with a small model. Quotes are as returned by that tool; re-check the wording on the page before putting it in quotation marks on a slide.
- **[SNIPPET]** = seen only in search results or secondary coverage. Not slide-ready.

Evidence types: **MEASUREMENT** (observed data), **SURVEY** (self-report), **EXPECTATION/FORECAST**.

## Employment: what has been measured about software developers and entry level?

### Takeaway
US payroll data show a clear relative decline for 22-25 year olds in AI-exposed jobs (19% shortfall, June 2026), with software developers aged 22-25 visibly shrinking, but no economy-wide displacement; whether AI causes it is disputed (remote work, business cycle, education). German data show more IT unemployment and far fewer entry-level postings, but neither BA, IAB nor Indeed Germany attributes this firmly to AI.

### Cited Findings

#### E1. Stanford "Canaries in the Coal Mine?" (Brynjolfsson, Chandar, Chen), revision August 2026 [RAW] MEASUREMENT
- Source: [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf); [news post, 12 Aug 2026](https://digitaleconomy.stanford.edu/news/canariesaug26/)
- Method: ADP payroll records, balanced firm panel, 3.5-5 million employees per month, full-time workers under 70; AI exposure by occupation. Data Jan 2021 (extended: 2018) to **June 2026**.
- Quote: "(1) We find no evidence of widespread, economy-wide job displacement. (2) However, employment of young workers (ages 22–25) in AI-exposed occupations now stands 19% below where it would be had it kept pace with that of their less-exposed peers; experienced workers show no comparable gap." — [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)
- Quote: "employment of 22–25-year-olds in the two most exposed quintiles fell about 11% between November 2022 and June 2026, while employment of the same age group in the three least-exposed quintiles grew about 10%." — [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)
- The gap was 15% at the July 2025 data vintage; it works "primarily through reduced hiring of young workers rather than increased separations"; declines concentrate where AI use substitutes rather than complements. — [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)
- Software developers (appendix Figure B.3, p. 62, headcount normalised to 1 in Nov 2022, through mid-2026). **Values read by me from the chart, approximate, not stated in the text:** age 22-25 about 0.81 (roughly -19%), 26-30 about 0.98, 31-34 about 1.09, 35-40 about 1.14, 41-49 about 1.20, 50+ about 1.09. — [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)
- Limitations in the authors' words: "We interpret these facts as early, descriptive indicators—canaries in the coal mine—rather than causal estimates"; "These patterns attenuate when controlling for education, show some divergent trends predating generative AI, and are more pronounced in the ADP analysis sample than in national survey benchmarks". The result survives excluding tech firms and computer occupations and controlling for interest rates and remote work. ADP sample is not representative (overrepresents larger firms and AI-exposed occupations). — [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)
- In the controlled regression (Table 1), the most-exposed-quintile coefficient for 22-25 is -0.179 without controls, -0.152 with work-from-home control, -0.091 (only marginally significant) with college-share control. — [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)
- The CPS (official survey) estimates for single occupations such as software developers are very noisy: "common fluctuations of 20% or greater in estimated employment month-to-month". — [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)
- Dashboard [FETCH]: last updated 21 Oct 2026, refreshed monthly; shows "large employment declines for early-career software developers (22-25)" (paraphrase, no percentage in page text); sample "represents neither the entire U.S. labor market nor the universe of firms using ADP payroll services"; the Feb 2026 update found earlier declines were likely driven partly by non-AI factors. — [Canaries Dashboard](https://digitaleconomy.stanford.edu/project/indicators/canaries-dashboard/)
- Version warning: older headlines "13%" (July 2025 data) and "16%" (Sept 2025 data) are superseded regression estimates. — [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)

#### E2. Anthropic, "Labor market impacts of AI" (Massenkoff & McCrory), 5 Mar 2026 [FETCH] MEASUREMENT
- Source: [anthropic.com/research/labor-market-impacts](https://www.anthropic.com/research/labor-market-impacts). Vendor research.
- Method: "observed exposure" from O*NET tasks, Claude usage (Anthropic Economic Index, Aug and Nov 2025) and theoretical LLM capability; difference-in-differences on US Current Population Survey.
- "Computer Programmers are at the top, with 75% coverage." (task coverage, NOT job loss)
- "We find no systematic increase in unemployment for highly exposed workers since late 2022."
- Ages 22-25: about 14% drop in job-finding rate into exposed occupations vs 2022, described as only barely statistically significant; none for over-25s.
- Limitations: Claude usage only, US only, can only detect unemployment differences of roughly 1 percentage point or more; alternative explanations for the young-worker result.

#### E3. Indeed Hiring Lab, US job postings [FETCH] MEASUREMENT (postings, not hires)
- [AI and Job Postings: From Destruction to Creation?, 8 Jul 2026](https://hiringlab.indeed.com/2026/07/08/ai-and-job-postings-from-destruction-to-creation/): "US software development job postings have grown by almost 15% since the launch of Claude Code in late February, 2025" while all postings fell 7% (the latter figure [SNIPPET]); "software development job postings remain about 27.5% below their pre-pandemic level" (index Feb 2020 = 100, data to June 2026).
- Same post: "71% of the increase in software development job postings between May 2025 and May 2026 is from senior roles" and "37% is due to jobs that mention AI in their title" (categories overlap). Caveat: "Correlation does not imply causation"; "not necessarily a broad-based recovery".
- [The Labor Market Is Tilting Toward Seniority, 23 Jul 2026](https://hiringlab.indeed.com/2026/07/23/the-labor-market-is-tilting-toward-seniority/): in software development, senior-level 69.3% of postings in Q1 2026, entry-level "4.5% in software development in Q1 2026". Method: algorithmic title classification, about 95% accuracy in manual checks.
- [There is no AI Jobpocalypse, 18 Nov 2026](https://hiringlab.indeed.com/2026/11/18/there-is-no-ai-jobpocalypse/): authors see little evidence of AI-driven job losses so far; repeats the 71%/37% split.

#### E4. Indeed Hiring Lab Germany, 23 Sep 2026 (V. Sondergeld) [FETCH] MEASUREMENT (postings)
- Source: [Indeed Hiring Lab DE](https://hiringlab.indeed.com/de/blog/2026/09/23/berufseinstieg-stellenangebot-sinkt-ausbildungssystem-bietet-einen-anker/); also [heise](https://www.heise.de/news/Arbeitslos-zum-Berufsstart-Drastisch-weniger-Einstiegsjobs-fuer-ITler-11463046.html)
- Method: "entry job" = title contains junior, berufseinstieg, trainee, graduate, absolvent, young professional etc.
- Software development: entry-level postings **-70%** (July 2026 vs 2019), while apprenticeship offers (mainly Fachinformatiker Anwendungsentwicklung) were 27% above 2019.
- "IT-Anwendungen & -Lösungen": entry jobs -77%, internships/working-student jobs -54% (H1 2022 to H1 2026).
- On AI: "Die empirische Evidenz ist bislang jedoch nicht eindeutig"; the decline set in in spring 2022, before ChatGPT; probably also cyclical, not AI alone.
- Limitation: title-keyword definition; two different baselines (2019 vs 2022) in the same article.

#### E5. Official: Bundesagentur für Arbeit, "Blickpunkt Arbeitsmarkt: Akademikerinnen und Akademiker", Kap. 2.2 Informatik, August 2026 [RAW] MEASUREMENT
- Source: [BA PDF](https://statistik.arbeitsagentur.de/DE/Statischer-Content/Statistiken/Themen-im-Fokus/Berufe/AkademikerInnen/Berufsgruppen/Generische-Publikationen/2-2-Informatik.pdf?__blob=publicationFile). Data year 2025, all IKT occupations, administrative statistics.
- "Rund 54.000 IKT-Fachleute waren im Jahresdurchschnitt 2025 arbeitslos gemeldet, 12.000 oder 27 Prozent mehr als im Vorjahr und gleichzeitig die höchste Zahl der letzten zehn Jahre."
- Unemployment rate IKT: 4,5 % (+0,8 points); IKT experts 3,5 % (+0,2).
- Open positions held by BA: about 13,000, -22%, lowest since 2015.
- Employment still grew: about 1.15 million socially insured IKT workers, +28,000 or +2%, while total employment stagnated.
- "Fachkräfteengpässe in der Softwareentwicklung [...] waren 2025 nicht mehr sichtbar."
- On cause: demand fell due to the weak economy and structural change; "Dabei scheint der Einsatz Künstlicher Intelligenz (KI) die Anforderungen grundlegend zu verändern".
- Limitation: not broken down by age/entry level or by AI effect.

#### E6. IAB (Arntz, Dinelli, Schlenker), 13 Oct 2026 [FETCH] MEASUREMENT
- Sources: [IAB press release](https://iab.de/presseinfo/ki-bisher-kein-jobkiller-aber-berufseinsteiger-zunehmend-betroffen/); [IAB-Forum article](https://iab-forum.de/ki-als-jobkiller-fuer-berufseinsteiger-entwarnung-mit-vorbehalt/)
- Method: BA administrative data, about 22.3 million full-time socially insured employees aged 20-64, Jan 2021 to Dec 2025; Poisson regressions; exposure per Eloundou et al.
- Ages 20-29: full-time employment 2025 vs 2022 -3.8% in highly AI-exposed occupations vs -2.6% in less exposed (gap -1.2 points). Ages 30-39: about +6 points relative growth in exposed occupations; 40-64: about +5.
- The negative association for 20-29 is increasingly negative but **not statistically significant**; significantly negative only in manufacturing (about -6%) and non-academic occupations.
- Cyclical weakness effect is more than twice as strong as the AI association.
- Quote (IAB vice director, press release): "Eine höhere KI-Betroffenheit bedeutet nicht zwingend eine schwächere Beschäftigungsentwicklung."
- Limitations: descriptive, not causal; exposure measures potential, not actual adoption; IT occupations not analysed separately; excludes apprentices, self-employed, civil servants, unemployed.

#### E7. Bitkom, "Der Arbeitsmarkt für IT-Fachkräfte", 2026 (published about Sep 2026) [RAW] SURVEY + EXPECTATION
- Source: [Studienbericht PDF](https://www.bitkom.org/sites/main/files/2026-09/bitkom-studienbericht-arbeitsmarkt-it-fachkraefte-2026.pdf), DOI 10.64022/2026-it-fachkraefte
- Method: CATI telephone surveys of companies with 3+ employees (n=853 and n=602), calendar weeks 18-25 of 2026, weighted, error ±4%. Industry association.
- 79,000 unfilled IT positions (extrapolation); 2025: 109,000; 2023: 149,000.
- Measured/self-reported so far: "Von den Unternehmen, die KI bereits in der IT einsetzen, haben 10 Prozent vereinzelt Stellen abgebaut. Einen vermehrten Stellenabbau gab es bei keinem Unternehmen, 85 Prozent haben bislang keine IT-Stellen durch KI abgebaut." (n=134)
- EXPECTATION: 32% of companies with IT positions expect AI to lead to IT job cuts, 65% do not (n=319). 55% expect classic entry-level tasks to increasingly disappear; 61% routine tasks; 74% steering/control of AI gains importance; 38% expect some IT job profiles to be largely replaced (n=602).
- Affected positions where cuts happened or are expected (n=107, small, multiple answers): experienced IT staff 47%, IT managers 30%, entrants 25%.
- Limitation: "Aufgrund der geringen Fallzahl sind die Ergebnisse mit entsprechender Zurückhaltung zu interpretieren." Vacancy fall is not attributed to AI by the report.
- Note: do not turn "47% experienced vs 25% entrants" into "seniors are hit harder"; the base is tiny and firms may employ more experienced staff.

#### E8. Counter-evidence and competing explanations
- Yale Budget Lab (Gimbel, Kendall, Nunn), 7 May 2026 [RAW] MEASUREMENT: "So far, this approach provides no clear evidence of AI effects on the labor market, but this could change quickly". Synthetic difference-in-differences on US survey microdata; employment and wages; "no statistically or economically significant effects as of yet"; mixed evidence for workers 34 and younger (a much broader group than 22-25). — [Budget Lab](https://budgetlab.yale.edu/research/what-we-do-and-dont-know-about-how-ai-affecting-labor-market)
- Lambert & Schindler, "The broken ladder", CEP DP 2193, 10 Jun 2026 [FETCH, paraphrase] MEASUREMENT: 243 million new hires and 407 million postings, US/UK/Canada/Australia, 2017-2025. Separately, AI and work-from-home exposure each predict about 5 points lower junior hiring share; jointly, the remote-work effect persists and the GenAI effect shrinks, often to insignificance. Working paper, not peer reviewed. — [CEP abstract](https://cep.lse.ac.uk/_new/publications/abstract.asp?index=12306), [PDF (not opened)](https://cep.lse.ac.uk/pubs/download/dp2193.pdf). The Stanford authors disagree: their pattern persists with a remote-work control ([Stanford PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)).
- Danmarks Nationalbank, Analysis No. 16, 16 Sep 2026 [FETCH] MEASUREMENT: firms that started using AI in 2023 / early 2024 had employment in mid-2025 about 11% below their 2023 trend relative to non-adopters, yet "there have been no major changes in total employment." Concentration among young and highly educated employees and small firms is [SNIPPET]. Not a causal claim. — [Analysis](https://www.nationalbanken.dk/en/news-and-knowledge/publications-and-speeches/analysis/2026/artificial-intelligence-and-the-labour-market-the-transition-has-begun)
- Dallas Fed (6 Jan 2026) [SNIPPET]: young-worker decline in exposed occupations, via lower inflow; aggregate effect would be about 0.1 point of unemployment. — [Dallas Fed](https://www.dallasfed.org/research/economics/2026/0106)
- NY Fed College Labor Market [FETCH]: recent-graduate unemployment 5.2% in 2026:Q3, "its lowest level in more than a year". — [NY Fed](https://www.newyorkfed.org/research/college-labor-market)
- Computer science ~7.0% and computer engineering ~7.8% unemployment among recent grads [SNIPPET; data year likely 2024, therefore older data]. — [VnExpress](https://e.vnexpress.net/news/tech/tech-news/us-s-computer-science-grads-face-5th-highest-unemployment-rate-5048578.html)

### Inferences
- Safe slide wording: "In US payroll data, employment of 22-25 year olds in AI-exposed jobs is 19% behind less-exposed peers (June 2026). No economy-wide job loss. Descriptive, not causal." Avoid "AI destroyed 19% of junior developer jobs": 19% is a relative gap across all exposed occupations, and the roughly -19% for developers is a separate chart reading (same number by coincidence).
- The German -70% (software entry postings vs 2019) mixes the post-pandemic hiring boom/bust, the recession and possibly AI; it must not be presented as an AI effect.
- Postings recovery in the US and rising IT unemployment in Germany are different markets, metrics and periods; they do not contradict each other.
- "No effect" studies mostly measure aggregates or broad age groups; "effect" studies zoom into 22-25. Both can be true.

### Gaps
- No Eurostat or Destatis figure on young developers / AI was found (limited search).
- No official German statistic isolating junior software developers' unemployment.
- Stanford dashboard: no numeric software-developer value for the latest month (chart data not retrievable by fetch).
- The newest Anthropic Economic Index report itself was not opened; a companion claim that junior postings fell sharply since Dec 2025 was [SNIPPET] only and is omitted from findings.
- Humlum & Vestergaard (Danish "precise null effects" on earnings/hours) seen only in [SNIPPET]; original not opened and data period not checked.

## Skills: what do studies say about AI assistance and developer skill development?

### Takeaway
The best developer-specific causal evidence (Anthropic RCT, n=52) shows lower immediate comprehension with AI assistance and no significant speed gain, with large differences by how AI was used. Smaller 2025/2026 studies point the same way on comprehension, but all are short-term; no long-term deskilling study of developers was found.

### Cited Findings

#### S1. Shen & Tamkin, "How AI Impacts Skill Formation" (Anthropic Fellows Program), RCT
- Blog 29 Jan 2026 [FETCH]: [Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills). Preprint [RAW]: [arXiv 2601.20245](https://arxiv.org/pdf/2601.20245); the version I read is v3, dated 23/24 Nov 2026.
- Method: 52 participants (26 per group) learn the Python library Trio in two tasks (max 35 minutes) with or without a chat AI assistant, then take a 27-point quiz.
- Blog quotes: "participants in the AI group scored 17% lower than those who coded by hand"; "the AI group averaged 50% on the quiz, compared to 67% in the hand-coding group"; "Using AI sped up the task slightly, but this didn't reach the threshold of statistical significance."; "We recruited 52 (mostly junior) software engineers."
- Preprint v3 quote: "using AI assistance to complete tasks that involve this new library resulted in a reduction in the evaluation score by 15.4% or two grade points (Cohen's d = 0.738, p = 0.010). Meanwhile, we did not find a statistically significant acceleration in completion time" (time p = 0.391).
- **Discrepancy:** blog says 17% / 50 vs 67; preprint v3 says 15.4% (4.15 of 27 points). Cite one source and its number.
- **Discrepancy:** blog says "mostly junior"; preprint says most are 25-35, freelance or professional developers with a bachelor's degree.
- Largest gap in debugging questions. Quote: "the biggest difference in test scores is between the debugging questions."
- Usage patterns (preprint Fig. 1, time / quiz score): generation-then-comprehension 24 min / 86%; hybrid code-explanation 24 min / 68%; conceptual inquiry 22 min / 65%; AI delegation 19.5 min / 39%; progressive AI reliance 22 min / 35%; iterative AI debugging 31 min / 24%. These are exploratory qualitative clusters with very small groups, not randomised.
- Limitations (preprint): single task and library; chat interface, not agentic tools ("This should be a lower bound for cognitive offloading since agentic AI coding tools would require even less human participation" — this is the authors' hypothesis, not a measurement); about one hour, no long-term retention; no real job incentive.

#### S2. "The Comprehension Gap in LLM-Assisted Software Development", arXiv 2611.24216, 18 Nov 2026 [FETCH]
- [arXiv](https://arxiv.org/html/2611.24216). Crossover experiment, 35 analysed participants (students, academics, professionals), Java, chat-based local model (Qwen3-32B).
- Mutations (injected bugs) found: 88.5% self-written, 80% LLM-assisted, 66.9% unseen code. Mean seconds per mutation: 32.5 / 41.6 / 87.2.
- Programming time about 24:41 without vs 14:31 with LLM.
- Quote: "participants with high reliance on the LLM chat and low task engagement showed significantly decreased comprehension."
- Limitations: convenience sample, small tasks, mutation finding may measure memory; preprint.

#### S3. "Faster but Not Wiser" (Copilot, brownfield tasks), arXiv 2511.02922, v1 Nov 2025, v3 Sep 2026 [FETCH, paraphrase]
- [arXiv](https://arxiv.org/abs/2511.02922). Within-subjects, 15 CS graduate students: Copilot significantly improved task performance but not comprehension; performance gains were not significantly associated with comprehension gains. Small sample, students.

#### S4. METR, perception vs measurement (productivity, relevant for self-assessment, NOT a skill study)
- [10 Jul 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) [FETCH]: RCT, 16 experienced open-source developers, 246 issues; with AI "they take 19% longer"; expected speedup 24%, afterwards still believed about 20% faster. Page states "These results are out of date."
- [Update 24 Feb 2026](https://metr.org/blog/2026-02-24-uplift-update/) [FETCH]: late-2025 data, estimates of speedup 18% (original developers, CI -38% to +9%) and 4% (new, CI -15% to +9%); neither excludes zero; strong selection bias; authors call it "very weak evidence".
- Do not show "19% slower" without the 2026 update.

#### S5. Microsoft Research / CMU, "The Impact of Generative AI on Critical Thinking", CHI, April 2025 [FETCH] SURVEY
- [Microsoft Research](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/). 319 knowledge workers (not specifically developers), 936 examples, self-report.
- "higher confidence in GenAI is associated with less critical thinking"; "GenAI shifts the nature of critical thinking toward information verification, response integration, and task stewardship."
- Data collection period not checked (probably 2024, older data).

#### S6. Colonoscopy deskilling (Budzyń et al., Lancet Gastroenterol Hepatol, Aug 2025) [SNIPPET] — **older data (Sep 2021 to Mar 2022)**, medicine not software
- Detection rate without AI fell from 28.4% to 22.4% after AI exposure; observational. — [Warwick repository](https://wrap.warwick.ac.uk/id/eprint/191005). Outside the data-period constraint; use only as a flagged analogy.

### Inferences
- A defensible workshop message: "How you use AI matters: asking for explanations and concepts went along with much higher quiz scores than full delegation." Phrase as association, not proven cause.
- S1 measures learning a new library, so it applies to skill acquisition, not to loss of skills already held. Calling it "deskilling" overstates it.
- For Angular teams: comprehension and debugging are the capabilities needed to review agent-generated code; this is an application of S1/S2, not something they tested in Angular or with agents.

### Gaps
- No 2025/2026 longitudinal study of professional developers' skill loss found.
- No controlled study on agentic coding tools and skill formation found in this search (limited search, about two queries).
- Nothing Angular- or TypeScript-specific found.
- S2 and S3 not read in raw form; METR and Microsoft only via fetch summaries.

## Forecasts versus measurements

### Takeaway
The most quoted dramatic figures are predictions or expectations, not observations; they should be visually separated on slides.

### Cited Findings
- FORECAST: Dario Amodei (Anthropic CEO), May 2025: Fortune reports his remarks to Axios as "AI could eliminate half of all entry-level white-collar jobs within five years" (Fortune's paraphrase, not a verbatim Amodei quote) [FETCH] — [Fortune, 28 May 2025](https://fortune.com/2025/05/28/anthropic-ceo-warning-ai-job-loss/). The accompanying "unemployment 10-20% in one to five years" is [SNIPPET]; the [Axios original](https://www.axios.com/2025/05/28/ai-jobs-white-collar-unemployment-anthropic) blocked fetching (403).
- EXPECTATION (company survey, 2026): 32% of German firms with IT positions expect AI-driven IT job cuts, 65% do not; 55% (of all firms) expect classic entry tasks to disappear. [RAW] — [Bitkom](https://www.bitkom.org/sites/main/files/2026-09/bitkom-studienbericht-arbeitsmarkt-it-fachkraefte-2026.pdf)
- PROJECTION: BA cites labour-research projections of strongly rising demand for qualified IKT staff up to 2040. [RAW] — [BA](https://statistik.arbeitsagentur.de/DE/Statischer-Content/Statistiken/Themen-im-Fokus/Berufe/AkademikerInnen/Berufsgruppen/Generische-Publikationen/2-2-Informatik.pdf?__blob=publicationFile)
- The Stanford authors explicitly do not forecast: "We do not make predictions about future impacts or claim that the trends we document will continue indefinitely." [RAW] — [PDF](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf)
- MEASUREMENTS: E1-E6, E8, S1-S4 above. SELF-REPORT: E7 (cuts so far), S5.

### Inferences
- Suggested slide layout: three columns "Measured" (Stanford, IAB, BA, Indeed postings), "Reported by companies/people" (Bitkom, Microsoft survey), "Predicted" (Amodei, Bitkom expectations).
- Strongest slide-ready set: E1 (19% gap, with "no widespread displacement"), E3 (4.5% entry-level; 71% of growth senior), E5 (54,000 unemployed IKT, +27%), E6 (not significant in Germany), E7 (85% no cuts so far), S1 (50% vs 67% or 15.4%).

### Gaps
- The often cited "AI will write 90% of code" forecast was not verified and should not be used from these notes.
- No other CEO forecasts were checked.
