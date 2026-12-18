# 06: PRD, Impact Lens (contract-aware change impact for Code0)

| | |
|---|---|
| **Status** | Draft v1.0, for review |
| **Date** | 2026-12-18 |
| **Feature proposal** | [FP-1](05_feature_proposals/01_impact_lens_contract_aware_impact.md) · Opportunities OP-03, OP-04 ([04](04_product_improvement_opportunities.md)) |
| **Diagrams** | [User journey](diagrams/user_journey.mmd) · [Feature workflow](diagrams/feature_workflow.mmd) · [System architecture](diagrams/system_architecture.mmd) · [Wireframes](diagrams/wireframes.md) |
| **Evidence labels** | [L] listing · [O] observed · [V] verified in eShop · [R] dated research · [H] hypothesis or assumption |

> **Assumption boundary.** Code0's internal architecture isn't public. Everything in §11 (system design) and every integration point is a **proposed design [H]** that must be checked against Code0's real indexer, catalogue and agent runtime. Every target number is a **hypothesis [H]** to be calibrated in the alpha.

## 1. Summary

**Impact Lens** extends Code0's graph with **contract edges**: message publish and subscribe, SQL table access, HTTP route calls, linked source and, later, gRPC and configuration wiring. It turns them into an **impact report** that answers *"who breaks if I change this?"* across every indexed repository. Each consumer comes with **evidence (file:line)**, a **confidence level**, and a **"silent" flag** when no compile-time link exists. The report is always honest about **what Code0 couldn't see**. With one action, the report becomes context for the user's coding agent.

## 2. Problem

| | |
|---|---|
| **What's broken** | Services are coupled through contracts the compiler doesn't check: event names, table names, route strings, copied DTOs, linked files. A change compiles cleanly and breaks a consumer at run time. |
| **Who feels it** | Engineers changing shared contracts; reviewers approving those changes; coding agents that edit one copy of a contract and miss the others. |
| **How big** | "Roughly 70% of outages are due to changes in a live system" (Google SRE, 2016) [R]. Practitioners name change impact analysis as a top microservice-evolution challenge and ask for automation (Lercher et al., 2023/2024) [R]. Developers spend about 58% of their time on comprehension (Xia et al., 2018) [R]. |
| **Proof in a real codebase [V]** | In eShop, renaming `OrderStatusChangedToPaidIntegrationEvent` in Ordering.API compiles but silently stops 3 consumers: Catalog.API (stock removal), Webhooks.API (webhook dispatch) and WebApp (status UI). The routing key is `@event.GetType().Name` (`EventBusRabbitMQ/RabbitMQEventBus.cs:33`), and each service declares its own copy. Similar hidden couplings: raw SQL on `ordering.orders` (HC-2), 12 YARP route strings (`eShop.AppHost/Extensions.cs:106-151`) (HC-5), linked `src/Shared` files (HC-9). |
| **Why Code0, why now** | Code0 already markets "system-wide context" and "blast radius" [L] and builds an org-wide structural catalogue that includes "routes, database tables, queue/service references" [L]. Impact Lens connects those catalogue entries into **edges**, which is what makes the promise true for event-driven systems. Agent adoption is rising (84% use or plan to use AI; Stack Overflow 2025) [R], and each agent edit that misses a contract copy is a silent break. |

## 3. Goals and non-goals

**Goals**
1. **G1. Completeness:** a reliable consumer list for a contract across all indexed repositories, including consumers with no compile-time link.
2. **G2. Trust:** every consumer comes with evidence and a confidence level; coverage gaps are always disclosed.
3. **G3. Actionability:** the report can be acted on in one step: open the evidence, send it to the agent, copy it into a PR.
4. **G4. Privacy parity:** no new category of data leaves the machine beyond the structural metadata already shared [L].

**Non-goals (v1)**
- Runtime tracing or production telemetry (it may become a later signal source).
- Automatic edits. Impact Lens *informs*; the user's chosen agent and mode decide what to change.
- Declaring a change "safe". The product never claims there is zero impact.
- Contract test generation (handed to the Test Writer agent later; see OP-11).

## 4. Personas and jobs to be done

| Persona | Context | Job to be done | Today |
|---|---|---|---|
| **The contract changer** (backend engineer) | Renaming an event, changing a table or a route version | "Show me everyone I'll break, and where, before I push." | Grep across repositories, ask in chat channels, find out in staging |
| **The reviewer** (tech lead) | Reviewing a PR that touches a shared contract | "Is this complete? Who else should review?" | Memory, CODEOWNERS, trust in the author |
| **The newcomer** | Week 2, first cross-service change | "What does this thing touch that I don't know about?" | Asks a senior; misses copies (HC-6) |
| **The coding agent** (machine user) | Claude Code, Codex, Copilot CLI or Cursor run through Code0 [L] | "Give me the complete file set for this change." | Infers it from open files and search; misses convention-based links (P7) [R] |

## 5. User stories and acceptance criteria

| ID | Story | Acceptance criteria |
|---|---|---|
| US-1 | As a **contract changer**, I want to see every consumer of an event before I rename it. | **Given** a symbol that is a message contract, **when** I choose *Show impact*, **then** I see every subscriber in indexed repositories, grouped by service. Each one shows the edge kind, confidence, evidence link and a "silent" flag when there's no compile-time reference. |
| US-2 | As a contract changer, I want to know when the "same" contract is declared in several places. | **Given** same-named types in several services, **when** the report renders, **then** they appear as one *logical contract*, with copies listed and **field differences highlighted**. |
| US-3 | As a contract changer, I want to see who reads my table directly. | **Given** an ORM entity or table, **when** I open the impact report, **then** raw-SQL readers in other components appear as `queries-table` edges with the SQL location as evidence. |
| US-4 | As a **reviewer**, I want to know what the report could not see. | **Given** any report, **then** a coverage panel lists repositories not indexed, extractors that didn't run, and files skipped on the path. The wording never says "safe" or "no impact". |
| US-5 | As a **coding agent user**, I want to send the report to my agent. | **Given** a report, **when** I click *Send to agent*, **then** the agent receives the consumer list and evidence as structured context. The current **mode** is respected: no edits happen without approval in Normal or Planned mode. |
| US-6 | As any user, I want to correct the tool. | **Given** an edge, **when** I mark it *wrong*, or add a *missing consumer*, **then** my feedback is stored, the edge is marked as disputed for me, and an anonymised aggregate is available to improve the extractors. |
| US-7 | As a contract changer, I want results that reflect my current code. | **Given** an unsaved or uncommitted change on the path, **then** the report shows the index snapshot it used and offers *Re-index changed files*. |

## 6. Scope and releases

| | **MVP (alpha → beta)** | **v1.1** | **Later** |
|---|---|---|---|
| Edge kinds | Messaging (publish/subscribe), SQL table, HTTP route (server and client, including proxy route config), linked source | gRPC (proto, duplicate protos), config and orchestrator wiring | Infrastructure as code, schema registries (AsyncAPI, protobuf registries) |
| Contract grouping | Same-name types with field diff | Shape-based matching (renamed copies) | Org-defined contract aliases |
| Entry points | Symbol CodeLens or context menu, chat `/impact`, Graph node | Working-tree diff | PR check and comment (OP-10) |
| Output | Panel report, copy as Markdown, send to agent | Owner hints (CODEOWNERS) | Test-gap overlay (OP-11) |
| Stacks | One or two stacks Code0 already indexes well **[H: confirm with the support matrix]**; C#/.NET is the reference benchmark through eShop | More language packs | Custom org rules |

## 7. Functional requirements

Priority uses **MoSCoW**: Must, Should, Could.

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | **Messaging edges.** Detect publish calls and subscription registrations. Resolve the event identity by a convention configured per framework: type name (eShop: `AddSubscription<TEvent, THandler>`, `GetType().Name`), topic string, or attribute. | Must |
| FR-2 | **Table edges.** Map ORM entities to tables and schemas (for example, EF `ToTable` and `DbSet`). Detect table references in SQL string literals (for example, `ordering.orders` in `GracePeriodOrdersRepository.cs`). | Must |
| FR-3 | **Route edges.** Extract server route templates, including group prefixes and API versions (`MapGroup("api/catalog")`). Extract client calls: base-address constants plus relative paths. Extract proxy and forwarder route configuration (YARP `AddRoute`, `MapForwarder`). | Must (server and client); Should (proxy) |
| FR-4 | **Logical contracts.** Group types with the same name across services or repositories. Compare their fields and classify each difference as **breaking** (a field the consumer needs is missing in the publisher, or the types are incompatible), **compatible** (the consumer reads a subset; the types differ but are compatible through serializer configuration, such as an enum with a string converter), or **unknown**. Nested contract types are compared recursively. | Must |
| FR-5 | **Linked-source edges.** Detect files compiled into several projects (for example, `<Compile Include="..\Shared\…">`). | Should |
| FR-6 | **gRPC edges.** Link proto services and methods to their implementations and clients; group duplicate `.proto` files. | Should (v1.1) |
| FR-7 | **Configuration edges.** Orchestrator references and environment wiring (for example, Aspire `WithReference`, compose files). | Could (v1.1) |
| FR-8 | **Edge record.** Every edge stores: kind, source, target, ≥ 1 evidence location (path and line range), confidence (`exact`, `heuristic` or `inferred`), extractor id and version, and index snapshot (commit). | Must |
| FR-9 | **Entry points.** "Show impact" from a symbol (CodeLens and context menu), the chat command `/impact <symbol or path>`, and a Graph node action. | Must |
| FR-10 | **Report content.** A summary line ("N consumers · M services · K silent"); a list grouped by service; each row shows the consumer, edge kind, confidence, a silent flag and an evidence link; a field-drift table for logical contracts. | Must |
| FR-11 | **Coverage disclosure.** List repositories in the organisation that aren't indexed, extractors that failed or don't support the stack, and skipped files on the path. Wording rules: never "safe" or "no impact"; always "found in indexed repositories". | Must |
| FR-12 | **Send to agent.** Package the report as structured context for the selected agent (Code0 lead agent or external CLI). Respect the session mode; never trigger edits automatically. | Must |
| FR-13 | **Export.** Copy the report as Markdown, with relative links. | Should |
| FR-14 | **Feedback.** Mark an edge correct or wrong; add a missing consumer with a file link. | Must |
| FR-15 | **Freshness.** Show the snapshot; warn when the working tree differs on the path; re-index changed files incrementally. | Must |
| FR-16 | **Filters.** By edge kind, confidence and repository. Default view: exact and heuristic edges, with inferred edges collapsed. | Should |
| FR-17 | **Large fan-out handling.** Above 50 consumers, summarise by service and offer drill-down. | Should |
| FR-18 | **Org rules.** Let an organisation declare its own conventions, for example "the routing key is attribute X". | Could |

## 8. Non-functional requirements [H targets]

| Area | Requirement |
|---|---|
| Performance | Impact report p95 ≤ 3 s on a warm index, for an organisation of ≤ 50 repositories and ≤ 5M LOC. Edge extraction adds ≤ 25% to full indexing time and ≤ 1 s to incremental re-indexing of a saved file. |
| Accuracy | `exact` edges: precision ≥ 95%. `heuristic`: ≥ 80%. Recall ≥ 85% on the benchmark set (§13). |
| Privacy | Edges contain only structural metadata (names, paths, line ranges), consistent with the current catalogue [L]. **No source text or SQL bodies leave the machine.** New edge kinds appear in the upload preview (OP-07) and respect path exclusions. |
| Security | Static analysis only: never run repository code, build scripts or package installs. |
| Reliability | A failed extractor degrades only its own edge kind and is reported in coverage; it never blocks the report. |
| Accessibility | Keyboard-navigable; confidence and silent status use **icon plus text**, not colour alone; screen-reader labels on every row. |
| Compatibility | VS Code ≥ 1.90 [L]; works with every provider option (OpenRouter and CLIs), because the report itself is deterministic and needs no model. |
| Observability | Every report records its duration, consumer count, coverage percentage and extractor failures (with no code content). |

## 9. User experience

### 9.1 Entry points

1. **CodeLens** above a contract-like declaration, for example `⚡ 3 consumers (3 silent) · Show impact`.
2. **Context menu:** *Code0: Show impact*.
3. **Chat:** `/impact OrderStatusChangedToPaidIntegrationEvent`. The lead agent answers with the report card and can then reason over it.
4. **Graph:** select a node → *Impact*.

### 9.2 States

These are designed in [wireframes](diagrams/wireframes.md).

| State | Shown when | Key content |
|---|---|---|
| Main | The report is ready | Summary, grouped consumers, drift table, coverage chip, actions |
| Loading | Computing, or the index is warming up | Progress by stage; partial results stream in |
| Empty | No consumers found | "No consumers found **in indexed repositories**", plus the coverage panel opened by default |
| Partial coverage | Some extractors or repositories missing | A warning banner with what's missing and how to fix it |
| Stale | The working tree differs from the snapshot | A banner with *Re-index changed files* |
| Error | Index unavailable or extraction failed | A plain-language cause, a retry, and a link to logs |

### 9.3 Copy principles

- Say **"found in indexed repositories"**, never "all".
- Write confidence as **words** ("exact", "likely", "possible") with tooltips explaining how each was found.
- Every number links to the list it counts.

## 10. User flows

### 10.1 High-level user journey

Source: [diagrams/user_journey.mmd](diagrams/user_journey.mmd).

```mermaid
journey
    title Changing a shared event contract, with Impact Lens
    section Before the change
      Open the event type in the editor: 4: Changer
      See the CodeLens showing 3 silent consumers: 5: Changer
      Open the impact report: 5: Changer
    section Understand
      Review consumers grouped by service: 5: Changer
      Check field drift between copies: 4: Changer
      Read the coverage panel: 3: Changer
    section Act
      Send the report to the coding agent: 5: Changer, Agent
      Review and approve the agent's plan: 4: Changer
      Copy the report into the PR description: 4: Changer
    section Review
      Reviewer reads the report in the PR: 5: Reviewer
      Reviewer flags a missing consumer: 3: Reviewer
```

### 10.2 Feature workflow and decision points

Source: [diagrams/feature_workflow.mmd](diagrams/feature_workflow.mmd).

```mermaid
flowchart TD
    A["User asks for impact: CodeLens, menu, /impact or Graph"] --> B{"Is the index ready?"}
    B -- "No" --> B1["Loading state: index or warm up, stream partial results"] --> C
    B -- "Yes" --> C{"Does the working tree differ on the path?"}
    C -- "Yes" --> C1["Stale banner: offer re-index of changed files"] --> D
    C -- "No" --> D["Resolve the symbol to contract kinds: event, table, route, type, file"]
    D --> E{"Is it a known contract kind?"}
    E -- "No" --> E1["Fall back to compile-time references, with a note that no contract edges apply"] --> H
    E -- "Yes" --> F["Collect edges from the org graph: messaging, table, route, linked source"]
    F --> G["Group same-name copies into a logical contract; compute field drift"]
    G --> H["Compute coverage: unindexed repos, failed or unsupported extractors, skipped files"]
    H --> I{"Any consumers found?"}
    I -- "No" --> I1["Empty state: none found in indexed repositories, coverage panel open"]
    I -- "Yes" --> J{"Is coverage complete?"}
    J -- "No" --> J1["Main report plus a partial-coverage banner"]
    J -- "Yes" --> J2["Main report"]
    J1 --> K{"User action"}
    J2 --> K
    I1 --> K
    K -- "Open evidence" --> K1["Jump to file and line"]
    K -- "Send to agent" --> K2{"Session mode"}
    K2 -- "Normal or Planned" --> K3["Agent proposes a plan; user approves or declines"]
    K2 -- "Auto or Coffee" --> K4["Confirm dialog: the agent may edit N files across M services"]
    K -- "Feedback" --> K5["Mark the edge correct or wrong, or add a missing consumer"]
    K -- "Export" --> K6["Copy as Markdown for the PR"]
```

### 10.3 Interaction sequence

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant UI as Code0 panel (VS Code)
    participant IE as Impact engine (local) [H]
    participant LG as Local index and edge store [H]
    participant OG as Org catalogue (Frigga backend) [L]
    participant AG as Coding agent (Code0 lead or CLI) [L]

    Dev->>UI: Show impact (symbol)
    UI->>IE: impact(symbolId, snapshot)
    IE->>LG: local edges for the symbol
    IE->>OG: edges from other indexed repositories (structure only)
    OG-->>IE: consumer edges and the list of indexed repositories
    IE->>IE: group contracts, compute drift and coverage
    IE-->>UI: report (consumers, evidence, confidence, coverage)
    Dev->>UI: Send to agent
    UI->>AG: structured context (report)
    AG-->>UI: proposed plan (Normal or Planned: needs approval)
```

## 11. System design (proposed; an assumption, not Code0's actual architecture) [H]

Source: [diagrams/system_architecture.mmd](diagrams/system_architecture.mmd).

```mermaid
flowchart LR
    subgraph Dev["Developer machine (local) [H]"]
        direction TB
        Ext["Code0 VS Code extension [L]"]
        Idx["Existing indexer [L]: symbols, imports, routes, tables, queue refs"]
        subgraph Packs["NEW: contract extractor packs"]
            XM["Messaging extractor"]
            XS["SQL and ORM table extractor"]
            XR["HTTP route and proxy extractor"]
            XL["Linked-source extractor"]
        end
        ES[("Local edge store, NEW")]
        IE["Impact engine, NEW: traversal, contract grouping, drift, coverage"]
        UI["Impact panel, CodeLens, /impact"]
        AG["Agent runtime [L]: lead agent or external CLI"]
        Src[("Source files: never uploaded [L]")]
    end
    subgraph Cloud["Frigga backend or self-hosted [L]"]
        Cat[("Org structure catalogue [L]")]
        Edg[("Org contract edges, NEW: structural metadata only")]
        Fb[("Anonymised edge feedback, NEW")]
    end
    Src --> Idx --> Packs --> ES
    ES -- "structural edges (upload preview, OP-07)" --> Edg
    Idx --> Cat
    UI --> IE
    IE --> ES
    IE -- "query other repos' edges" --> Edg
    IE -- "indexed repo list" --> Cat
    UI -- "Send to agent" --> AG
    UI -- "edge feedback" --> Fb
```

**Design notes [H]**
- **Extractor packs are framework-aware and declarative where possible**, for example "a subscription is `AddSubscription<TEvent, _>`, and the event identity is `TEvent.Name`". This lets org rules (FR-18) reuse the same mechanism.
- **Confidence levels:**
  - `exact`: resolved through symbols, for example generic type arguments.
  - `heuristic`: string literal matched against a known pattern, for example a route template or a SQL table name.
  - `inferred`: a model suggestion, never shown by default.
- **The report path needs no model,** so it's fast, reproducible and identical on every provider. Models are used only after hand-off.

### Edge record (proposed)

```json
{
  "kind": "subscribes",
  "contract": "OrderStatusChangedToPaidIntegrationEvent",
  "source": { "repo": "eShop", "project": "Catalog.API", "symbol": "OrderStatusChangedToPaidIntegrationEventHandler" },
  "target": { "logicalContract": "msg:OrderStatusChangedToPaidIntegrationEvent" },
  "evidence": [ { "path": "src/Catalog.API/Extensions/Extensions.cs", "lines": [33, 33] } ],
  "confidence": "exact",
  "silent": true,
  "extractor": "dotnet-eventbus@0.1",
  "snapshot": "f75cb1d"
}
```

## 12. Edge cases

| Case | Expected behaviour |
|---|---|
| Dynamic topic or route built at run time (string concatenation) | Edge marked `heuristic` or hidden, and listed in coverage as "dynamic references not resolved: n" |
| Two unrelated types share a name (for example, `Item`) | Group only when the names are qualified as contracts (suffix, base type, registration) **and** the shapes overlap above a threshold; otherwise show them as "possibly related" |
| Very large fan-out (logging, base classes) | Summarise per service (FR-17); exclude framework base types by default |
| Consumer in a repository that isn't indexed | It can't be found. The coverage panel names the organisation's repositories that aren't indexed |
| Copies differ in type but are wire-compatible (eShop: `OrderStatus` is an enum in Ordering.API and a `string` in WebApp; the enum has `[JsonConverter(typeof(JsonStringEnumConverter))]`) | Classify as *compatible*, with the reason shown. A naive type diff would report a false "breaking" drift [V] |
| Generated code (EF migrations, designer files) | Excluded from consumers, shown as "generated" when relevant (for example, a migration touching the table) |
| Rename in progress (old name in the index, new name locally) | Stale banner; the report uses the snapshot and offers re-index |
| The user's provider is down | The report still works (no model); only *Send to agent* is disabled, with an explanation |
| Session in Auto or Coffee mode | *Send to agent* asks for confirmation that names the number of files and services the agent may touch |

## 13. Validation benchmark (acceptance gate for beta)

eShop at `f75cb1d` is the **reference benchmark**. Expected results are verified in [02](02_repository_analysis.md) [V].

| Query | Expected consumers (minimum) | Edge kind | Silent? |
|---|---|---|---|
| `OrderStatusChangedToPaidIntegrationEvent` (Ordering.API) | Catalog.API (`Extensions.cs:33`), Webhooks.API (`Extensions.cs:23`), WebApp (`Extensions.cs:46`); a logical contract of **4 copies**. Drift: Catalog and Webhooks read `OrderId` and `OrderStockItems` only; WebApp reads `OrderId`, `OrderStatus` (as a string), `BuyerName` and `BuyerIdentityGuid`. **0 breaking, with the enum→string case classified as compatible** | subscribes | Yes |
| Table `ordering.orders` (`OrderingContext`) | OrderProcessor `GracePeriodOrdersRepository.cs:25-26` | queries-table | Yes |
| Catalog route group `api/catalog` | YARP routes `eShop.AppHost/Extensions.cs:106-151`; WebApp forwarder `WebApp/Program.cs:32`; clients `WebAppComponents/Services/CatalogService.cs:9`, `ClientApp/Services/Catalog/CatalogService.cs:11` | calls-route | Yes |
| `src/Shared/MigrateDbContextExtensions.cs` | Ordering.API, Catalog.API, Webhooks.API (csproj `Compile Include`), and the other linked projects in [02 HC-9](02_repository_analysis.md#hidden-couplings-high-value-for-testing-code0) | includes-source | Yes |
| `CatalogItem` (Catalog.API) | `WebAppComponents/Catalog/CatalogItem.cs`, `ClientApp/Models/Catalog/CatalogItem.cs`, with field drift | logical contract | Yes |
| `basket.proto` (v1.1) | `ClientApp/Services/Basket/Protos/basket.proto` (duplicate) | calls-rpc | Yes |

**Gate:** 100% of the rows above found (MVP rows), precision ≥ 95% on `exact` edges, plus two design-partner repositories in other stacks with recall ≥ 85%.

## 14. Success metrics [H]

| Type | Metric | Target (90-day beta) |
|---|---|---|
| **North star** | Share of contract-changing commits by beta users that were **preceded by an impact report** | ≥ 30% |
| Adoption | Weekly users of Impact Lens / weekly active users | ≥ 35% |
| Actionability | Reports followed by *Send to agent*, *Export* or *Open evidence* | ≥ 60% |
| Value | "Did this report change what you did?" → Yes (in-product, sampled) | ≥ 40% |
| Quality | Precision (`exact`); recall on the benchmark | ≥ 95%; ≥ 85% |
| Quality | Edges marked "wrong", per 100 reports | ≤ 3 |
| Outcome | Missed-consumer incidents in beta teams, against the baseline collected in the alpha | Downward trend |
| Guardrail | Increase in indexing time; extension memory; chat latency | ≤ 25%; ≤ +150 MB; no regression |

### Analytics events (no code content, no symbol names)

| Event | Properties |
|---|---|
| `impact_report_requested` | entry_point, contract_kind |
| `impact_report_rendered` | consumers, silent_count, services, duration_ms, coverage_pct, stale |
| `impact_edge_feedback` | verdict, edge_kind, confidence |
| `impact_handoff` | agent_type, mode |
| `impact_export` | format |
| `impact_coverage_viewed` | gaps_count |

## 15. Rollout plan

| Phase | Duration [H] | Audience | Exit criteria |
|---|---|---|---|
| 0. Spike and benchmark | 3 weeks | Internal | Messaging and table extractors pass the eShop rows |
| 1. Alpha | 6 weeks | Internal and 3 design partners, behind a flag | Benchmark gate met; no privacy issues; baseline incidents collected |
| 2. Beta | 90 days | Opt-in, all organisations | North star ≥ 30%; wrong edges ≤ 3/100; guardrails met |
| 3. GA | — | Everyone; on by default for supported stacks | Support matrix published (OP-06); docs and changelog |

## 16. Risks and mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| False negatives build false confidence | Medium | High | Mandatory coverage panel; "found in indexed repositories" wording; benchmark gate |
| Noisy heuristic edges | Medium | Medium | Confidence levels; inferred hidden by default; feedback loop |
| Framework diversity balloons the scope | High | Medium | Ship packs by stack; org rules (FR-18); prioritise by customer stack |
| Privacy concerns about new metadata | Low | High | Structure only; included in the upload preview; per-path exclusions |
| Performance on large organisations | Medium | Medium | Incremental extraction; precomputed contract groups; fan-out summaries |
| Overlap with future IDE or vendor features | Medium | Medium | Moat = org-wide, cross-repository graph plus agent hand-off |

## 17. Dependencies and open questions

**Dependencies:** the existing indexer's extension points [H]; the catalogue schema accepting new edge kinds [H]; a published support matrix (OP-06); upload preview (OP-07) for privacy parity; FP-2's evidence badge pattern (recommended, not required).

**Open questions**
1. Which languages and frameworks does Code0 index best today? This sets the MVP stack.
2. Is the org catalogue queried live, or synced locally? This affects §11 and latency.
3. Should silent consumers block a commit, as a pre-commit or CI policy, or only inform? Proposed: inform only in v1.
4. How should consumers in repositories the user can't access be handled? Proposed: show the count and owning team, not paths.
5. Pricing: is Impact Lens part of the free tier, or of an organisation plan? It needs a business decision, because pricing beyond "Free" isn't public [L].

## 18. Appendix: wireframes

Low-fidelity wireframes for the main, loading, empty, partial-coverage, stale and error states, plus the chat card and the CodeLens, are in **[diagrams/wireframes.md](diagrams/wireframes.md)**.
