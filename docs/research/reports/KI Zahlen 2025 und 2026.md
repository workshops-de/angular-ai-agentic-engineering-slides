# Prüfen schlägt Bauchgefühl: drei belastbare Zahlen

Für eine Folie tragen drei Zahlen eine gemeinsame Botschaft: **Gefühltes Tempo täuscht, generierter Code braucht Prüfung, und Entwickler vertrauen KI vor allem dann, wenn sie das Ergebnis prüfen können.** Das sind METRs Wahrnehmungslücke (2025), Veracodes Sicherheitsbenchmark (2026) und die Vertrauensfrage des Stack Overflow Survey (2026), alle am Originaltext geprüft. Keine ist Angular-spezifisch, und keine belegt, wie viel schneller KI heute macht. Für Skill-Entwicklung erfüllt keine gefundene Zahl die Datumsvorgabe nachweislich. Beim Berufseinstieg fallen die bekanntesten Werte heraus, weil ihre Daten vor 2025 beginnen. Stand: 5. Dezember 2026.

## Die Folie: schneller, sicher, vertrauenswürdig?

```text
Trust, but verify

19% slower, felt 20% faster
Experienced open-source developers with early-2025 AI tools
METR, randomized trial, 2025 (n = 16)

~38% of test coding tasks produced a vulnerability
18 models, no security guidance in the prompt
Veracode, Fall 2026 benchmark

48% trust AI when they can easily verify the output
Only 7% trust it with many tasks incl. important decisions
Stack Overflow Developer Survey, 2026 (n = 14,304)
```

| Zahl | Erhebung / Veröffentlichung | Das muss mündlich dazu |
|---|---|---|
| **19 % langsamer, gefühlt 20 % schneller** ([METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)) | [Februar bis Juni 2025](https://arxiv.org/html/2507.09089) / Juli 2025 | 16 Personen, 246 Issues in eigenen großen Repositories. METR nennt das Ergebnis inzwischen selbst veraltet |
| **~38 % der Testaufgaben mit Schwachstelle** ([Veracode](https://www.veracode.com/blog/fall-2026-genai-code-security)) | Snapshot Herbst 2026 / 29.10.2026. Exakte Testtage nennt die Seite nicht | Anbieter von Security-Tools. Python, C#, JavaScript, Java, vier Schwachstellenklassen. Kein Anteil an Produktionscode |
| **48 % / 7 % Vertrauen** ([Stack Overflow](https://survey.stackoverflow.co/2026/ai/data/ai-trust)) | [23.06. bis 05.08.2026](https://survey.stackoverflow.co/2026/methodology) / Oktober 2026 | Selbstauskunft, selbstselektierte Stichprobe. Die Antworten schließen sich aus (Einfachauswahl) |

Die METR-Zahl ist die einprägsamste und die angreifbarste. Sie taugt als Beleg dafür, dass **Selbsteinschätzung keine Messung ist**, nicht als Aussage "KI macht langsamer". Die [Nachfolgestudie ab August 2025](https://metr.org/blog/2026-02-24-uplift-update/) tendiert zur Beschleunigung (-18 % bzw. -4 % Bearbeitungszeit), beide Konfidenzintervalle schließen null ein, und METR nennt die Daten wegen Selektionseffekten ein unzuverlässiges Signal. Gleichzeitig hält METR eine heute höhere Beschleunigung als Anfang 2025 für wahrscheinlich. Das gehört in die Sprechernotiz.

## Produktivität und Qualität: viel Output, offene Wirkung

Eine saubere, aktuelle Zahl "KI macht X % schneller" gibt es in diesem Material nicht. Selbstauskünfte sind hoch: **Mehr als 80 % der Befragten fühlen sich produktiver**, über 40 % davon allerdings nur "slightly" ([DORA 2025](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf), Befragung Juni/Juli 2025, knapp 5.000 Personen). Derselbe Bericht findet mehr Delivery-Durchsatz **und mehr Instabilität**, als Korrelation und ohne griffigen Prozentwert. Als qualitativer Satz ist das folientauglich.

Telemetrie zeigt, wie wacklig Einzelwerte sind. Faros meldete im April 2026 +242,7 % Incidents pro PR (zwei Jahre Daten, damit ausgeschlossen). Im [Folgebericht über die letzten zwölf Monate](https://www.faros.ai/blog/ai-speed-trap-takeaways) (September 2026) sind es **+14,5 % pro PR, aber +125,4 % Incidents pro Monat**. Die Werte stehen so im Original, bleiben aber korrelative Anbieterdaten ohne genannte Stichtage. Sie gehören nicht auf die Folie.

Für TypeScript- und Angular-Teams ist als Qualitätswert noch Veracodes XSS-Ergebnis interessant: Die [mittlere Bestehensquote bei Cross-Site-Scripting liegt bei 18 %](https://www.veracode.com/blog/fall-2026-genai-code-security). Angulars Template-Sanitization misst der Benchmark nicht mit, auf Angular-Apps lässt sich der Wert daher nicht übertragen.

## Verbreitung ist hoch, Vertrauen bedingt

**83 % nutzen bei der Arbeit mindestens ein KI-Tool, 66 % Coding-Assistenten oder -Agenten**, 26 % Agenten oder automatisierte Workflows ([Stack Overflow 2026](https://survey.stackoverflow.co/2026/ai/data), n = 17.464). Die 66 % sind kein reiner Agenten-Wert. Die oft zitierten 73 % tägliche Nutzung beziehen sich nur auf Menschen, die solche Tools verwenden. Auf GitHub begannen im [September 2026 mehr als 40 % der Pull Requests mit einem Agenten-Entwurf](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/), im März waren es 17 %. Das ist Plattform-Telemetrie des Copilot-Anbieters und zählt nur erkennbare Agenten.

Als Ersatzzahl mit Alltagsbezug eignet sich der [Survey 2025](https://survey.stackoverflow.co/2025/ai): **66 % ärgern sich über Lösungen, die "almost right, but not quite" sind**. Dort misstrauten 46 % der Genauigkeit von KI, 33 % vertrauten ihr. Diese Frage wurde 2026 anders gestellt, also keinen Trend von 2025 nach 2026 zeichnen.

## Berufseinstieg und Skills: die dünnste Datenlage

Wer eine Arbeitsmarktzahl braucht, etwa neben einem Video zur Jobsorge, nimmt diese: **Nur 4,5 % der US-Stellenanzeigen in der Softwareentwicklung waren im Q1 2026 Einstiegsstellen** ([Indeed Hiring Lab](https://hiringlab.indeed.com/2026/07/23/the-labor-market-is-tilting-toward-seniority/), Juli 2026, am Original geprüft). Folientext: `Only 4.5% of US software development job postings were entry-level (Indeed, Q1 2026)`. Das ist eine Momentaufnahme aus einer algorithmischen Klassifikation von Anzeigen. Sie zeigt weder einen Rückgang noch einen KI-Effekt.

Für Deutschland liegen zwei Werte vor, laut Recherchenotizen am Originaltext gelesen. 2025 waren [rund 54.000 IKT-Fachleute arbeitslos gemeldet](https://statistik.arbeitsagentur.de/DE/Statischer-Content/Statistiken/Themen-im-Fokus/Berufe/AkademikerInnen/Berufsgruppen/Generische-Publikationen/2-2-Informatik.pdf?__blob=publicationFile) (Bundesagentur für Arbeit), ohne Aufschlüsselung nach Einstieg oder KI. Von den Unternehmen, die KI bereits in der IT einsetzen, haben [85 % bislang keine IT-Stellen deswegen abgebaut](https://www.bitkom.org/sites/main/files/2026-09/bitkom-studienbericht-arbeitsmarkt-it-fachkraefte-2026.pdf) (Bitkom 2026, nur n = 134).

Zur Skill-Entwicklung ist die stärkste Studie ein [Anthropic-Experiment mit 52 Personen](https://www.anthropic.com/research/AI-assistance-coding-skills): Beim Lernen einer neuen Python-Bibliothek erreichte die KI-Gruppe im Quiz 50 %, die Vergleichsgruppe 67 %, ohne signifikanten Zeitgewinn. **Nachzuprüfen:** Weder die Notizen noch der [Preprint](https://arxiv.org/html/2601.20245) liefern ein Erhebungsdatum. Veröffentlicht wurde 2026, getestet mit einem GPT-4o-Chat statt mit Agenten. Blog (17 % schlechter) und Preprint v3 (15,4 %) rechnen zudem verschieden. Erst nach Klärung des Datums bei den Autoren auf eine Folie setzen.

## Was die Datumsregel aussortiert

| Bekannte Zahl | Grund |
|---|---|
| Stanford "Canaries": 19 % Rückstand bei 22- bis 25-Jährigen | [Daten ab 2021](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf), Vergleichspunkt 2022 |
| IAB: Berufseinstieg in KI-exponierten Berufen | [Daten 2021 bis 2025](https://iab-forum.de/ki-als-jobkiller-fuer-berufseinsteiger-entwarnung-mit-vorbehalt/) |
| Indeed Deutschland: -70 % Einstiegsanzeigen | [Vergleich mit 2019](https://hiringlab.indeed.com/de/blog/2026/09/23/berufseinstieg-stellenangebot-sinkt-ausbildungssystem-bietet-einen-anker/) |
| Microsoft: +24 % gemergte PRs mit CLI-Agenten | [Vorperiode ab 1. Oktober 2024](https://arxiv.org/html/2607.01418v1) |
| NBER: +958 % Codezeilen, +20 % Releases | [GitHub-Historie ab 2020](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf), Kontrollgruppen aus dem Vorjahr |
| GitClear: +81 % duplizierte Codeblöcke | [Basisjahr 2023](https://www.gitclear.com/the_ai_code_quality_maintainability_gap) |
| DX: +7,76 % PR-Durchsatz | [Daten ab November 2024](https://getdx.com/report/ai-and-engineering-velocity-a-longitudinal-analysis/) |
| Warnungen und Komplexität nach Agenten- oder Cursor-Einführung | [Daten](https://arxiv.org/html/2601.13597v2) [ab 2024](https://arxiv.org/html/2511.04427v3) |
| TypeScript: Agenten nutzen `any` 9-mal häufiger | [Datensatz beginnt Dezember 2024](https://arxiv.org/html/2602.17955) |

**Nachzuprüfen** bleiben außerdem alle JetBrains-Zahlen 2026 (Originalseiten nicht abrufbar), die Anteile KI-generierten Codes aus [State of JavaScript 2025](https://2025.stateofjs.com/en-US/usage/) und [State of Web Dev AI 2026](https://2026.stateofai.dev/en-US/usage/) (nur über ein zusammenfassendes Abrufwerkzeug gelesen) sowie die [CodeRabbit-Angabe zu 1,7-mal mehr Issues](https://www.coderabbit.ai/blog/state-of-AI-vs-human-code-generation-report) (Erhebungszeitraum fehlt).

## Fazit

Die Datumsregel entfernt genau die spektakulären Vergleiche, denn "vorher gegen nachher" braucht ein Vorher aus der Zeit vor 2025. Übrig bleiben Momentaufnahmen. Für eine Mindset-Lektion reicht das, wenn die Folie eine Haltung stützt (messen, prüfen, verstehen) statt eine Prognose über Tempo oder Jobs.

Die Zahlen altern schnell. Folie mit "Status: December 2026" versehen und vor jedem Workshop prüfen, ob Veracode, Stack Overflow oder METR neuere Werte veröffentlicht haben.
