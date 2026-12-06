# Foliengliederung: Angular - Human in the loop

Status: Entwurf zur Abstimmung, noch keine Folien gebaut. Stand: 2026-12-03.

Grundlage: [Didaktisches Konzept](./human-in-the-loop.md), [Recherchebericht](<../research/reports/Loop Engineering für Angular Teams.md>).

Zielpräsentation: [[workshops.de] 3003 Angular - Human in the loop](https://docs.google.com/presentation/d/1xh3bkgCgqg6pA-Diy360wTgik4EXDaABFFxMgNE9eNA/edit)

Lesart: Nummern sind Gliederungsnummern, nicht Positionen im Deck. Aufzählungspunkte und zitierte Sätze sind der englische Folientext. "Prüfen: Fx" verweist auf die [Prüfliste](#prüfliste). "Neu" heißt neu zu bauen.

## Bestand in der Zielpräsentation

| Pos. | Layout | Inhalt | Vorschlag |
|------|--------|--------|-----------|
| 1 | Title slide | "Angular / Agentic Engineering" mit Angular-Grafik | bleibt |
| 2 | Title slide | "Thoughts: How to structure the workshop" | Planungsfolie |
| 3 | Why 1 | "Why structuring matters" | Planungsfolie |
| 4 | Title and body | "Topics" (Skills, Evals, MCP, WebMCP, A2UI, AGUI, Flows) | Planungsfolie |
| 5 | Title and body | Video (YouTube `VtRHKzVz-Y8`, Linus Torvalds) | Planungsfolie, möglicher Aufhänger |
| 6 | Title and body | "Angular CLI MCP-Server" | Planungsfolie |
| 7 | Title and body | "Skills" | Planungsfolie |
| 8 | Title and body | "WebMCP" | Planungsfolie |
| 9 | Title and body | "Evals" | Planungsfolie |
| 10 | Closer | ohne Text | bleibt am Ende |

- Es gibt noch keine Inhalte zur Lesson. Sprechernotizen sind leer.
- Die Folien 1 bis 9 haben dieselben Objekt-IDs wie die ersten neun im [Skills-Deck](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit).
- Vorschlag: nichts löschen oder überschreiben. Neue Folien zwischen Folie 9 und Closer einfügen. Die Planungsfolien 2 bis 9 nach Absprache überspringen (`isSkipped`).
- Das Deck hat drei Master. Alle benötigten Layouts liegen im ersten (`g2b855d61d8_0_0`). Folie 9 nutzt ihn, dahinter kann eingefügt werden.
- Ein Layout "What If?" gibt es nicht. Grenzfälle stehen unten als `Main point` oder `Title and body`.

## Übersicht

| Sektion | Titel | Folien | Anzahl | Endet mit |
|---------|-------|--------|--------|-----------|
| A | Human in the loop (Motivation) | 1-7 | 7 | Verständnisfrage |
| B | The general flow | 8-17 | 10 | **Task 1** |
| C | Who says "done"? | 18-31 | 14 | Lessons Learned |
| D | Context engineering | 32-41 | 10 | Lessons Learned |
| E | The frameworks | 42-53 | 12 | Lessons Learned |
| F | Grilling | 54-62 | 9 | **Task 2** |
| G | Spec and tickets | 63-68, 79-80 | 8 | **Task 3** |
| H | Implement | 69-74 | 6 | **Task 4** |
| I | What did the ticket carry? | 75-77 | 3 | Merksatz |
| K | Your own flow | 82-91 | 10 | **Task 5** |
| L | Wrap-up and outlook | 92-95 | 4 | Ausblick |

Summe: 93 Folien in der Gliederung, 90 im Deck. F bis I sind zusammen Abschnitt 6 des Konzepts. Sie sind getrennt, weil nach jeder Task-Folie ein neuer Section header beginnt.

## A. Human in the loop (Motivation)

Leitfrage: Wie skaliert Arbeit mit Agenten?

**1 · Section header · Human in the loop**
"How do we hand over work and keep the decisions?"
Neu.

**2 · Why · Why do we need a process?**
- One person, one session, one skill at a time
- Waiting for the agent does not scale
- Chat knowledge is gone in the next session
- Without checks, "done" is only a claim

Visual: keines. Neu.

**3 · Title only · Where we want to go**
- Parallel: several agents at once
- Self-contained: an agent has all it needs
- Autonomous: no questions until a checkpoint

Visual: drei Stufen, von heute (eine Session) zu drei parallelen Spuren mit Prüfpunkt. Neu.

**4 · Title only · What delegation requires**
Visual: Tabelle "If you want ... / you need ..."

| If you want | You need |
|-------------|----------|
| parallel work | written orders instead of chat knowledge |
| self-contained agents | checkable results |
| autonomous runs | clear points for human decisions |

Neu. Die Zuordnung Zeile zu Zeile ist eine eigene Setzung, in die Sprechernotizen schreiben.

**5 · Title and body · Why look at frameworks?**
- They spell out answers to exactly these questions
- Mechanisms you can read, borrow and adapt
- No controlled proof of effect found for any of them

Visual: keines. Neu. Prüfen: F1.

**6 · Title only · Our journey**
Visual: Zeitstrahl im Stil von [pe_03](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_03): Flow (Task 1), Tests, Context, Frameworks, Practice (Task 2-4), Your flow (Task 5). Hinweis auf dem Rand: "Not today: guardrails, unattended runs".
Neu, Stil übernommen.

**7 · Main point · Which decision would you never hand to an agent?**
Aktivierung, Antworten sammeln und in Sektion K wieder aufgreifen. Neu.

## B. The general flow

Leitfrage: Was passiert zwischen Idee und Code?

**8 · Section header · The general flow**
"What happens between an idea and code?"
Neu.

**9 · Why · Why not just one prompt?**
- Gaps in the request get filled by guessing
- Nobody notices which decisions were taken
- Large changes are hard to review at once
- The next session starts without the reasons

Neu.

**10 · Little What · Loop**
"A loop: an agent repeats cycles of work until a stop condition is met."
Neu. Prüfen: F2.

**11 · Title and body · Loop engineering**
- A young name (June 2026) for an older idea
- No standard definition, and some pushback
- Today: skills chained with checks and gates
- Not today: scheduled or unattended automation

Visual: keines. Standard-Schritt der Didaktik: niemand legt den Begriff fest. Neu. Prüfen: F3.

**12 · Title only · Six steps from idea to code**
Visual: Kette `Clarify → Write down → Approve → Build small → Check → Learn`, Rückpfeil von Check zu Build, von Learn zum Anfang. Menschliche Gates farbig.
Neu. Prüfen: F4.

**13 · Title only · Who delivers what, who decides?**
Visual: Tabelle

| Step | Artifact | Who decides |
|------|----------|-------------|
| Clarify | answered questions | Human |
| Write down | spec with acceptance criteria | Human approves |
| Slice | tickets as vertical slices | Human approves |
| Build | code and tests | Agent |
| Check | test run, review, app tried out | Sensor and human |
| Learn | sharper skills and rules | Human |

In den Notizen "sensor" in einem Satz erklären (prüft nach der Handlung). Neu. Prüfen: F5.

**14 · Title only · Five questions for every step**
Visual: ein Schritt als Kasten mit fünf Anschlüssen: What goes in? What comes out? What checks it? When is it over? Who decides?
Neu.

**15 · Lessons Learned · The flow in a nutshell**
- Clarify before you build
- Every step leaves an artifact
- Every loop needs a stop condition
- Decisions stay with named humans

Neu.

**16 · Title and body · The request: Reading Board**
- Search for a book and drag it onto the board
- Columns: want to read, reading, finished
- Everything stays local in the browser
- Use the Angular CDK for drag and drop

Visual: einfache Skizze mit drei Spalten. Voller Wortlaut in die Sprechernotizen. Die offenen Punkte aus dem Konzept erscheinen auf keiner Folie. Neu, Idee aus früheren Workshops.

**17 · Tasks 1 · One-Shot**
Titel wie Task-Datei. Neu.

## C. Who says "done"?

Leitfrage: Wer sagt "done"?

**18 · Section header · Who says "done"?**
"Test-driven development in the agentic flow"
Neu.

**19 · Main point · Which decisions did the agent take for you, silently?**
Auswertung Task 1. Antworten an der Tafel behalten, Vergleich in Sektion F. Neu.

**20 · Why · Why "it looks finished" is not enough**
- Without a check the agent stops when it looks done
- A "done" message is not evidence
- You become the only test runner

Neu. Prüfen: F6.

**21 · Title only · Who can say "done"?**
Visual: Leiter `working model → second model → fresh reviewer → script → human`. Zwei Achsen: unabhängig, deterministisch.
Neu. Ergänzung zum Konzept aus dem Recherchebericht. Prüfen: F7.

**22 · Little What · Test as stop condition**
"In an agentic flow, the test is a stop condition the agent can run itself."
Neu.

**23 · Title only · Red, green, refactor with an agent**
Visual: Kreislauf `Red → Green → Refactor`, an jedem Übergang ein Mensch. Vorlage: [skills.md, "Red-Green-Refactor"](../../ki-software-engineer-slides/lessons/07-agents-skills/slides/agents-skills/skills.md).
Übernommen als Grafikidee, neu gezeichnet.

**24 · Title only · Green is not the same as correct**
- Acceptance criteria come from a human
- Agent writes code and test: green only shows they match

Visual: zwei Wege. Links eine Quelle (Agent) für Code und Test, rechts Kriterien vom Menschen als zweite Quelle.
Neu. Prüfen: F8.

**25 · Title and body · Agree on the seams first**
- A seam is where the test observes behaviour
- Decide the level before the first test
- Test behaviour, not implementation details

Visual: drei Ebenen (store, component, browser). Neu. Prüfen: F9.

**26 · Title and body · Shortcuts to watch for**
- Changing the test instead of the code
- Skipping or deleting a failing test
- Updating a snapshot to get green
- Each of these needs your approval

Neu. Prüfen: F10.

**27 · Title only · Angular signals, cheap to expensive**
Visual: Treppe `Lint → ng build → ng test (Vitest) → Browser mode / E2E → Live browser`, mit "run often" unten und "run before done" oben. Kein MCP.
Neu. Prüfen: F11.

**28 · Code Window Explanation · One command for "done"**
Beispiel `package.json` mit `"verify"` (Lint, Build, Test). Erklärung: ONE command, EXIT CODE decides, WARNINGS do not fail unless errors. Nx-Variante `nx affected -t lint test build` in den Notizen.
Neu. Prüfen: F12.

**29 · Title only · The gap in angular-developer**
- Its SKILL.md asks for ng build
- It asks for no tests, lint or E2E there
- That gap is yours to close

Visual: Zitat aus der `SKILL.md`, daneben die Treppe von Folie 27 mit nur einer markierten Stufe. Verwandt mit [pe_i1](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_i1).
Neu. Prüfen: F13.

**30 · Title only · How the frameworks treat tests**
Visual: Tabelle

| Offer | Tests |
|-------|-------|
| Matt Pocock `tdd` | red and green, refactoring in review |
| Superpowers | TDD is mandatory |
| Spec Kit | only on request |

Die Demo (Konzept: "Slides + Demo") startet nach dieser Folie. Neu. Prüfen: F14.

**31 · Lessons Learned · "Done" in a nutshell**
- A test the agent can run stops the loop
- Humans own the acceptance criteria
- Agree on seams before writing tests
- Watch for shortcuts to green

Neu. Die Verständnis- bzw. Grenzfrage "All tests are green. What do you still not know?" in die Sprechernotizen oder als eigene `Main point` davor (Entscheidung 6).

## D. Context engineering

Leitfrage: Was muss in welche Session?

**32 · Section header · Context engineering**
"What belongs in which session?"
Neu.

**33 · Title only · Remember: no memory**
Visual: drei Requests, der Verlauf wächst.
Übernommen aus [pe_cw3](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_cw3).

**34 · Why · More context, worse recall**
- With more tokens, recall gets less reliable
- Irrelevant text competes with relevant text
- Long flows pile up files and tool output
- You pay for it again with every request

Angepasst aus [pe_cw5](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_cw5). Keine 60-%-Grenze. Prüfen: F15.

**35 · Little What · Context engineering**
"The set of strategies for curating and maintaining the optimal set of tokens during LLM inference." (Anthropic, Sep 2025)
Neu. Prüfen: F16.

**36 · Title only · Few tokens, high value**
Visual: zwei Context Windows, "everything we have" gegen "what this step needs".
Neu. Gliederung angelehnt an [ki 06-context-engineering](../../ki-software-engineer-slides/lessons/06-context-engineering/slides/context-engineering/context-engineering.md), Inhalt neu.

**37 · Title only · Four techniques**
Visual: Tabelle

| Technique | Meaning | In our flow |
|-----------|---------|-------------|
| Compaction | summarize and start over | `/compact`, `/handoff` |
| Structured notes | keep knowledge outside | spec, tickets, `GLOSSARY.md` |
| Sub-agents | fresh context, result only | review in `code-review` |
| Just-in-time retrieval | load when needed | skills, `references/` |

Baut auf [pe_cw6](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_cw6) und [pe_26](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_26) auf. Neu. Prüfen: F17.

**38 · Title only · Sessions in the flow**
Visual: ein großes Fenster für `grill → spec → tickets`, dann je Ticket ein frisches Fenster für `implement`. Dazwischen die Dateien als Übergabe.
Neu. Prüfen: F18.

**39 · Title and body · What if the window fills up anyway?**
- Compaction can lose subtle details
- Write decisions down before you compact
- A handoff note beats a long history

Bezug: [pe_cw4](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_cw4). Neu.

**40 · Main point · New session for ticket 2. What does the agent still know?**
Zusatz in den Notizen: "And where from?" Neu.

**41 · Lessons Learned · Context in a nutshell**
- Choose what goes in, do not just collect
- Files carry knowledge across sessions
- Fresh context per ticket and per review
- Watch the fill level while you work

Neu.

## E. The frameworks

Leitfrage: Wer setzt das wie um?

**42 · Section header · The frameworks**
"Who implements the flow, and how?"
Neu.

**43 · Title only · Four offers side by side**
Visual: Tabelle, Fußzeile "As of 3 Dec 2026"

| Offer | What it is | Decided for you | Needs |
|-------|-----------|-----------------|-------|
| Matt Pocock Skills 1.3.2 | toolbox with a route | small skills | GitHub, GitLab or local Markdown |
| GitHub Spec Kit 1.4.7 | spec-driven toolkit | phases, artifacts | Python, uv |
| Superpowers 7.0.2 | method as plugin | flow, TDD, reviews | agent with subagents |
| BMAD Method 7.1.0 | agile method, personas | roles, tickets, status | Node, uv |

Kein Vercel Board. Neu. Prüfen: F19.

**44 · Title only · How much is decided for your team?**
Visual: Achse `Pocock → Spec Kit → Superpowers → BMAD`, Beschriftung "our own scale, not a quality ranking".
Neu. Prüfen: F20.

**45 · Title only · Same steps, different names**
Visual: Tabelle Schritt gegen Angebot (Clarify, Specify, Slice, Build, Check, Learn) aus dem Recherchebericht. Verbindet mit Folie 12.
Neu. Ergänzung zum Konzept. Prüfen: F21.

Folien 46 bis 49 sind gleich gebaut: oben der Flow als Kette mit markierten menschlichen Gates, darunter eine Tabelle mit den Zeilen Origin, Who says "done", Strength, Limit.

**46 · Title only · Matt Pocock Skills**
Flow `grill → spec → tickets → implement`. Done: `tdd`, zweiachsiges `code-review`, Mensch. Stärke: klein und lesbar. Grenze: nur drei Tracker erstklassig.
Neu. Prüfen: F22.

**47 · Title only · GitHub Spec Kit**
Flow `constitution → specify → plan → tasks → implement → converge`. Done: `analyze`, `converge` (Modellurteil). Stärke: nachvollziehbare Artefakte, Presets. Grenze: Tests optional, Aufwand und Dokumentenwachstum. Kein Link auf speckit.org.
Neu. Prüfen: F23.

**48 · Title only · Superpowers**
Flow `brainstorming → plan → subagent execution → verification`. Done: frische Evidenz, Reviewer, Skripte. Stärke: strenge Disziplin. Grenze: Gates sind meist Prompt-Text, lange Läufe.
Neu. Prüfen: F24.

**49 · Title only · BMAD Method**
Flow `Clarify → Plan → Build and verify → Learn`. Done: Review-Subagents, Tests, nur der Mensch setzt `done`. Stärke: bildet Teamrollen ab. Grenze: v7 ist ein Neubau, kaum Erfahrungen.
Neu. Prüfen: F25.

**50 · Title and body · What if the framework does not fit?**
- A one-line fix does not need a spec
- Generated Markdown can sprawl and contradict
- Approvals without reading are only theater
- Adapt it, or take just one mechanism

Neu. Prüfen: F26.

**51 · Title and body · Why we practise with Pocock's skills**
- Small and readable
- You call every step yourself
- Works with local Markdown files
- A teaching choice, not a verdict on quality

Neu.

**52 · Main point · Which gate in these flows is checked by a machine?**
Neu. Ergänzung zum Konzept (Didaktik verlangt Verständnisfrage).

**53 · Lessons Learned · Frameworks in a nutshell**
- Same skeleton, different vocabulary
- They differ in how much they decide
- Versions and names change within weeks
- No proof that one of them is better

Neu.

## F. Grilling

Leitfrage: Wie fühlt es sich an, vor dem Bauen befragt zu werden?

**54 · Section header · The flow in practice: grilling**
"Questions before code"
Neu.

**55 · Title only · The route we take**
Visual: `/grill-with-docs → /to-spec → /to-tickets → /implement (tdd, code-review)`, seitlicher Einstieg `open questions → /triage`. Diese Grafik kommt in G, H mit markierter Position wieder.
Neu. Prüfen: F27.

**56 · Title and body · Read before you install**
- Skills run with the rights of your tool
- Read SKILL.md and any scripts first
- Take only what you need

Angepasst aus [pe_cm8](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_cm8).

**57 · Code Window Explanation · Install and set up**
`npx skills@latest add mattpocock/skills -a <agent>`, dann `/setup-matt-pocock-skills`. Erklärung: COPY into the project, not also as plugin, TRACKER local Markdown, FILES under `.scratch/<feature>/`.
Neu. Prüfen: F28.

**58 · Title and body · Before you start**
- Disable your own skills with similar jobs
- tdd and code-review can be called by the agent
- Claude Code has its own /code-review
- Create a branch: /implement commits to it

Neu. Prüfen: F29.

**59 · Why · Why get grilled?**
- Your request has gaps you do not see yet
- The agent would fill them by guessing
- Answering is cheaper than rewriting

Neu.

**60 · Little What · Grilling**
"Grilling: the agent interviews you until you both confirm a shared understanding."
Neu. Prüfen: F30.

**61 · Title only · Facts for the agent, decisions for you**
Visual: Runden-Schaubild: Fragen mit Empfehlung, Antworten, nächste Runde, Bestätigung. Zwei Bahnen: "agent looks up facts", "you decide".
Neu. Verwandt mit [ki Requirements-Interviewer](../../ki-software-engineer-slides/lessons/07-agents-skills/tasks/02-requirements-interviewer/body.md). Prüfen: F30.

**62 · Tasks 1 · Grilling**
Task 2. Neu.

## G. Spec and tickets

Leitfrage: Wie wird aus dem Gespräch ein Auftrag, der ohne Gespräch verständlich ist?

**63 · Section header · Spec and tickets**
"From conversation to written orders"
Erste Notiz: Auswertung Task 2.
Neu.

**64 · Main point · What did grilling ask that your one-shot had guessed?**
Auswertung Task 2, Vergleich mit Folie 19. Neu.

**65 · Title only · What a spec holds**
- The problem and the solution in plain words
- Acceptance criteria you can check
- What is out of scope

Visual: Dokument-Skizze mit diesen Teilen, Route mit Markierung `/to-spec`.
Neu. Prüfen: F31.

**66 · Title only · Vertical slices**
Visual: Schichten (UI, state, storage). Links horizontale Schnitte, rechts vertikale "tracer bullets". Kernfrage: "Can you demo this ticket on its own?" Route mit Markierung `/to-tickets`.
Neu. Prüfen: F32.

**67 · Title and body · Approve, do not wave through**
- Read the spec and correct it
- Check size and order of the tickets
- Is every ticket demoable on its own?
- Approval without reading is theater

Neu.

**79 · Title only · Open questions get a label** (zwischen 67 und 68 eingebaut)
- Unclear ticket: status needs-triage
- Not built until the question is answered
- The answer is written into the ticket

Visual: Route mit Markierung `/triage`, Zustände `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Keine Übung, die Task-Folie 68 folgt direkt.
Angepasst. Prüfen: F35.

**80 · Code Window Explanation · A ticket with an open question**
Ticketdatei aus `issues/` mit Status `needs-triage`, Open question, Why it blocks, Who can answer. Erklärung: FILE, SET BY, RUN, OWNER.
Angepasst. Prüfen: F36. TODO: Dateiaufbau mit Probelauf von `/to-tickets` bestätigen.

**68 · Tasks 1 · Spec and tickets**
Task 3. In den Notizen: dieselbe Session wie Task 2, am Ende den Füllstand des Context Window ablesen. Neu.

## H. Implement

Leitfrage: Reicht das Ticket als Auftrag?

**69 · Section header · Implement**
"One ticket, one fresh session"
Neu.

**70 · Main point · How full is your context window now?**
Auswertung Task 3. Neu.

**71 · Title only · What /implement does**
Visual: `ticket → tests at agreed seams (tdd) → code → verify → code-review → commit`. Neu. Prüfen: F33.

**72 · Title only · Review in a fresh context**
Visual: zwei Fenster. Build-Session übergibt nur den Diff und die Vorgabe an Reviewer, Befunde kommen zurück. Zwei Achsen des Reviews benennen. Merksatz: "A finding is a hypothesis, not evidence."
Neu. Prüfen: F34.

**73 · Title and body · After every ticket**
- Run the tests yourself
- Read the review findings and judge them
- Try the app in the browser
- Note what the ticket did not tell the agent

Neu.

**74 · Tasks 1 · Implement**
Task 4. Neu.

## I. What did the ticket carry?

Leitfrage: Was war ohne das Gesprächswissen enthalten, was fehlte?

**75 · Section header · What did the ticket carry?**
"Looking back at implement"
Neu.

**76 · Title only · Compare with your one-shot**
Visual: leere Vergleichstabelle (Decisions, Tests, Review, Effort) mit Spalten "One-shot" und "Flow". Muster: [pe_10 Scorecard](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_10).
Neu.

**77 · Main point · A ticket is only as good as what is written in it.**
Neu.

## K. Your own flow

Leitfrage: Was passt zu uns?

**82 · Section header · Your own flow**
"What fits your team?"
Neu.

**83 · Main point · Borrow the mechanisms, own the process.**
Auswertung vorher mündlich, Rückgriff auf Folie 7. Neu.

**84 · Title only · Adapt before you write**
Visual: `use as is → adapt a copy → write your own`.
Angepasst aus [pe_cm6](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_cm6). In den Notizen: Kopien selbst nachziehen, Plugins aktualisieren sich.

**85 · Title only · Not everything is a skill**
Visual: Tabelle

| What you have | Where it goes |
|---------------|---------------|
| project convention | `AGENTS.md` |
| something a tool can enforce | tooling |
| a recurring procedure | skill |
| a one-off | prompt |

Kurzfassung von [pe_19](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_19). Angepasst.

**86 · Title only · Size the process to the task**
Visual: Waage bzw. zwei Pfade: "one-sentence change: prompt and check" gegen "several files: spec, gates, review".
Neu.

**87 · Title only · One example of an own flow**
Visual: `interview → red → green → refactor → wrap-up`, Mensch zwischen den Schritten.
Wiederverwendet: [ki 07-agents-skills Tasks](../../ki-software-engineer-slides/lessons/07-agents-skills/tasks) und das Diagramm "Dev-In-The-Loop" in [rule-files.md](../../ki-software-engineer-slides/lessons/07-agents-skills/slides/agents-skills/rule-files.md). Neu gezeichnet.

**88 · Code Window Explanation · A skill that ends in a check**
Ausschnitt `SKILL.md`: letzter Schritt `ng build` und Tests, Grenze für Fix-Runden, Stopp und Rückfrage bei Fehlschlag. Erklärung: CHECK, STOP, LIMIT, ASK.
Neu. Nötig für Task 5.

**89 · Title and body · Test your flow, then trim it**
- Plant a bug: does a step catch it?
- Remove steps that no longer catch anything
- A skill may not trigger when you expect it
- Recheck your rules when models change

Bezug: [pe_25](https://docs.google.com/presentation/d/1sgePeOKNflQNjeb-yKpuFB0yiTkLkbdRK1igGSzsek4/edit#slide=id.pe_25). Neu. Prüfen: F37.

**90 · Title only · Your flow on one page**
Visual: leere Tabelle `Step | Artifact | Check | Stop condition | Decision`.
Neu. Nötig für Task 5.

**91 · Tasks 1 · Your own flow**
Task 5. Neu.

## L. Wrap-up and outlook

Leitfrage: Was ändert sich bei fünf Agents?

**92 · Section header · Wrap-up and outlook**
"What do you take home?"
Neu.

**93 · Main point · What will you change in your flow on Monday?**
Austausch, inklusive Auswertung Task 5. Neu.

**94 · Lessons Learned · Human in the loop**
- Know artifact, check, stop and decision
- Decide what belongs in which session
- Frameworks are sources of mechanisms
- The more autonomy, the better the checks

Neu.

**95 · Title only · Outlook: what if there are five agents?**
- A shared board for humans and agents
- Leases, dependencies, stop for a human
- `tasks run`: the exit code decides
- Experimental, check data and access first

Visual: Board-Skizze mit mehreren Agents. Beispiel Vercel Board. In die Notizen: seit 18.11.2026, Vercel-Team nötig, Daten nur in den USA, Channels standardmäßig für alle lesbar, [Blog](https://vercel.com/blog/introducing-vercel-board), [Docs](https://vercel.com/docs/board), Überleitung zu Guardrails.
Neu. Prüfen: F38.

Danach folgt der vorhandene Closer.

## Prüfliste

Vor dem Bauen an der Originalquelle bestätigen. In dieser Gliederung wurde nichts davon nachgeprüft.

| Nr | Folien | Zu prüfen | Quelle |
|----|--------|-----------|--------|
| F1 | 5, 53 | Formulierung "kein kontrollierter Wirksamkeitsnachweis gefunden" | Recherchebericht |
| F2 | 10 | Wortlaut "agents repeating cycles of work until a stop condition is met" | claude.com/blog/getting-started-with-loops |
| F3 | 11 | Datum 7. Juni 2026, Urheberschaft, Gegenstimmen | addyosmani.com, arXiv 2608.21884 |
| F4 | 12 | Ablauf ist eine eigene Synthese und als Ganzes nicht validiert, so benennen | Recherchebericht |
| F5 | 13 | "guides" und "sensors" | martinfowler.com, harness engineering |
| F6 | 20 | "stops when the work looks done" | Claude Code best practices |
| F7 | 21 | `/goal` führt keine Befehle aus | Claude Code docs `/goal` |
| F8 | 24 | Aussage zu Code und Test aus einer Quelle | Vercel guide |
| F9 | 25 | Begriff "seam" im Skill `tdd` | mattpocock/skills |
| F10 | 26 | Playwright Healer überspringt Tests | playwright.dev/docs/test-agents |
| F11 | 27 | Angular 22: `ng test` mit Vitest, Browser Mode | angular.dev/guide/testing |
| F12 | 28 | `--no-watch`, Extended Diagnostics als Error, `nx affected --base` | angular.dev, nx.dev |
| F13 | 29 | Aktuelle `SKILL.md`; `references/` sind laut Bericht ungeprüft | angular/skills |
| F14 | 30 | `tdd` verschiebt Refactoring ins Review (steht nur im Konzept); TDD-Pflicht; Tests optional | jeweilige `SKILL.md` bzw. Template |
| F15 | 34 | "context rot" | Anthropic, effective context engineering |
| F16 | 35 | Zitat und Datum 29.09.2025 wörtlich | ebenda |
| F17 | 37 | `/handoff` existiert, `code-review` nutzt Sub-Agents, `GLOSSARY.md` | mattpocock/skills |
| F18 | 38 | Ein Fenster bis zu den Tickets, frisch je Ticket | `ask-matt` |
| F19 | 43 | Versionen und Voraussetzungen am Bautag | Releases der vier Repos |
| F20 | 44 | Reihenfolge ist eigene Setzung, letzte zwei Plätze strittig | Recherchebericht |
| F21 | 45 | Alle Command- und Skill-Namen | jeweilige Repos |
| F22 | 46 | 27 "promoted" Skills, MIT, Tracker-Scope | plugin.json, `.out-of-scope` |
| F23 | 47 | Command-Namen und Schreibweise `/speckit.*`, Tests optional, Presets | github/spec-kit |
| F24 | 48 | Skill-Namen, Fix-Schleife max. fünf Runden; README ist teils veraltet | obra/superpowers, `SKILL.md` |
| F25 | 49 | v7-Namen, Datum 29.11.2026, nur Mensch setzt `done` | bmad-code-org/BMAD-METHOD |
| F26 | 50 | "human-in-the-loop theater", Markdown-Wucherung | Thoughtworks Radar Vol. 35 |
| F27 | 55 | Route; laut `ask-matt` folgen noch `/pr` und `/retro`, im Konzept fehlen sie | `ask-matt` |
| F28 | 57 | CLI-Syntax; ob `add` kopiert oder verlinkt (ggf. `--copy`); Setup-Skill und Pfade | skills CLI `--help`, mattpocock/skills |
| F29 | 58 | Welche Skills der Agent selbst aufrufen darf; Namenskollision; Commit-Verhalten | Skill-Frontmatter, docs |
| F30 | 60, 61 | Ablauf von `grilling` und was `grill-with-docs` schreibt | `SKILL.md` |
| F31 | 65 | Tatsächliche Abschnitte der Spec aus `/to-spec` | `to-spec/SKILL.md` |
| F32 | 66 | "tracer bullets", Freigabe des Schnitts | `to-tickets/SKILL.md` |
| F33 | 71 | Schrittfolge von `/implement` | `implement/SKILL.md` |
| F34 | 72 | Zwei Achsen, Zitat "a hypothesis, not evidence" | `code-review` docs |
| F35 | 79 | Zustände, Einsatzzweck | `triage/SKILL.md` |
| F36 | 80 | Dateiformat und Ablage bei lokalem Markdown | `setup-matt-pocock-skills`, Probelauf |
| F37 | 89 | 56 % stammt aus einem Eval (Next.js 16, Jan. 2026), so kennzeichnen | Vercel-Blog |
| F38 | 95 | Status, Datum, Datenregion, Leserechte, `tasks run` | vercel.com/docs/board |

Zusätzlich vor dem Bauen: Probelauf Task 1 bis 4 (Konzept, Abschnitt 6). Die Frameworks wurden laut Bericht weder installiert noch ausgeführt.

## Selbstprüfung (didactics.md)

- Begriffe vor den Tasks erklärt: Loop und Gates (B), Grilling (F), Spec und Slices (G), Review (H), Triage (in G), Sizing und Prüfschritt (K).
- Nach jeder Task-Folie (17, 62, 68, 74, 91) folgt ein Section header.
- Merksatz-Folien: B, C, D, E, I (als Main point), L. Die Sektionen F, G, H und K haben vor der Task keine eigene Lessons-Learned-Folie, um die Übungen nicht aufzublähen.
- "Standard" fehlt weitgehend, weil es für Loop, TDD-Flow und Context Engineering keinen gibt. Folie 11 sagt das ausdrücklich.
- 4-MAT: In I fehlt bewusst Wie und Was-wäre-wenn (reine Auswertung).

## Offene Entscheidungen

1. Planungsfolien 2 bis 9 überspringen, verschieben oder löschen? Sie enthalten MCP und WebMCP.
2. Folie 5 (Linus-Video) als Aufhänger in Sektion A nutzen?
3. Wiederverwendete Folien neu bauen oder von Hand importieren? Die Slides API kann nicht zwischen Präsentationen kopieren.
4. Umfang: 95 Folien bei etwa 445 Minuten. Möglicher Kürzungskandidat: 5, 21, 36, 45, 52, 56, 77.
5. Auswertungen als eigene Sektionen (G, H, I, K) so in Ordnung?
6. Demo in Sektion C: Was wird gezeigt, und braucht es eine Demo-Folie (`Tasks 1` wäre missverständlich) oder die Grenzfrage als eigene Folie?
7. Ergänzungen über das Konzept hinaus behalten: Folien 21, 45, 52?
8. Beispiele in Claude-Code-Syntax oder zusätzlich für andere Tools (`@skill`)?
9. `/pr` und `/retro` in die Route aufnehmen?

## Abweichungen beim Bau der Sektionen A bis E (3. Dezember 2026)

Gebaut sind 49 Folien (Positionen 10 bis 58 im Deck, Objekt-IDs `hitl_<Gliederungsnummer>`). Die Planungsfolien 2 bis 9 sind unverändert.

Umfang und Form:

- Nicht gebaut: 5, 21, 36, 45, 52. Der Hinweis zu F1 steht in den Sprechernotizen von Folie 53.
- Aufzählungen sind gegenüber der Gliederung teils gekürzt oder umformuliert.
- Folie 6: Beschriftung "Task 2-4" (nach Umbau vom 6. Dezember 2026).
- Folie 20: Titel "Why "looks done" is not enough".
- Folie 24: Grafik "eine Quelle, zwei Quellen" mit dem Satz "Acceptance criteria come from a human." statt Aufzählung.
- Folie 25: Layout "Title and half body" mit drei Testebenen als Grafik.
- Folie 35: Zitat mit vorangestelltem "Context engineering:".
- Folie 51: Punkt "You call every main step yourself".

Korrigiert nach Prüfung an der Originalquelle:

- F16: Das Zitat lautet "... the optimal set of tokens (information) during LLM inference".
- F19: Superpowers 7.0.2 verlangt Sub-Agents nicht zwingend. Folie 43 sagt "coding agent, best with subagents".
- F25: Nicht nur der Mensch setzt `done`, sondern auch ein Skript oder eine Agent-Session, die er ausdrücklich anweist.
- F13: `SKILL.md` verweist auf Testing-Referenzen, verlangt aber keinen Lauf von Tests, Lint oder E2E. `references/` ist weiter ungeprüft.
- F23: Die Schreibweise der Commands hängt vom Agent ab (`/speckit.specify` oder `/speckit-specify`).

Offen:

- F12: `--no-watch` ist nicht wörtlich in der Doku belegt, das `verify`-Script wurde nicht ausgeführt. `ng lint` braucht ein Lint-Setup.
- Folie 30: TODO in den Sprechernotizen, der Inhalt der Demo ist nicht entschieden.

Für die Sektionen F bis L:

- F27 und F33: `implement` committet laut `SKILL.md` vor dem Aufruf von `code-review` und committet Korrekturen danach. Das betrifft die Reihenfolge auf Folie 71. `ask-matt` nennt außerdem `/implement-spec`.

## Abweichungen beim Bau der Sektionen F bis L (3. Dezember 2026)

Gebaut sind 40 Folien (Objekt-IDs `hitl_54` bis `hitl_95` ohne 56 und 77). Das Deck hat jetzt 92 Folien. Vor `hitl_01` stehen beim Abschluss nur noch 2 Folien statt 9, die Agenten haben keine davon gelöscht. Die Angaben zu Positionen im Abschnitt A bis E sind dadurch um 7 verschoben.

Zum Abschnitt A bis E: Folie 52 ist im Deck vorhanden. Nicht gebaut sind nur 5, 21, 36 und 45.

Umfang und Form:

- Nicht gebaut: 56 und 77.
- `/implement-spec`, `/pr` und `/retro` stehen nur als Ausblick auf Folie 55, ohne Übung.
- Folie 58: Der Punkt zum Anlegen des Branches steht auf Folie 71, weil die Aufgaben `reading-board` erst in Task 4 anlegen.
- Folie 71: zeigt zusätzlich die Route als Grafik.
- Folie 80: siehe Umbau vom 6. Dezember 2026.
- Folie 86: als eigene Faustregel gekennzeichnet, ein Zitat dazu wurde nicht gefunden.
- Folie 87: Die menschlichen Schritte sind gelbe Kreise ohne Beschriftung, die Erklärung steht darunter.
- Folie 88: Das Snippet entspricht der Aufgabe. Eine Grenze für Fix-Runden steht nur in den Sprechernotizen.
- Folie 90: mit ausgefüllter Beispielzeile "Clarify" statt leerer Tabelle.

Korrigiert nach Prüfung an der Originalquelle:

- F31: Die Spec-Vorlage hat keinen Abschnitt für Akzeptanzkriterien, diese entstehen je Ticket. Folie 13 spricht im allgemeinen Ablauf weiter von "spec with acceptance criteria".
- F33: `SKILL.md` committet vor `code-review` und danach die Korrekturen. Die Doku-Seite zu `implement` beschreibt noch die alte Reihenfolge.
- F34: Das Zitat lautet "Sub-agent output is a hypothesis, not evidence."
- F35: Fünf Zustände (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) und die Kategorien `bug` und `enhancement`.

Offen:

- F36: Das Format passt zur Doku des lokalen Trackers und zur Aufgabe, ein Probelauf wurde nicht durchgeführt.
- Folie 28 (`ng lint`, `ng build`, `ng test`) und die Aufgaben (`npx nx run-many -t lint test build`) verwenden unterschiedliche Prüfkommandos.

## Umbau vom 6. Dezember 2026: Triage ohne eigene Task

Die Task `50-triage` entfällt, Triage gehört zu Spec and tickets: Tickets mit offenen Fragen bekommen das Label `needs-triage`, `/triage` klärt und dokumentiert sie später. Aus der Task-Nummerierung folgt: Task 6 heißt jetzt Task 5.

Änderungen im Deck (90 Folien statt 92):

- Gelöscht: `hitl_78` (Section header "Feedback from outside") und `hitl_81` (Task-Folie Triage).
- Verschoben in Sektion G, zwischen `hitl_67` und die Task-Folie `hitl_68`: `hitl_79` (neu "Open questions get a label") und `hitl_80` (neu "A ticket with an open question"). Die Task-Folie bleibt die letzte der Sektion.
- Angepasst: Folie 6 (`hitl_06`, "Task 2-4" und "Task 5"), Route `hitl_55` ("open questions"), Sprechernotizen von `hitl_55`, `hitl_79`, `hitl_80`, `hitl_90`, `hitl_92`, `hitl_93`.
- Die Gliederungsnummern oben blieben unverändert, weil sie die Objekt-IDs (`hitl_<Nr>`) abbilden. Die Position im Deck liegt ab `hitl_82` um 2 niedriger.
- Offen: F36 (Dateiaufbau des Tickets mit `needs-triage`) ist nicht per Probelauf bestätigt, TODO in den Notizen von `hitl_80`. Die Notizen von `hitl_68` verweisen weiter auf den Lesson-Pfad `lessons/02-human-in-the-loop`, der Ordner heißt `03-human-in-the-loop`; das habe ich nicht angefasst.
