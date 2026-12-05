# Mindset: KI für Software Engineers

Stand aller Angaben: 5. Dezember 2026. Reine Recherche für die spätere Google-Slides-Lesson. Es wurden keine Folien und keine bestehenden Dateien geändert.

Statusbegriffe: **verifiziert** (an der Quelle geprüft, die die Aussage besitzt), **abweichend** (Original sagt etwas anderes), **nicht belegbar** (keine Quelle gefunden), **veraltet** (belegt, aber überholt).

**Kurzfassung:**

- Die Zahlen der bestehenden Slidev-Lesson halten überwiegend nicht. "2–3×", die McKinsey-Zahlen und das Schlusszitat sollten nicht übernommen werden, die Stack-Overflow-Zahlen sind falsch datiert.
- Tragfähig sind drei Dinge: Torvalds ("tool, not just a toy", Code verstehen), das Reframing aus dem Talk (Tool-Belt, Dirigent) und die Sorge um Arbeitsplätze aus dem Bloomberg-Interview.
- Der eingebettete Anthropic-Ausschnitt handelt **nicht von Regulierung**, sondern von Jobverlust. Sein letzter Teil zeigt Boris Cherny, nicht Dario Amodei.
- Das Zitat auf Folie 5 hat keine Quelle. Als eigene These ist es vertretbar, als belegte Tatsache nicht.
- **Ein NVIDIA-Video wurde in keiner Quelle gefunden** (Details in Abschnitt 5).

## 1. Bestand und Quellen

| Quelle | Inhalt |
|---|---|
| [Slidev-Lesson "Why Software Engineers Need AI"](../../../ki-software-engineer-slides/lessons/01-why-software-engineers-need-ai/slides/why-software-engineers-need-ai/why.md) | 10 Folien, nur Text und ein Emoji. Keine Bilder, Videos, Links, Notizen oder Tasks. Eingebunden in `slides.md` und `00-index.md`. `lesson.yml`: `slides_type: slidev`, Position 4, `github_code_url` ist noch der Platzhalter `example-code-repo` |
| [Talk "Agentic Coding With Confidence"](https://github.com/GregOnNet/talk-agentic-coding-with-confidence) (Stand `96e1420`, 19.05.2026) | Slidev, `pages/000` bis `085` |
| [Google Slides "3001 Angular - Road to AI (Mindset)"](https://docs.google.com/presentation/d/1u5U8M5V1_7JGDdS3Ub2JBXOTlkoBznI_4YvgQV5Nf9s/edit) | 6 Folien, davon 3 mit Inhalt, keine Kommentare |

### Das Google-Deck

| Nr. | Objekt-ID | Layout | Inhalt | Notizen |
|---|---|---|---|---|
| 1 | `g2b855d61d8_0_47` | Title slide | "Angular / Agentic Engineering" | keine |
| 2 | `g62266c4498_0_0` | Title slide | "Thoughts: How to structure the workshop" (Planungsfolie) | keine |
| 3 | `h57c3d07b6d772902_1_36` | Title and body | Video Linus Torvalds, fast vollflächig, kein Titel | keine |
| 4 | `h79874994656d8df5_0_0` | Title and body | Video Anthropic/Bloomberg, vollflächig, 17:21 bis 18:36 | Quelle `...v=v1wZwxY3CMg&t=1040s`, "Software Engineers are concerned with rapid development of AI." |
| 5 | `h79874994656d8df5_0_10` | Title and body | "AI may help to make you faster, but not better…" | keine |
| 6 | `h532203914c465473_1_46` | Closer | "We teach." | keine |

Stil: dunkle Titel- und Schlussfolie, helle Inhaltsfolien mit viel Weißraum, Fußzeile "workshops.de". Das Deck kennt unter anderem die Layouts `Why`, `Little What`, `Main point`, `Section header`, `Lessons Learned`, `Title and half body`. Folientext ist Englisch.

### Struktur laut Repo

[docs/lessons.md](../../lessons.md) beschreibt `lessons/<n>/lesson.yml` plus optionale `tasks/`. Für die neue Lesson gibt es noch keinen Ordner unter `lessons/` mit `slides_type: google_slides` und `google_slide_id`.

## 2. Kernbotschaften je Quelle

### 2.1 Slidev-Lesson

Botschaft: Angst ist verständlich, aber KI ist Evolution statt Ersatz. Wer sie nutzt, ist produktiver und wertvoller.

Brauchbare Bausteine: "Yesterday's vs. Tomorrow's Developer" (orchestrieren, validieren, Architektur, Business-Verständnis) und die Wahl "widerstehen oder anpassen".

| Behauptung | Status | Befund |
|---|---|---|
| "2–3× productivity gains", Quelle "GitHub Copilot Impact Study 2023" | **nicht belegbar** | [GitHubs Studie](https://github.blog/news-insights/research/research-quantifying-github-copilots-impact-on-developer-productivity-and-happiness/) ist von 2022 und nennt 55 % schneller bei **einer** Aufgabe (HTTP-Server in JavaScript, 95 Personen, CI 21–89 %). Kein 2–3× |
| "88 % more productive, 74 % more satisfying work" (GitHub 2023) | **abweichend** (Jahr), **veraltet** | Zahlen stehen im Diagramm desselben Posts, veröffentlicht 07.09.2022. Selbsteinschätzung, über 2.000 Teilnehmende der Technical Preview |
| "McKinsey 2024: 56 % faster, 25 % higher quality" | **nicht belegbar** | Die [McKinsey-Studie](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/unleashing-developer-productivity-with-generative-ai) ist vom Juni 2023 und spricht von "up to twice as fast". Weder 56 % noch 25 % Qualität gefunden. Die Seite ließ sich nicht laden, Befund beruht auf Suchauszügen. 56 % ähnelt den 55,8 % aus der GitHub/Microsoft-Studie (Vermutung: Verwechslung) |
| "Stack Overflow 2024: 70 % use or plan, 77 % favorable" | **abweichend** | 70 % und 77 % sind die Werte von **2023**. 2024 waren es 76 % und 72 % ([Survey 2024](https://survey.stackoverflow.co/2024/ai)) |
| Zitat "The best developers aren't being replaced by AI. They're using AI to replace developers who don't." ("Industry observation, 2024") | **nicht belegbar** | Kein Urheber. Ähnlich und belegbar zugeschrieben: Karim Lakhani, "AI won't replace humans, but humans with AI will replace humans without AI" ([HBS](https://aiinstitute.hbs.edu/ai-wont-replace-humans-but-humans-with-ai-will-replace-humans-without-ai/), HBR 2023, HBR-Text selbst nicht gelesen) |
| "Declining entry-level positions" | teilweise belegbar, in der Lesson ohne Quelle | [Stanford "Canaries"](https://digitaleconomy.stanford.edu/project/indicators/canaries-dashboard/): Beschäftigung 22- bis 25-Jähriger in KI-exponierten Berufen laut Revision vom August 2026 19 % unter Vergleichsgruppe, keine breite Verdrängung. Nur aus Suchauszug, PDF vor Zitat prüfen |
| "Salary stagnation", "Layoffs in tech giants", Social-Media-Sprüche | **nicht belegbar** / nicht geprüft | Ohne Quelle |
| "Copy-paste from Stack Overflow? AI does it better", "Boilerplate: not your job anymore" | Meinung | Als These kennzeichnen |

### 2.2 Talk (nur Mindset)

Botschaft: KI ist ein zusätzliches Werkzeug am Gürtel eines erfahrenen Engineers. Du führst, die KI führt aus.

| Inhalt (Datei in `pages/`) | Kernzitat | Einordnung |
|---|---|---|
| Ziel (`000`) | "infuse AI into your daily work": Refactoring, Migration, Research, Review, Testing | Lernziel |
| Qualitätsdreieck (`015`) | "AI is the first thing I've seen that genuinely **shifts the trade-off**", ausdrücklich "a working hypothesis" | persönliche These, so kennzeichnen. "For 20+ years: pick any two" ist eine Faustregel ohne Quelle |
| Vorhersagbarkeit (`015`) | Ohne sie hilft KI nur, "**technical debt faster**" zu liefern | Brücke zu den Technik-Lektionen |
| Mythos "The model understands me" (`020`) | "every answer becomes a *hypothesis to verify*" | Haltung übernehmen, Token-Mechanik nicht. ELIZA-Effekt: nicht nachgeprüft |
| Mythos "AI replaces me" (`020`) | "AI **changes how you work**", "It **cannot** set quality standards or verify your requirements", "*You* lead. You become the **conductor**." | Kern der Lesson. "cannot" ist absolut formuliert |
| Tool-Belt (`030`) | Coding, Testing, Architecting, UI/UX/A11y, Requirements, Leadership, plus AI. "**Extension**" und "**Amplifier**" | Kern der Lesson |
| Mindset Shift (`030`) | "You don't become an AI engineer. You become **an engineer with AI on the belt**." | stärkster Merksatz |
| Tower of Babel (`030`) | "Everyone produces. Fewer people can explain. Nobody is confident to delete." | Quelle: [Post von Daniel Marbach](https://www.linkedin.com/feed/update/urn:li:activity:7461771905784606720/), erreichbar. **abweichend:** Im Bild steht "Nobody wants to delete". Das Bild ist laut Marbach KI-generiert, Nutzungsrecht klären |

Aus den Sprechernotizen: "the time we spent lovingly typing code is shrinking. What grows: system design, requirements engineering, evaluation, leadership."

**Bewusst ausgeschlossen:**

| Ausgeschlossen | Grund / Ziel |
|---|---|
| Vektorraum, Token Prediction (`020`) | Technik, Lesson "How LLMs Work" |
| Context Window, Context Rot, "200K bis 2M Tokens", "30–60 %" (`020`, `050`) | Technik, Context Engineering. Zahlen **nicht geprüft** |
| Agent Loop, EOS, Stop-Bedingungen, `/goals` (`040`) | Technik, Agenten/Loops (auch "Who says done?" in HITL). Nicht geprüft |
| High-Quality Context, System vs. User Prompt (`060`) | Prompt und Context Engineering |
| Rules vs. Skills, AGENTS.md, Skill Anatomy (`070`–`085`) | Skills-Lektion. Aussagen wie "Claude Code has no native support" nicht geprüft |
| Speaker-Folie (`010`) | Person, nicht Mindset |

### 2.3 Folie 3: Linus Torvalds

Eingebettet ist ein [65-Sekunden-Short](https://www.youtube.com/watch?v=VtRHKzVz-Y8) des Kanals "CusDeb | CDMAG" (25.11.2026), ein bearbeiteter Auszug. Original: [Linux-Foundation-Keynote mit Dirk Hohndel](https://www.youtube.com/watch?v=0PSA2LFFlvk&t=2131s) (hochgeladen 03.11.2026), nach [The Next Web](https://thenextweb.com/news/torvalds-ai-assisted-by-tag-utterly-stupid-open-source-summit) am 9. Oktober 2026 auf dem Open Source Summit Europe in Prag.

Wortlaut ab ca. 36:14 (automatische Untertitel, leicht von Füllwörtern bereinigt, **vor Übernahme auf eine Folie gegenhören**):

> "I do think it's a really interesting tool and I think it's very useful. And I think it's a gateway drug and I think it's also a way to do really good code. But if you want to get to the really good code, I think you need to get to the understand the code part, too. And use AI as a tool, not just as a toy. But using it as a toy to kind of get into it might be a really good way to."

Weitere Stellen aus demselben Gespräch:

- 30:47: "I used to think it's just not very good [...] to the point where I am now where I actually really like using AI."
- 34:05: "I think that you need to be very careful using AI when you're doing something real and important, but I love the concept of AI as a gateway drug into programming."
- Beispiel: Die UI für sein Gitarrenpedal. Der erste Versuch war "horrendous", gut wurde es, weil er wusste, was er wollte, und eine eigene, verstandene Lösung als Vorlage gab.

| Prüfung | Status |
|---|---|
| Inhalt des Shorts entspricht dem Original (ca. 35:31 bis 36:40) | **verifiziert** |
| Videobeschreibung und Alt-Text: "Otherwise, it's nothing more than a toy." | **abweichend:** Torvalds nennt den spielerischen Einstieg ausdrücklich gut |
| Kontext | Der Short lässt die Warnung bei 34:05 und die Einschränkung "toy projects" weg |
| Rechte | Dritt-Upload von Linux-Foundation-Material. Alternative: Original mit Start- und Endzeit einbetten |

### 2.4 Folie 4: Anthropic

[Bloomberg Originals, The Circuit mit Emily Chang](https://www.youtube.com/watch?v=v1wZwxY3CMg) (10.06.2026). Ausschnitt 17:21 bis 18:36:

- Chang: "AI could eliminate half of all entry level white collar jobs in the next one to five years. That was a year ago. [...] Is it still 50% or is it higher?"
- Dario Amodei: "I'm still pretty concerned. [...] we are seeing right now that AI is making people more productive. But that's the usual hump. You automate 90% of the job, great people are 10 times more productive in the other 10% [...]. But eventually it gets close to a hundred percent."
- Ab ca. 18:05 **Boris Cherny** (Entwickler von Claude Code, im Film bei 12:07 vorgestellt): "there may be some people that it's not making more productive, that it's better for the AI to just do the thing." Auf "How does that sit with you?": "It's very uncomfortable." Und: "Ultimately, it's up to society to solve it."

Zitate aus automatischen Untertiteln. Die Sprecherzuordnung ab 18:05 beruht auf Standbildern und der Einführung im Film.

| Prüfung | Status |
|---|---|
| "Sorgen, was ohne Regulierung mit der Gesellschaft passieren könnte" | **abweichend:** Im Ausschnitt fällt Regulierung nicht. Es geht um Jobverlust und gesellschaftliche Verantwortung |
| Regulierung im selben Video | erst ab ca. [36:44](https://www.youtube.com/watch?v=v1wZwxY3CMg&t=2204s) (Dario Amodei): "I'm scared of companies having it, but I'm also scared of government having it. And then, you know, we need basic regulation of the technology." Danach: verpflichtende Tests vor Release |
| Kurz vor dem Ausschnitt (ca. 17:00) | Amodei: sehr schnelles BIP-Wachstum bei hoher Arbeitslosigkeit und Ungleichheit (Rückblende vom 20.01.2026) |
| 50-%-Prognose | **verifiziert** als Amodeis Prognose: [Axios, 28.05.2025](https://www.axios.com/2025/05/28/ai-jobs-white-collar-unemployment-anthropic) (Suchauszug). Eine Prognose, kein Messwert |
| "$965 Billion" im Videotitel | **verifiziert:** [Series H, CNBC 28.05.2026](https://www.cnbc.com/2026/05/28/anthropic-open-ai-startup-value.html) (Suchauszug) |
| "70 % of Americans think AI will kill jobs, nearly a third theirs" (16:53, außerhalb des Ausschnitts) | **verifiziert** laut [Quinnipiac, März 2026](https://poll.qu.edu/images/polling/us/us03302026_uaio53.pdf) (Suchauszug; die knapp 30 % beziehen sich auf Beschäftigte) |
| Speaker Note "Software Engineers are concerned with rapid development of AI." | als Zusammenfassung zu allgemein: Es äußern sich zwei Anthropic-Leute, nicht "Software Engineers" |

Amodeis Originaltexte (persönliche Essays, keine Firmenpositionen):

- [The Adolescence of Technology](https://darioamodei.com/essay/the-adolescence-of-technology) (Januar 2026), **verifiziert:** "AI will disrupt 50% of entry-level white-collar jobs over 1–5 years"; Sorge vor einer arbeitslosen oder schlecht bezahlten "underclass"; Risiko "causing mass unemployment or radically concentrating wealth"; "I firmly believe that government actions will also be required to some extent", zugleich "It's also common for regulations to backfire".
- [Policy on the AI Exponential](https://darioamodei.com/post/policy-on-the-ai-exponential) (Juni 2026), **verifiziert:** "enduring job displacement is undesirable and dangerous"; Risiko einer Welt im "hypergrowth, hyper-inequality setting"; "Frontier AI models, like airplanes, should be required to go through technical testing and auditing".

Die beiden Essays sind die passende Quelle, falls die Folie wirklich "ohne Regulierung" sagen soll.

### 2.5 Folie 5: "AI may help to make you faster, but not better…"

**Nicht belegbar** als Zitat: kein Urheber auf Folie oder in den Notizen, exakte Suche ohne Treffer. Vermutlich eigene Formulierung. Beide Hälften sind nur mit Einschränkungen haltbar:

| Evidenz | Aussage | Einschränkung |
|---|---|---|
| [Anthropic, 29.01.2026](https://www.anthropic.com/research/AI-assistance-coding-skills), RCT mit 52 meist Junior-Devs | Nicht signifikant schneller, aber schlechteres Verständnis (Quiz 50 % vs. 67 %). "didn't guarantee a lower score" je nach Nutzungsweise | kurze Aufgabe, neue Bibliothek. Passt am besten zu "better" im Sinne von Können |
| [METR, Juli 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) | 16 erfahrene OSS-Devs 19 % **langsamer**, glaubten 20 % schneller zu sein | **veraltet**, von METR selbst so markiert |
| [METR, Feb. 2026](https://metr.org/blog/2026-02-24-uplift-update/) | Tendenz zur Beschleunigung (-18 % bzw. -4 % Zeit, Intervalle schließen null ein) | laut METR "only very weak evidence" wegen Selektion |
| METR, Mai 2026 (auf der Feb.-Seite verlinkt) | Selbstauskunft: 1,4–2× Wert der Arbeit | nur Zusammenfassung gesehen, Selbsteinschätzung |
| [DORA 2025](https://blog.google/technology/developers/dora-report-2025/) | 90 % nutzen KI, über 80 % fühlen sich produktiver, 59 % sehen positive Wirkung auf Codequalität, 30 % vertrauen KI-Code wenig oder gar nicht. KI als "mirror and a multiplier" | Umfrage. Widerspricht einem pauschalen "not better". Höhere Delivery-Instabilität nur aus Suchauszug |

### 2.6 Aktuelle Zahlen als Ersatz

- [Stack Overflow Survey 2026](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/): 62 % sehen KI mindestens "somewhat positively" (täglich Nutzende 71 %); 66 % nutzen Coding Agents. Nicht direkt mit 2024 vergleichbar.
- DORA: Der Jahresbericht 2025 ist der jüngste gefundene. Einen "State of AI-assisted Software Development 2026" habe ich nicht gefunden.

## 3. Überschneidungen und Widersprüche

**Einig sind sich die Quellen:**

- Verstehen und Verifizieren bleiben Aufgabe des Menschen (Torvalds, Talk, Anthropic-Skill-Studie).
- KI ist Werkzeug und Verstärker (Torvalds "tool", Talk "Extension/Amplifier", DORA "multiplier").
- Aufgaben verschieben sich zu Architektur, Requirements, Bewertung (Lesson, Talk).

**Spannungen, die die Lesson auflösen oder offen zeigen muss:**

| Spannung | Seite A | Seite B |
|---|---|---|
| Ersetzt KI uns? | Lesson und Talk: nein, Evolution | Folie 4: Amodei sieht Automatisierung "close to a hundred percent" |
| Produktivität | Lesson: 2–3× | Folie 5: schneller, nicht besser. Studienlage gemischt |
| Qualität | Talk: Dreieck verschiebt sich, wenn Output vorhersagbar ist | Folie 5 und Tower of Babel: Tempo ohne Verständnis |
| Einstieg | Torvalds: Spielen ist ein guter Anfang | Anthropic-Studie: Delegieren kann Lernen bremsen |

**Andere Lektionen:**

- `lessons/00` (Setup-Tasks) hat keine Mindset-Inhalte. `lessons/01-prompte-engineering` behandelt Prompting.
- [HITL-Konzept](../../concepts/human-in-the-loop.md): "Wer Arbeit abgeben will, braucht einen Prozess, dem er trauen kann." Natürlicher Anschluss, "Who says done?" nicht vorwegnehmen.
- Slidev-Submodul: `011` Modelle, `02` LLMs, `04` Prompting, `06` Context, `07` Skills, `08` Code Agents, `09` MCP, `10` Agentic Workflow, `11` Evals. `04`, `07` und `10` enthalten eigene Produktivitätszahlen (z. B. "10x more productive", "90% fewer critical bugs"). **Nicht geprüft, nicht übernehmen.**

## 4. Videobestand

Erreichbarkeit am 05.12.2026 über YouTube-oEmbed geprüft.

| Video | Fundort | Ausschnitt | Status |
|---|---|---|---|
| [Linus on AI as a tool Vs toy](https://www.youtube.com/watch?v=VtRHKzVz-Y8) (65 s) | Google-Deck, Folie 3 | ganz | erreichbar |
| [Original-Keynote Torvalds/Hohndel](https://www.youtube.com/watch?v=0PSA2LFFlvk) | nur im Short als Credit (ohne Link) | Stelle: 35:31 bis 36:40 | erreichbar |
| [Inside Anthropic \| The Circuit](https://www.youtube.com/watch?v=v1wZwxY3CMg) (47:40) | Google-Deck, Folie 4 | 17:21 bis 18:36 | erreichbar |
| Slidev-Lesson | keine Videos | | |
| Talk | keine Videos | | |

(`uFdxw4Se-A8` in `lessons/11-evals` gehört nicht zum Mindset-Thema.)

**Platzhalter für Videos, die du noch nennst:** `[VIDEO P1]`, `[VIDEO P2]`, `[VIDEO P3]`. Anzahl und Position sind offen. Es wurden keine Ersatzvideos gesucht.

## 5. NVIDIA / Jensen Huang

**Kein Video des NVIDIA-CEOs gefunden.** Geprüft:

- Arbeitsverzeichnis des Repos inklusive Submodule (Textsuche nach `nvidia`, `jensen`, `huang`, ohne `node_modules` und Lockfiles) und Git-Historie aller lokal bekannten Branches von Haupt-Repo und Slidev-Submodul: keine Treffer.
- Mindset-Deck: kein Video, Link oder Text dazu.
- Drive-Volltextsuche "Jensen Huang": keine Treffer. "NVIDIA" in Präsentationen: nur alte, themenfremde Decks (Tensorflow, Kubernetes).
- Talk: die gelesenen Seiten und Komponenten enthalten nichts dazu.

**Einzige Berührung:** Im Anthropic-Video zitiert Chang ab ca. 18:42 Jensen Huang ("you're conflating tasks with jobs. AI is creating jobs"). Das liegt **kurz nach** dem eingestellten Ende (18:36). Beim Weiterlaufenlassen wäre es zu hören.

Nicht geprüft: Inhalte auf der workshops.de-Plattform und gebaute PDFs.

## 6. Nicht übernehmen oder erst nachbessern

- **Streichen:** "2–3×", McKinsey-Zeile, "Industry observation"-Zitat.
- **Ersetzen:** GitHub 2022 und Stack Overflow 2023/2024 durch datierte, aktuelle Zahlen (2.5, 2.6).
- **Korrigieren:** Rahmung von Folie 4 (Jobs statt Regulierung, zwei Sprecher).
- **Als These markieren:** Folie 5, Qualitätsdreieck, "Monkey work verschwindet".
- **Alt wirkt:** "From Copilot to ChatGPT", "Collaborates with AI pair programmer" beschreibt den Stand vor Coding Agents (Einschätzung).

## 7. Vorschlag für den roten Faden (nur Vorschlag)

Eine Leitfrage je Schritt, Folientext Englisch, ohne Task. Orientiert an der [Didaktik des slide-creator](../../../.claude/skills/slide-creator/references/didactics.md).

| Nr. | Schritt | Inhalt | Layout | Material |
|---|---|---|---|---|
| 1 | Wo stehst du? | Frage in die Runde: Neugier, Skepsis, Sorge? | Why | Lesson "fear and uncertainty" |
| 2 | Die Sorge ist echt | Anthropic-Ausschnitt, danach eine datierte Zahl zum Berufseinstieg | Video, Main point | Folie 4, `[VIDEO P1]` |
| 3 | Was wissen wir wirklich? | Schneller? Besser? Gemischte Evidenz mit Jahreszahlen | Title and half body | 2.5, 2.6 |
| 4 | These | "AI may help to make you faster, but not better…" Wovon hängt das ab? | Main point | Folie 5 |
| 5 | Werkzeug oder Spielzeug | Torvalds: spielen ist ok, gut wird es mit Verständnis | Video | Folie 3, `[VIDEO P2]` |
| 6 | Mythos und Realität | "AI replaces me" vs. "You lead"; jede Antwort ist eine Hypothese | Title and half body | Talk `020` |
| 7 | Mindset Shift | Tool-Belt, Extension/Amplifier, "an engineer with AI on the belt" | Schaubild, Main point | Talk `030` |
| 8 | Wenn wir es falsch machen | Tower of Babel | What-If | Talk `030` |
| 9 | Was bleibt, wohin geht es? | Verstehen, verifizieren, führen. Vorhersagbarkeit als Thema der nächsten Lektionen, Qualitätsdreieck als Arbeitshypothese | Lessons Learned | Talk `015`, `[VIDEO P3]` |

Gesellschaft und Regulierung nur als kurzer Exkurs nach Schritt 2, falls gewünscht.

## 8. Offene Fragen

1. Soll Folie 4 beim Thema Jobs bleiben oder wirklich Regulierung zeigen (dann Ausschnitt ab ca. 36:44 und/oder Essay-Zitat)?
2. Ist das Folie-5-Zitat deine eigene These, oder gibt es eine Quelle, die du im Kopf hast?
3. Torvalds: Short behalten oder Original mit Zeitmarken einbetten (inklusive Warnung bei 34:05)?
4. Wo liegt die "bestehende Version" mit dem NVIDIA-Video? Hier wurde keine gefunden.
5. Welche Videos kommen dazu, und an welche Stelle?
6. Sollen Zahlen überhaupt auf die Folien? Sie veralten schnell.
7. Folie 2 (Planungsfolie) überspringen? Wie soll die Lesson im Repo heißen, und braucht sie einen Task?
8. Darf das KI-generierte Tower-of-Babel-Bild aus dem LinkedIn-Post verwendet werden, oder soll ein eigenes Schaubild entstehen?

## 9. Grenzen der Recherche

- Videos wurden über automatische Untertitel und einzelne Standbilder geprüft, nicht angehört. Die anderen Videoteile wurden nur stichwortartig durchsucht.
- McKinsey: Seite nicht ladbar.
- Als "Suchauszug" markierte Angaben stammen aus Suchergebnissen, nicht aus dem geöffneten Original.
- The Adolescence of Technology: nur die genannten Zitate im Rohtext geprüft, nicht der ganze Essay gelesen.
- Mehrere Webseiten wurden über ein zusammenfassendes Abrufwerkzeug gelesen. Wörtliche Zitate vor der Folie auf der Seite prüfen.
