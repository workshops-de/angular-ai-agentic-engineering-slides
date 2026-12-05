# CopilotKit für Angular Teams

Stand aller Angaben ist der **4. Dezember 2026**. Kennzeichnung im Text: Aussagen mit Link sind an der Primärquelle geprüft, **(Schlussfolgerung)** ist eine eigene Ableitung, **(nicht verifiziert)** wurde nicht belegt. Code wurde nur gegen veröffentlichte Typdefinitionen geprüft (`tsc --noEmit`), **nichts wurde ausgeführt**: kein `ng build`, kein Server, kein LLM-Aufruf.

## Kurzfassung

**Brauchen wir Mastra? Nein.** Die Copilot Runtime bringt mit `BuiltInAgent` einen eigenen Agent Loop mit. Für den Workshop reichen eine Datei `server.ts`, ein LLM-Key und `@copilotkit/angular` ([Angular Quickstart](https://docs.copilotkit.ai/angular)). Mastra lohnt sich erst, wenn Agent-Logik selbst Thema ist (Memory, Workflows, eigenes Studio).

**Wie hängen AG-UI, A2UI und CopilotKit zusammen?** AG-UI ist der Draht zwischen Agent und Oberfläche (Events). A2UI ist ein Format, in dem ein Agent Oberflächen beschreibt; es kann über AG-UI transportiert werden. CopilotKit ist das SDK samt Runtime, das beides implementiert. AG-UI ist für CopilotKit zwingend, A2UI optional.

**Reicht der Angular-Support für einen Workshop? Ja, mit Auflagen.** `@copilotkit/angular` ist offiziell, MIT-lizenziert und signal-basiert. Aber:

1. Es ist ein **0.x-Paket** (aktuell 0.6.0) und unterstützt **nur Angular 22**.
2. Eine **2.0 steht als Release Candidate bereit** (`2.0.0-rc.68`, npm-Tag `next`) und ändert Runtime-Imports, Modellanbindung, Styles und A2UI. Ein GA-Termin wurde nicht gefunden.
3. Eine frische Installation von 0.6.0 zieht **zwei Versionen von `@ag-ui/client`**; die offizielle Headless-Chat-Variante kompiliert dann nicht. Ein `overrides`-Eintrag behebt das im Type Check.
4. **A2UI in Angular ist die wackligste Stelle**: alte Protokollversion 0.9, Zod-3-Zwang, in 2.0 ersetzt.

**Empfehlung:** Hands-on mit `BuiltInAgent`, `CopilotChat`, Agent Context, einem Frontend Tool mit eigener Chart-Komponente und optional Human-in-the-Loop. Diese APIs kompilierten in den Skizzen unverändert gegen 0.6.0 und gegen 2.0.0-rc.68. A2UI nur als Demo oder Folie.

## 1. CopilotKit: drei Teile und ein Protokoll

```mermaid
flowchart LR
    subgraph Browser["Browser (Angular)"]
        UI["CopilotChat / eigene UI"] --- SDK["@copilotkit/angular<br/>Signals, Tools, Renderer"]
        SDK --- CORE["@copilotkit/core<br/>+ @ag-ui/client"]
    end
    subgraph Server["Node-Prozess"]
        RT["Copilot Runtime<br/>@copilotkit/runtime"] --- AG["BuiltInAgent oder<br/>anderer AG-UI-Agent"]
    end
    CORE -- "AG-UI über HTTP/SSE" --> RT
    AG --> LLM["LLM-Provider"]
```

| Teil | Aufgabe |
|---|---|
| Frontend-SDK | Chat-UI, Agent-Zustand als Signals, Registrierung von Tools, Renderern und Context |
| Copilot Runtime | Vertrauenswürdiger Server vor dem Agenten: hält API-Keys, listet Agenten (`/info`), routet Runs, hängt AG-UI-Middleware ein ([Docs](https://docs.copilotkit.ai/backend/copilot-runtime)) |
| Agent | Alles, was `AbstractAgent` aus AG-UI implementiert: `BuiltInAgent`, Framework-Adapter, `HttpAgent` auf einen fremden Server, eigene Klasse ([eigener Agent](https://github.com/CopilotKit/CopilotKit/blob/bc070aec45d37456b923afca6db34ed786d50ce3/showcase/shell-docs/src/content/docs/%28shared%29/backend/custom-ag-ui-agent.mdx)) |

Die Runtime lehnt von sich aus **keine unauthentifizierten Requests ab**; das muss die Anwendung im `onRequest`-Hook tun ([Docs](https://docs.copilotkit.ai/backend/copilot-runtime)). Für den Workshop egal, für Produktion nicht.

Der Browser kann auch **ohne Runtime** direkt mit einem AG-UI-Endpunkt sprechen (`agents` bzw. `selfManagedAgents`). Die Docs nennen die direkte Variante über `agents` ausdrücklich für Entwicklung gedacht, "not recommended for production" und nicht offiziell unterstützt; wer die Verbindung selbst absichert, soll `selfManagedAgents` nehmen. Auth-Hooks und Runtime-Middleware (auch A2UI) fehlen dann ([copilot-runtime.mdx](https://github.com/CopilotKit/CopilotKit/blob/bc070aec45d37456b923afca6db34ed786d50ce3/showcase/shell-docs/src/content/docs/%28shared%29/backend/copilot-runtime.mdx)).

### Der Ablauf, den man als Trainer kennen muss: Frontend Tools

1. Die Angular-App registriert ein Tool (Name, Beschreibung, Schema).
2. Beim Run gehen Messages, **Tool-Definitionen**, Context und State als `RunAgentInput` an die Runtime.
3. Das Modell ruft das Tool auf; der Aufruf streamt als `TOOL_CALL_*`-Events in den Browser. Eine registrierte Komponente rendert schon während die Argumente eintreffen.
4. Der **Handler läuft im Browser**, und zwar im Angular Injection Context der Registrierung: `inject()` ist darin erlaubt ([copilotkit.ts, 0.6.0](https://github.com/CopilotKit/CopilotKit/blob/angular/v0.6.0/packages/angular/src/lib/copilotkit.ts)).
5. Das Ergebnis wird zur Tool-Message (Objekte als JSON-String), und der Client startet einen **Folge-Run**, außer bei `followUp: false` ([run-handler.ts](https://github.com/CopilotKit/CopilotKit/blob/bc070aec45d37456b923afca6db34ed786d50ce3/packages/core/src/core/run-handler.ts), [tool-result-content.ts](https://github.com/CopilotKit/CopilotKit/blob/bc070aec45d37456b923afca6db34ed786d50ce3/packages/core/src/core/tool-result-content.ts)).

Zwei Fallen: Ein Server Tool gewinnt jede Namenskollision mit einem Frontend Tool, und `maxSteps` des `BuiltInAgent` steht standardmäßig auf 1, was bei verketteten Server Tools zu wenig ist ([Server Tools](https://docs.copilotkit.ai/integrations/built-in-agent/server-tools)).

## 2. Stand des Angular-Supports

### Paket, Versionen, Reife

| Punkt | Befund | Beleg |
|---|---|---|
| Paket | `@copilotkit/angular`, offiziell, im Monorepo unter `packages/angular` | [npm](https://www.npmjs.com/package/@copilotkit/angular), [Source](https://github.com/CopilotKit/CopilotKit/tree/angular/v0.6.0/packages/angular) |
| Version | `latest` 0.6.0 (15.10.2026), `next` 2.0.0-rc.68 (20.11.2026) | npm Registry |
| Historie | 11 stabile Releases von 0.1.1 (18.06.2026) bis 0.6.0 | npm Registry |
| Stabilität | Eigene Versionslinie; ein 0.x-Scope darf in jedem Minor brechen | [VERSIONING.md](https://github.com/CopilotKit/CopilotKit/blob/bc070aec45d37456b923afca6db34ed786d50ce3/VERSIONING.md) |
| Angular | 0.6.0: nur `^22` (Peer). Bis 0.2.0: 19 bis 21; 0.3.x: 20 bis 22; ab 0.4.0 nur 22 | [package.json](https://github.com/CopilotKit/CopilotKit/blob/angular/v0.6.0/packages/angular/package.json), npm Registry |
| Peers | `@angular/core`, `common`, `cdk`; `rxjs ^7.8` | ebd. |
| Signals, standalone, zoneless | Standalone-Komponenten, Signal-APIs, zoneless und SSR dokumentiert | [README](https://github.com/CopilotKit/CopilotKit/blob/angular/v0.6.0/packages/angular/README.md), [Production/Lifecycle](https://docs.copilotkit.ai/reference/angular/production-lifecycle) |
| Alte Pakete | `@copilotkitnext/angular` (1.54.3, Lizenzfeld "Commercial") nicht verwenden. Eine gepflegte Community-Alternative tauchte in der npm-Suche nicht auf | npm Registry |

### APIs im Vergleich mit React

Angular-Namen aus den veröffentlichten Typen von 0.6.0, React-Namen aus [react-core v2 hooks](https://github.com/CopilotKit/CopilotKit/tree/bc070aec45d37456b923afca6db34ed786d50ce3/packages/react-core/src/v2/hooks).

| Fähigkeit | React | Angular | Bemerkung |
|---|---|---|---|
| Chat UI | `CopilotChat`, Sidebar, Popup | `<copilot-chat>`, `<copilot-sidebar>`, `<copilot-popup>`, `CopilotChatView`, Slots | vorhanden |
| Headless | `useAgent` | `injectAgentStore(id)`, `CopilotKit.core.runAgent` | kein `sendMessage` ([#6507](https://github.com/CopilotKit/CopilotKit/issues/6507)), State untypisiert (`unknown`) |
| Frontend Tools | `useFrontendTool` | `registerFrontendTool` | vorhanden |
| Komponente als Tool | `useComponent` | `registerComponent` | vorhanden |
| Tool Rendering | `useRenderTool` | `registerRenderToolCall` (`"*"` als Wildcard) | vorhanden |
| Agent Context ("readables") | `useAgentContext` | `connectAgentContext`, Direktive `copilotkitAgentContext` | vorhanden |
| Human-in-the-Loop | `useHumanInTheLoop`, `useInterrupt` | `registerHumanInTheLoop`, `injectInterrupt` | offen: abgebrochene Anfrage sieht wie Antwort aus ([#8274](https://github.com/CopilotKit/CopilotKit/issues/8274)) |
| Shared State | `useAgent` | `store().state()`, `agent.setState` | Zusammenspiel hängt vom Agenten ab |
| A2UI | eingebaut | `@copilotkit/angular/a2ui` | nur v0.9, siehe Abschnitt 4 |
| Open Generative UI | eingebaut | Option `openGenerativeUI` | vorhanden |
| Suggestions | `useConfigureSuggestions`, `useSuggestions` | `suggestionsConfig`, `CopilotKit.addSuggestionsConfig` | keine eigene Inject-Funktion gefunden |
| Threads, Memories | `useThreads`, `useMemories` | `injectThreads`, `injectMemories` | brauchen CopilotKit Intelligence |
| Eigene Custom-Message-Renderer, Learning-Hooks | vorhanden | keine Entsprechung gefunden | Lücke **(Schlussfolgerung aus den Exporten)** |
| Hashbrown, JSON Render | vorhanden | nicht unterstützt | [A2UI-Seite für Angular](https://docs.copilotkit.ai/angular/generative-ui/a2ui) |

Der Inspector (Debug-Overlay mit Events, Tools, Context) wird in Development-Builds automatisch eingeblendet; abschaltbar mit `enableInspector: false` ([Docs](https://docs.copilotkit.ai/angular/inspector)). Für den Unterricht ist er nützlich.

### Drei Stolpersteine aus dem Type Check

Geprüft mit einer frischen npm-Installation in einem leeren Verzeichnis, TypeScript 6.0, `skipLibCheck`.

**Doppeltes `@ag-ui/client`.** `@copilotkit/angular@0.6.0` pinnt 1.0.2, erlaubt aber `@copilotkit/core@^1.79.1`; aufgelöst wurde 1.91.0, das 1.0.5 mitbringt. Folge: `copilotKit.core.runAgent({ agent: store().agent })` scheitert mit `TS2739: Type 'AbstractAgent' is missing ... from type 'AbstractAgent'`. Mit folgendem Eintrag lief der Type Check fehlerfrei durch (Laufzeit nicht getestet):

```json
"overrides": { "@ag-ui/client": "1.0.5", "@ag-ui/core": "1.0.5" }
```

**A2UI-Kataloge verlangen Zod 3.** `createAngularCatalog` lehnt Zod-4-Schemas und auch `zod/v3` aus einem Zod-4-Paket ab; erst `zod@^3.25` im App-Root kompilierte. Normale Tool-Schemas funktionieren dagegen mit Zod 4.

**Bundle-Größe.** Die Docs warnen, dass eine neue App das Standard-Budget von 1 MB reißen kann ([Quickstart](https://docs.copilotkit.ai/angular)). `bookmonkey-client` hat `maximumError: 1mb`. `provideCopilotKit` gehört an den App-Root (der `CopilotKit`-Service ist `providedIn: 'root'`), lässt sich also nicht einfach in eine Lazy Route schieben **(Schlussfolgerung)**. Budget anheben; die tatsächliche Größe wurde nicht gemessen.

### CopilotKit 2.0

| Änderung | Auswirkung auf den Workshop |
|---|---|
| Runtime: `CopilotKitRuntime` aus `@copilotkit/runtime`, `createCopilotKitNodeListener` aus `@copilotkit/runtime/node` | `server.ts` ändert sich |
| `BuiltInAgent` läuft auf TanStack AI: `model: openaiText("…")`, Paket `@tanstack/ai-openai` | Modellanbindung ändert sich |
| Zod ab 4.2 (oder Valibot, ArkType); Zod 3 funktioniert nicht | |
| `@copilotkit/angular/styles.css` entfällt | |
| `@copilotkit/angular/a2ui` entfernt, Ersatz `@copilotkit/angular/generative-ui` (experimentell) | A2UI-Code muss neu |
| `provideCopilotKit` wirft in Produktion ohne Runtime-, Agent- oder Lizenzangabe | |

Quellen: [What's new in 2.0](https://github.com/CopilotKit/CopilotKit/blob/1fcd2d08e71ed3639ff747cff77f6b791ecb09bc/showcase/shell-docs/src/content/docs/whats-new-2.0.mdx), [Migrationsguide](https://github.com/CopilotKit/CopilotKit/blob/1fcd2d08e71ed3639ff747cff77f6b791ecb09bc/showcase/shell-docs/src/content/docs/migrate/v2.mdx). Codemod: `npx copilotkit@latest migrate`. Der [Release-PR #8185](https://github.com/CopilotKit/CopilotKit/pull/8185) ist noch ein Draft ("Work in progress, do not merge"). Die Live-Docs unter docs.copilotkit.ai beschreiben weiterhin 1.x.

### Lizenz, Betrieb, Keys, Telemetrie

- SDKs und Runtime sind **MIT**. Chat, Tools, State, Generative UI und beliebige AG-UI-Agenten laufen ohne CopilotKit-Dienst ([Open Source vs. Intelligence](https://docs.copilotkit.ai/concepts/oss-vs-enterprise)).
- **CopilotKit Intelligence** (früher Copilot Cloud) ist ein separater Dienst, cloud-gehostet oder self-hosted, für gespeicherte Threads, Memories, Learning, Analytics, Channels (ebd.). Für den Workshop unnötig.
- Nötig ist nur der **Key des LLM-Providers**. `licenseKey` ist optional; das Wasserzeichen im Angular-Paket ist per Flag abgeschaltet ([license-watermark.ts](https://github.com/CopilotKit/CopilotKit/blob/angular/v0.6.0/packages/angular/src/lib/license-watermark.ts)).
- **Telemetrie ist opt-out.** Laut Hersteller nur Metadaten, keine Prompts oder Tool-Daten. `COPILOTKIT_TELEMETRY_DISABLED=true` (oder `DO_NOT_TRACK=1`) in der Runtime schaltet Runtime und Inspector ab ([Telemetrie](https://docs.copilotkit.ai/telemetry)).
- Zusätzlich führt `@copilotkit/runtime` über die Abhängigkeit `@scarf/scarf` ein **postinstall-Reporting** aus; Opt-out mit `SCARF_ANALYTICS=false` ([Scarf](https://github.com/scarf-sh/scarf-js)). Die Sample Solution führt eine `allowScripts`-Liste, dort sollte man das bewusst entscheiden.

## 3. Backends: Mastra ist eine Option, keine Voraussetzung

| Backend | Bewegliche Teile | Sprache | Wann sinnvoll |
|---|---|---|---|
| **`BuiltInAgent` (Modell-String)** | Runtime-Prozess, 1 Key | TS | Workshop, Prototyp, einfache Tools |
| `BuiltInAgent` Factory Mode (AI SDK u. a.) | wie oben, eigener `streamText`-Aufruf | TS | Teams mit vorhandener AI-SDK-Logik ([Custom Agent](https://docs.copilotkit.ai/backend/custom-agent)) |
| Mastra über `@ag-ui/mastra` | `@mastra/core`, Adapter, meist `mastra dev` plus Runtime | TS | Memory, Workflows, Studio als Lernziel |
| LangGraph | LangGraph-Server plus Runtime | Python/TS | vorhandene Graphen ([Quickstart](https://docs.copilotkit.ai/integrations/langgraph/quickstart)) |
| ADK, Pydantic AI, MS Agent Framework, Strands, Spring AI u. a. | eigener Agent-Server | diverse | Backend-Team ist festgelegt ([Integrationen](https://github.com/ag-ui-protocol/ag-ui/tree/54e41f736aa7abd148573cd134049ec8237027b2/integrations)) |
| Eigener AG-UI-Agent (`AbstractAgent`) | nur Runtime | TS | Lehrzweck "was ist AG-UI", deterministischer Fake ohne LLM |

**Modellprovider im `BuiltInAgent` (1.x):** `openai:`, `anthropic:`, `google:`, `minimax:`, `vertex:` als String, dazu jedes AI-SDK-`LanguageModel`. Keys: `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`. `OPENAI_BASE_URL` leitet auf OpenAI-kompatible Endpunkte (OpenRouter, Ollama, Firmen-Proxy); bei fremden Hosts nutzt die Runtime Chat Completions ([Model Selection](https://docs.copilotkit.ai/integrations/built-in-agent/model-selection), [Source](https://github.com/CopilotKit/CopilotKit/blob/bc070aec45d37456b923afca6db34ed786d50ce3/packages/runtime/src/agent/index.ts)). Welche Modell-IDs der Workshop-Account tatsächlich anbietet, ist vorab zu prüfen; die Docs verwenden `openai:gpt-6-luna`.

Minimaler Server für 1.x (Type Check bestanden gegen `@copilotkit/runtime@1.91.0`), gestartet mit `npx tsx server.ts`:

```ts
import { createServer } from "node:http";
import { BuiltInAgent, CopilotRuntime } from "@copilotkit/runtime/v2";
import { createCopilotNodeListener } from "@copilotkit/runtime/v2/node";

const runtime = new CopilotRuntime({
  agents: {
    default: new BuiltInAgent({
      model: "openai:gpt-6-luna",
      prompt: "You are the assistant of the BookMonkey app. Never count books yourself, use the tools.",
    }),
  },
});

createServer(
  createCopilotNodeListener({ runtime, basePath: "/api/copilotkit", cors: true }),
).listen(8200);
```

`/v2` im Importpfad ist die aktuelle API der 1.x-Linie, nicht CopilotKit 2.0. Das sorgt im Kurs sicher für Verwirrung.

**Empfehlung:** `BuiltInAgent`. Es hat die wenigsten Teile, bleibt TypeScript, und alle Lernziele liegen ohnehin im Frontend. Weil der Browser nur AG-UI sieht, lässt sich der Agent später gegen Mastra oder LangGraph tauschen, ohne die Angular-App umzubauen; das ist die eine Folie, auf der Mastra vorkommen sollte.

## 4. Protokolle und Generative UI

### AG-UI, A2UI, CopilotKit

| | AG-UI | A2UI | CopilotKit |
|---|---|---|---|
| Was | Event-Protokoll Agent ↔ Anwendung | Deklaratives UI-Format Agent → Renderer | SDK, Runtime, UI |
| Pflege | Org `ag-ui-protocol`, aus dem CopilotKit-Umfeld ([Repo-Beschreibung CopilotKit](https://github.com/CopilotKit/CopilotKit): "Makers of the AG-UI Protocol") | Org `a2ui-project`, von Google getragen (Google CLA; `google/A2UI` leitet dorthin) | CopilotKit |
| Stand | Spec **1.0**; TS-SDK 1.0.0 am 17.09.2026, aktuell 1.0.5 | Spec **v1.0 "current"**; v0.9.1 und v0.9 "previous", v0.8 "deprecated" | 1.91.0; Angular 0.6.0 |
| Lizenz | MIT | Apache 2.0 | MIT |
| Beleg | [Spec 1.0](https://docs.ag-ui.com/spec/1.0) | [versions.json](https://github.com/a2ui-project/a2ui/blob/53a931343970b374ee4a213ef036282afd5f27b4/specification/versions.json), [CONTRIBUTING](https://github.com/a2ui-project/a2ui/blob/53a931343970b374ee4a213ef036282afd5f27b4/CONTRIBUTING.md) | npm Registry |

```mermaid
flowchart TB
    L4["Anwendung: Angular-Komponenten, Stores, Routing"]
    L3["Frontend-SDK: CopilotKit"]
    L2["UI-Beschreibung (optional): A2UI, Tool-Argumente, HTML in Sandbox"]
    L1["Transport Agent ↔ UI: AG-UI (HTTP + SSE)"]
    A["Agent: BuiltInAgent, Mastra, LangGraph, ..."]
    T["Agent ↔ Tools: MCP (eigene Lesson)"]
    AA["Agent ↔ Agent: A2A"]
    L4 --- L3 --- L2 --- L1 --- A
    A --- T
    A --- AA
```

**AG-UI in der Tiefe.** Ein Request (`RunAgentInput`: `threadId`, `runId`, Messages, Tools, Context, State, `forwardedProps`), ein geordneter Strom typisierter Events zurück ([Spec](https://docs.ag-ui.com/spec/1.0), [Events](https://docs.ag-ui.com/concepts/events)):

| Familie | Events (Auswahl) |
|---|---|
| Lifecycle | `RunStarted`, `RunFinished`, `RunError`, `StepStarted`, `StepFinished` |
| Text | `TextMessageStart`, `Content`, `End` |
| Tools | `ToolCallStart`, `Args`, `End`, `Result` |
| State | `StateSnapshot`, `StateDelta`, `MessagesSnapshot` |
| Activity | `ActivitySnapshot`, `ActivityDelta` (darüber kommen u. a. A2UI-Surfaces) |
| Reasoning, Subagents | `Reasoning*`, `Subagent*` |
| Sonstiges | `Raw`, `Custom` |

Neu in 1.0: Es gibt erstmals eine normative Spezifikation, `RunFinished` trägt ein `outcome` (Erfolg, Interrupt, Abbruch), Subagents sind modelliert, `Thinking*` heißt jetzt `Reasoning*` ([Key Changes](https://docs.ag-ui.com/spec/1.0/changelog), [Migration](https://docs.ag-ui.com/migrating-to-1-0)).

**A2UI kurz.** Der Agent schickt JSON-Nachrichten `createSurface`, `updateComponents`, `updateDataModel`, `deleteSurface`. Die Oberfläche rendert nur Komponenten aus einem **Katalog**, den die Anwendung vorgibt; Daten, kein ausführbarer Code ([Protokoll v1.0](https://github.com/a2ui-project/a2ui/blob/53a931343970b374ee4a213ef036282afd5f27b4/specification/v1_0/docs/a2ui_protocol.md), [README](https://github.com/a2ui-project/a2ui/blob/53a931343970b374ee4a213ef036282afd5f27b4/README.md)). Trotz des ähnlichen Namens sind AG-UI und A2UI verschiedene Dinge; die AG-UI-Docs stellen das selbst klar ([Introduction](https://docs.ag-ui.com/introduction)).

**Nur zur Einordnung:** MCP verbindet Agenten mit Tools, A2A Agenten untereinander ([AG-UI: Protokolle](https://docs.ag-ui.com/agentic-protocols)). [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) liefert UI vom MCP-Server in einem Sandbox-iframe. MCP bleibt aus der Lesson heraus.

### Statisch, deklarativ, offen

CopilotKit selbst spricht von "Controlled", "Declarative" und "Open-Ended" ([Generative UI](https://docs.copilotkit.ai/concepts/generative-ui-overview)).

| Stufe | Wer bestimmt das UI | Angular-Weg | Vorhersagbarkeit |
|---|---|---|---|
| Statisch / controlled | Ihr baut die Komponente, der Agent wählt sie und liefert Daten | `registerComponent`, `registerFrontendTool`, `registerRenderToolCall` | hoch |
| Deklarativ | Agent komponiert aus eurem Katalog | A2UI | mittel |
| Offen | Agent erzeugt HTML/CSS/JS in einer Sandbox | `openGenerativeUI` (oder MCP Apps) | niedrig |

### A2UI in Angular: zwei Renderer, zwei Generationen

| | `@copilotkit/angular/a2ui` 0.6.0 | `@a2ui/angular` 0.17.0 |
|---|---|---|
| Herkunft | CopilotKit, native Angular-Komponenten | A2UI-Projekt, offizieller Renderer |
| Protokoll | v0.9 (`@a2ui/web_core@0.10.4`) | v1.0, Unterpfade für v0.9 und v0.8 |
| Angular | 22 | `^22.2.3` |
| Chat-Integration | fertig | selbst zu bauen (Activity Renderer) |
| API | `basicCatalog`, `createAngularCatalog`, `CopilotA2UISurface` | `A2uiRendererService`, `a2ui-v09-surface` u. a. |
| Beleg | [Doku](https://docs.copilotkit.ai/angular/generative-ui/a2ui), veröffentlichte Typen | [README](https://github.com/a2ui-project/a2ui/blob/53a931343970b374ee4a213ef036282afd5f27b4/typescript/renderers/angular/README.md), [CHANGELOG](https://github.com/a2ui-project/a2ui/blob/53a931343970b374ee4a213ef036282afd5f27b4/typescript/renderers/angular/CHANGELOG.md) |

CopilotKit Angular **unterstützt A2UI also**, aber nicht in der aktuellen Protokollversion. Ohne `a2ui.catalog` in `provideCopilotKit` bleibt A2UI aus, auch wenn die Runtime es aktiviert. Ein Update von `web_core` per Override zerstört die Kataloge ([#8139](https://github.com/CopilotKit/CopilotKit/issues/8139), offen). Laut der allgemeinen A2UI-Doku aktiviert ein Katalog am Provider die Tool-Injektion selbst; ohne Katalog setzt man in der Runtime `a2ui: { injectA2UITool: true }` ([A2UI-Doku](https://docs.copilotkit.ai/generative-ui/a2ui), am React-Beispiel erklärt).

## 5. Der Artikel von Manfred Steyer

[CopilotKit für Angular: Der Missing Link für Agentic UI](https://www.angulararchitects.io/blog/copilotkit-der-missing-link-fuer-agentic-ui-mit-angular/), 3. August 2026 (geändert 19. August), Repo [manfredsteyer/copilotkit-intro](https://github.com/manfredsteyer/copilotkit-intro/tree/cc40049).

**Was er baut:** Angular-App plus Mastra-Wetteragent im selben Projekt. Eine selbst geschriebene Mastra-Route `/ag-ui/:agentId` übersetzt mit `MastraAgent` aus `@ag-ui/mastra` in AG-UI-Events (SSE). Im Client `provideCopilotKit({ agents: { default: new HttpAgent(...) } })`, einmal `<copilot-chat>`, einmal Headless-Chat mit `injectAgentStore`. **Keine Copilot Runtime.**

**Versionen im Lockfile:** Angular 22.0.7, `@copilotkit/angular` **0.1.2**, `@ag-ui/client` 0.0.57, `@ag-ui/mastra` 1.1.1.

**Warum Mastra und AG-UI?** Mastra laut Artikel, weil TypeScript-nativ und leichtgewichtig, und er sagt selbst, dass die Wahl für das Frontend kaum eine Rolle spielt. AG-UI, damit das Frontend vom Server-Stack unabhängig bleibt. Die handgeschriebene Route ist **bewusst didaktisch**: Er erwähnt, dass die Copilot Runtime das in wenigen Zeilen erledigt.

| Aussage oder API | Heute |
|---|---|
| `@copilotkit/angular` bietet Provider, Signals, Chat und Headless | trifft zu |
| `npm i @copilotkit/angular` | liefert 0.6.0 (nur Angular 22). Das Repo hängt auf 0.1.2, dessen Peers Angular 19 bis 21 nennen, obwohl die App Angular 22 nutzt |
| `provideCopilotKit`, `<copilot-chat agentId>`, `injectAgentStore`, `runAgent` | existieren in 0.6.0 |
| Headless-Code kompiliert | bei frischer 0.6.0-Installation ohne `overrides` **nicht** (Abschnitt 2); er importiert zudem `randomUUID` aus dem transitiven `@copilotkit/shared` |
| `HttpAgent` direkt im Browser | möglich, laut offizieller Doku aber nur für Entwicklung und ohne Support |
| Dank Server-Memory sendet der Client "immer nur die neueste Nachricht" | **ungenau.** CopilotKit sendet bei jedem Run den ganzen Thread; kürzen kann `messageFilter`, und der gilt nicht für direkt übergebene Agents ([config.ts](https://github.com/CopilotKit/CopilotKit/blob/angular/v0.6.0/packages/angular/src/lib/config.ts)). Bei 0.1.2 nicht geprüft |
| Runtime-Kurzvariante mit `createCopilotHonoHandler` | existiert in `@copilotkit/runtime` 1.91.0 (`/v2/hono`); in 2.0.0-rc.68 gibt es diesen Unterpfad nicht mehr |
| `MastraAgent`-Adapter | existiert; 2.0.0 (12.10.2026) verlangt AG-UI 1.x und ändert Interrupts ([CHANGELOG](https://github.com/ag-ui-protocol/ag-ui/blob/54e41f736aa7abd148573cd134049ec8237027b2/integrations/mastra/typescript/CHANGELOG.md)) |
| Setup | Der Text nennt weder den nötigen Style-Import noch Budgets. Das Repo hat beides (`styles.css` in `angular.json`, Budget 5 MB / 6 MB) |
| Modellname | Artikel `openai/gpt-5.6-terra`, Repo `openai/gpt-5-mini` |

**Pflicht** sind: `@copilotkit/angular`, `@angular/cdk`, Styles, irgendein AG-UI-Agent. **Optional** sind: Mastra, die eigene AG-UI-Route, der direkte `HttpAgent`, Headless-Modus, Server-Memory.

Wer die Repo-Route (nicht nur das vereinfachte Listing) übernimmt: Sie nimmt `resourceId` aus `forwardedProps`, also vom Client. Als Mandantentrennung taugt das nicht **(Schlussfolgerung)**.

**Verwandte Artikel und Repos** (Überblick, nicht im Detail geprüft):

- Serie vom April 2026: [AG-UI verstehen](https://www.angulararchitects.io/blog/ag-ui-verstehen-der-standard-fuer-agentic-user-interfaces/), [AG-UI TypeScript-SDK](https://www.angulararchitects.io/blog/ag-ui-in-der-praxis-das-sdk-fuer-typescript/), [AG-UI End-2-End](https://www.angulararchitects.io/blog/ag-ui-end-2-end-server-und-client-verbinden/), [Mit Angular umsetzen](https://www.angulararchitects.io/blog/ag-ui-mit-angular-umsetzen/)
- Mai 2026, noch auf A2UI v0.9: [A2UI in Angular](https://www.angulararchitects.io/blog/a2ui-wie-ki-dynamische-uis-zur-laufzeit-erzeugt/), [A2UI mit CopilotKit](https://www.angulararchitects.io/blog/a2ui-mit-ag-ui-in-angular-integrieren/), [Custom Catalogs](https://www.angulararchitects.io/blog/custom-catalogs-in-a2ui-eigene-komponenten-fuer-ki-generierte-uis/)
- Repo [agentic-sales](https://github.com/manfredsteyer/agentic-sales/tree/4f4faec): das nächstliegende Vorbild für unseren Chart-Fall. Bar- und Pie-Charts mit chart.js, registriert per `registerComponent` in `provideAppInitializer` ([Widget](https://github.com/manfredsteyer/agentic-sales/blob/4f4faec/src/app/agents/sales/widgets/bar-chart-widget.ts)). Nutzt Mastra und `@copilotkit/angular` 0.5.2

## 6. Anwendungsfall: "Wie viele Bücher hat jeder Autor geschrieben?"

### Was die Sample Solution mitbringt

- Nx-Workspace, Angular 22.2 (Lockfile: core 22.2.7, cdk 22.3.0), Nx 24, Vitest, Tailwind 4, TypeScript 6.0. Das passt zu den Peers.
- Datenmodell `Book` mit `author?: string` und `coAuthors?: string[]` in `libs/feature-books/src/lib/book.ts`, validiert mit Valibot. **Keine Autoren-Entität.**
- **Kein eigenes Backend**, keine AI-Abhängigkeit. Daten kommen von der externen [Bookmonkey API](https://github.com/workshops-de/bookmonkey-api) (`npx bookmonkey-api`, Port 4730; Version 5.0.1 verlangt Node ab 26).
- Seed-Daten: 50 Bücher, 20 Autoren, keine Co-Autoren (Paketinhalt 5.0.1).
- **Falle:** `BooksClient.list()` und `getAll()` laden nur 15 Bücher. Eine Zählung aus dem `BookStore` wäre falsch. `GET /books` ohne Parameter liefert alle.
- Charting-Bibliothek: keine.

Es fehlen: Runtime-Prozess, `@copilotkit/angular`, Zod, ein LLM-Key, ein Ort für den Assistant-Code. Zu den Modulgrenzen: `type:feature` darf nicht auf `feature-books` zugreifen, und `feature-books` wird lazy geladen. Eine neue Lib `feature-assistant` braucht daher Tags (`type:feature`, neues `scope:assistant` samt `depConstraint`) und einen eigenen kleinen Datenzugriff, oder der Datenzugriff wandert in eine geteilte Lib.

### Wege zum Chart

| Weg | Wer rechnet | Robustheit | Bewertung |
|---|---|---|---|
| **A. Frontend Tool holt und aggregiert, eigene Komponente rendert** | TypeScript | hoch | **empfohlen** |
| B. `registerComponent`, Agent liefert die Balken selbst | LLM | mittel: Zahlen können erfunden oder falsch sein | guter Zwischenschritt, um genau das zu zeigen. Die Docs warnen selbst davor ([Components as Tools](https://docs.copilotkit.ai/angular/generative-ui/tool-based)) |
| C. Server Tool (`defineTool`) plus `registerRenderToolCall` | Server | hoch | sinnvoll, wenn die Daten serverseitig liegen; Runtime braucht API-Zugriff |
| D. A2UI mit Katalog-Chart | LLM komponiert | mittel bis niedrig | nur Demo: Zod 3, v0.9, in 2.0 ersetzt |
| E. Open Generative UI | LLM schreibt Code | niedrig, jedes Mal anders; Chart-Bibliothek kommt per CDN | Wow-Demo mit Sicherheitsdiskussion ([Doku](https://docs.copilotkit.ai/angular/generative-ui/open-generative-ui)) |
| F. 2.0: Standardkomponente `Chart` (`provideGenerativeUIChart`, chart.js) | LLM | unbekannt, "Experimental" | Ausblick |

Für D existiert im A2UI-Repo ein [VegaChart-Katalog](https://github.com/a2ui-project/a2ui/tree/53a931343970b374ee4a213ef036282afd5f27b4/typescript/catalogs/vegachart) als Web Component. Ob er mit dem alten `web_core` in CopilotKit funktioniert, wurde nicht geprüft.

### Skizze für Weg A, im Chat und außerhalb

Type Check bestanden gegen `@copilotkit/angular` 0.6.0 (mit den `overrides`) und 2.0.0-rc.68. Zusätzlich nötig für 0.6.0: `@import "@copilotkit/angular/styles.css";` in `styles.css`.

```ts
// books-per-author.ts
import { HttpClient } from "@angular/common/http";
import { Component, Injectable, computed, inject, input, signal } from "@angular/core";
import { AngularToolCall, ToolRenderer, registerFrontendTool } from "@copilotkit/angular";
import { firstValueFrom } from "rxjs";
import { z } from "zod";

export type AuthorCount = { author: string; count: number };
type Args = { top?: number };

@Injectable({ providedIn: "root" })
export class AuthorStats {
  private readonly http = inject(HttpClient);
  readonly rows = signal<AuthorCount[]>([]);

  async load(top?: number): Promise<AuthorCount[]> {
    // ohne Query-Parameter liefert die Bookmonkey API alle Bücher
    const books = await firstValueFrom(
      this.http.get<{ author?: string }[]>("http://localhost:4730/books"),
    );
    const counts = new Map<string, number>();
    for (const { author = "unbekannt" } of books) {
      counts.set(author, (counts.get(author) ?? 0) + 1);
    }
    const rows = [...counts]
      .map(([author, count]) => ({ author, count }))
      .sort((a, b) => b.count - a.count)
      .slice(0, top ?? counts.size);
    this.rows.set(rows); // speist auch eine Übersicht außerhalb des Chats
    return rows;
  }
}

@Component({
  selector: "app-books-per-author",
  template: `
    @for (row of rows(); track row.author) {
      <div>{{ row.author }} <meter [max]="max()" [value]="row.count"></meter> {{ row.count }}</div>
    } @empty {
      <p>{{ toolCall().status === "complete" ? "Keine Daten." : "Zähle Bücher …" }}</p>
    }
  `,
})
export class BooksPerAuthorChart implements ToolRenderer<Args> {
  readonly toolCall = input.required<AngularToolCall<Args>>();

  protected readonly rows = computed<AuthorCount[]>(() => {
    const call = this.toolCall();
    // Fehler und Abbruch kommen als "Error: ..."-String an, nicht als JSON
    if (call.status !== "complete" || !call.result.startsWith("[")) return [];
    return JSON.parse(call.result) as AuthorCount[];
  });
  protected readonly max = computed(() => Math.max(1, ...this.rows().map((r) => r.count)));
}

export function registerBooksPerAuthorTool(): void {
  registerFrontendTool<Args>({
    name: "showBooksPerAuthor",
    description: "Counts how many books each author has written and shows a bar chart.",
    parameters: z.object({
      top: z.number().int().positive().optional().describe("Only the top N authors"),
    }),
    component: BooksPerAuthorChart,
    handler: async ({ top }) => inject(AuthorStats).load(top), // läuft im Injection Context
  });
}
```

```ts
// app.config.ts (Ausschnitt)
import { provideHttpClient } from "@angular/common/http";
import { ApplicationConfig, provideAppInitializer } from "@angular/core";
import { provideCopilotKit } from "@copilotkit/angular";
import { registerBooksPerAuthorTool } from "./books-per-author";

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(),
    provideCopilotKit({ runtimeUrl: "http://localhost:8200/api/copilotkit" }),
    provideAppInitializer(() => registerBooksPerAuthorTool()),
  ],
};
```

Registrierungen leben so lange wie ihr Injector. Am App-Root registriert, steht das Tool auf jeder Seite bereit; in einer Komponente registriert, verschwindet es mit ihr ([Troubleshooting](https://docs.copilotkit.ai/angular/troubleshooting)). Beides ist ein guter Lehrmoment.

Für eine **Übersicht ohne Chat** rendert eine Dashboard-Komponente `AuthorStats.rows()`. Ein Button kann den Agenten anstoßen: `store().agent.addMessage(...)` und `copilotKit.core.runAgent({ agent })`. Ehrlich dazu sagen: Für diese feste Frage braucht es kein LLM. Der Mehrwert beginnt, wenn Nutzer frei formulieren ("nur die Top 5", "und von denen die dicksten Bücher").

## 7. Vorschlag für die Lesson

### Lernziele

Die Teilnehmenden können

1. die Rollen von Frontend-SDK, Runtime, Agent und AG-UI erklären,
2. einen Chat mit Copilot Runtime in eine bestehende Angular-App einbauen,
3. Anwendungszustand als Agent Context bereitstellen,
4. Frontend Tools registrieren, deren Ergebnisse mit eigenen Komponenten gerendert werden,
5. entscheiden, was deterministischer Code und was das Modell tun soll,
6. Aktionen mit Nebenwirkung per Human-in-the-Loop absichern,
7. statische, deklarative und offene Generative UI einordnen.

### Dramaturgie

1. Problem zeigen: Eine Frage, für die es keinen Screen gibt.
2. Architektur mit dem ersten Schichtenbild, dann Chat zum Laufen bringen.
3. Einmal in den Inspector schauen: AG-UI-Events live, statt sie abstrakt zu erklären.
4. Context, dann Tools, dann UI.
5. Falsche Zählung provozieren (Weg B), dann deterministisch lösen (Weg A).
6. Human-in-the-Loop.
7. Ausblick: A2UI, Open Generative UI, Backend-Tausch.

### Tasks (je ein Commit)

| # | Task | Fertig, wenn |
|---|---|---|
| 1 | Runtime mit `BuiltInAgent` als Nx-Target (z. B. `nx:run-commands` mit `tsx`), `.env`, `.gitignore`, Telemetrie-Variable | `GET /api/copilotkit/info` listet `default` |
| 2 | `@copilotkit/angular`, `overrides`, Styles, Budget, `provideCopilotKit`, Sidebar | Chat antwortet |
| 3 | Agent Context: aktuelle Route oder ausgewähltes Buch | "Worum geht es in diesem Buch?" funktioniert |
| 4 | `registerComponent`: Agent zeigt ein Balkendiagramm aus eigenen Angaben | Diagramm erscheint; Zahlen werden gegen die API geprüft |
| 5 | Frontend Tool mit `AuthorStats` und Chart (Weg A) | Zahlen stimmen reproduzierbar |
| 6 | Human-in-the-Loop vor `removeBook`, registriert in `feature-books` | ohne Zustimmung wird nichts gelöscht |
| 7 (Bonus) | Übersicht im Dashboard, per Headless-API angestoßen | Chart außerhalb des Chats |

Task 6 sollte vorher gegen Issue #8274 getestet werden (Run abbrechen, bevor geantwortet wurde).

### Voraussetzungen

- Angular 22, Node 26 (wegen der Bookmonkey API)
- Erfahrung mit Signals und DI; LLM-, Streaming- und Tool-Calling-Grundlagen
- Ein LLM-Key pro Person oder ein Trainer-Proxy
- Netz: npm Registry, LLM-API; bei Open Generative UI auch CDNs

### Risiken

| Risiko | Gegenmaßnahme |
|---|---|
| 2.0 wird GA kurz vor dem Kurs | Versionen **exakt** pinnen (`@copilotkit/angular@0.6.0`, `@copilotkit/runtime@1.91.0`), Lockfile committen |
| Transitive `^`-Ranges ändern das Verhalten (`core` 1.91.0 statt 1.79) | Lockfile und `overrides`; Teilnehmende nutzen `npm ci` |
| Runtime releast sehr häufig (14 stabile Versionen vom 27.10. bis 01.12.) | kein `@latest` in Anleitungen |
| Versionskonflikte (`ag-ui`, `zod`, `web_core`, `cdk`/`forms`) | kompletten Task-Durchlauf auf frischem Rechner |
| LLM verhält sich nicht deterministisch, Tool wird nicht aufgerufen | gute Tool-Beschreibungen, Suggestions mit fertigen Prompts |
| Kein Netz oder kein Key | Ollama über `OPENAI_BASE_URL`, oder [aimock](https://www.npmjs.com/package/@copilotkit/aimock) als Fake-LLM (beides nicht getestet) |
| Firmen-Proxy puffert SSE | vorab testen; die Runtime sendet Keep-alives |
| Kundendaten gehen als Context an den Provider | im Kurs nur Seed-Daten; als Thema benennen |
| Geteilter Key auf offener Runtime | nur lokal binden, Budgetlimit, danach rotieren |

### Offene Entscheidungen

1. **1.x oder 2.0?** Vorschlag: 1.x, solange 2.0 nicht GA ist; zwei Wochen vor jedem Kurs neu prüfen. Findet der erste Kurs erst deutlich nach dem GA statt, direkt auf 2.0 schreiben.
2. Welcher Provider, wer stellt den Key, wie wird gedeckelt?
3. Liegt die Runtime in `sample-solution` oder wird sie fertig vorgegeben?
4. Neue Lib `feature-assistant` mit eigenem Datenzugriff, oder Datenzugriff zuvor in eine geteilte Lib ziehen?
5. CSS-Balken oder chart.js? Für den Kurs reichen Balken ohne neue Abhängigkeit.
6. A2UI: Folie, Trainer-Demo oder weglassen?
7. Reicht Human-in-the-Loop als Tool, oder auch Interrupts? Letztere brauchen einen Agenten, der sie auslöst.

## 8. Nicht verifiziert

- Laufzeitverhalten: kein Build, kein Server, kein Chat, kein Modellaufruf. Insbesondere ungeprüft, ob die `overrides` zur Laufzeit unproblematisch sind.
- Bundle-Größe, Verträglichkeit der CopilotKit-Styles mit Tailwind 4 und dem Workshop-Theme.
- GA-Termin von CopilotKit 2.0.
- Preise, Free Tiers und Rate Limits der Provider und von CopilotKit Intelligence.
- Ob Valibot-Schemas direkt als Tool-Parameter funktionieren. Die Konvertierung verlangt "Standard JSON Schema" oder Zod ([standard-schema.ts](https://github.com/CopilotKit/CopilotKit/blob/bc070aec45d37456b923afca6db34ed786d50ce3/packages/shared/src/standard-schema.ts)); Valibot braucht dafür vermutlich `@valibot/to-json-schema` **(Schlussfolgerung)**. Deshalb nutzt die Skizze Zod.
- Veröffentlichungsdatum von A2UI v1.0.
- Das Mastra-Setup aus dem Artikel wurde weder installiert noch typgeprüft; die verwandten Artikel nur überflogen.
- A2UI- und Open-Generative-UI-Zusammenspiel mit dem `BuiltInAgent` unter Angular: dokumentiert, nicht erprobt.

## Fazit

CopilotKit löst für Angular genau den Teil, den niemand im Kurs selbst bauen sollte: Event-Handling, Tool-Roundtrips, Rendering im Chat. Der haltbare Lehrstoff ist kleiner als das Produkt: **Context hineingeben, Tools anbieten, Ergebnisse mit eigenen Komponenten zeigen, Nebenwirkungen freigeben lassen, Rechnen dem Code überlassen.** Darauf sollte die Lesson stehen. Alles darüber hinaus bewegt sich im Wochentakt und gehört als datierter Ausblick auf eine Folie.
