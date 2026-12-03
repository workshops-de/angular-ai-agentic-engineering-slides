# Prompt-Techniken in den Angular Skills

Grundlage: der im Repo installierte `angular-developer` (Commit `97c663a`, siehe `skills-lock.json`) mit `SKILL.md` und dem Fließtext aller 44 Referenzen, dazu `angular-new-app` von GitHub. Codeblöcke wurden nicht vollständig gelesen. Die Zuordnung ist eine Einordnung, die Skills selbst benennen keine Techniken.

Pfade unten relativ zu `.claude/skills/angular-developer/`.

## 1. Die fünf Techniken aus den vorhandenen Folien

| Technik | Vorkommen | Fundstelle und Zitat |
|---------|-----------|----------------------|
| **Role** | selten | `angular-new-app`: "You are an expert in TypeScript, Angular, and scalable web application development." · `references/angular-aria.md:5`: "As an AI Agent, your role is to provide the HTML structure and CSS styling" |
| **Instruction** | überall | `SKILL.md:16`: "Once you finish generating code, run `ng build`" · `references/tailwind-css.md:5`: "ALWAYS focus on Tailwind CSS v4 practices" |
| **Few-Shot** (im weiten Sinn) | häufig | `references/signal-forms.md:513`: Tabelle "WRONG" / "RIGHT" · ab Zeile 760: Build-Fehler mit Lösung · `references/injection-context.md`: ✅ / ❌ im Code |
| **Chain-of-Thought** | nicht gefunden | Der Skill gibt Schritte vor, statt das Modell zum Überlegen aufzufordern. |
| **Iterative** | nicht als Dialog | Am nächsten: `references/migrations.md:26`, drei Phasen mit Build-Prüfung dazwischen |

## 2. Weitere Muster, die der Skill nutzt

| Muster | Was es bewirkt | Fundstelle und Zitat |
|--------|----------------|----------------------|
| **Schrittfolge** | feste Reihenfolge | `references/migrations.md:26`: "You **MUST** perform this in three discrete stages" |
| **Entscheidungsregel** | wählt je nach Lage | `SKILL.md:25-42`: Step 1 bis 3 mit IF-Bedingungen |
| **Erst prüfen, dann handeln** | passt sich dem Projekt an | `SKILL.md:12`: "Always analyze the project's Angular version" · `references/naming-conventions.md:9`: "Prioritize Existing Conventions" |
| **Negative Regel** | verhindert typische Fehler | `references/effects.md:15`: "DO NOT use effects to propagate state." · `references/pipes.md:29`: "Do NOT inject pipe classes" |
| **Begründung** | Regel wird übertragbar | `references/effects.md:16`: "This causes ... errors and infinite loops." |
| **Betonung** | Gewichtung | "CRITICAL", "MUST", "IMPORTANT", vor allem in `references/signal-forms.md` |
| **Bedingung für die Anwendung** | begrenzt den Geltungsbereich | `references/e2e-testing.md:4`: "Only use the setup guidelines in this file if there is no existing E2E testing framework" · `references/error-boundary.md:3`: "requires Angular v22.2 or newer" |
| **Fallback** | sichere Wahl bei Unklarheit | `references/naming-conventions.md:72`: "If unsure, use the traditional role suffix style" · `SKILL.md:59`: sonst Doku auf angular.dev lesen |
| **Selbstprüfung** | Fehler werden bemerkt | `SKILL.md:16`: "If there are errors, analyze the error messages and fix them" |
| **Verweis statt Inhalt** | spart Kontext | `SKILL.md`: "Read [signal-forms.md]" |
| **Entscheidungstabelle** | kompakte Auswahl | `references/rendering-strategies.md`: "Decision Matrix" |

Ein **festes Ausgabeformat** habe ich nicht gefunden. Die vorhandenen Folien nennen es als vierten Schritt ("Define Output").

## 3. Stoff zum kritischen Lesen

| Beobachtung | Fundstellen |
|-------------|-------------|
| Signal Forms: "für alle Formulare" gegen "bei bestehenden Formularen bei der Strategie bleiben" | `references/signal-forms.md:5` gegen `SKILL.md:81` |
| Signal Forms: "v21+" gegen "stable in Angular v22" | `references/signal-forms.md:3` gegen `SKILL.md:23` |
| Services: `@Service` empfohlen, an anderer Stelle `@Injectable` mit `providedIn: 'root'` als häufigster Weg | `references/creating-services.md:33` gegen `references/defining-providers.md:7` |
| Projektspezifischer Text in einem allgemeinen Skill: "in this repository", "This project follows" | `references/testing-fundamentals.md:3` und `:7` |

Lernpunkt: Ein Skill ist ein Prompt, den Menschen pflegen. Er kann Widersprüche enthalten, auch wenn er vom Framework-Team kommt.

## 4. Vorschlag für den Unterricht

**Technik-Safari** mit drei Dateien statt allen 44:

| Datei | Dort zu finden |
|-------|----------------|
| `SKILL.md` | Entscheidungsregel, Selbstprüfung, Verweise, Fallback |
| `references/signal-forms.md` (nur Ausschnitte, die Datei ist lang) | Betonung, negative Regeln, WRONG/RIGHT, Widerspruch zu `SKILL.md` |
| `references/migrations.md` | Schrittfolge mit Prüfung |

Auswertungsfragen:

1. Welche bekannte Technik fehlt? Warum wohl?
2. Welches Muster würdet ihr in eure AGENTS.md übernehmen?
3. Wo widerspricht sich der Skill?

Chain-of-Thought und Iteration werden danach ergänzt: als Techniken für den **Prompt im Gespräch**.
