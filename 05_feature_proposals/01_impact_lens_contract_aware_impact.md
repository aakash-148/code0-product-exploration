# FP-1: Impact Lens, contract-aware change impact

> **One-liner:** before you change a type, table, route or event, Code0 shows **every consumer across every repository**, including the ones the compiler can't see, with evidence and a confidence level for each.
>
> Status: proposal · Opportunities: OP-03, OP-04 (and OP-10, OP-11 later) · **Selected for the full PRD: [06](../06_product_requirements_document.md)**

## 1. Problem

Modern systems are coupled through **contracts that aren't code references**: message topics, table names, HTTP routes, proto files and configuration. Changing one compiles cleanly and breaks a consumer at run time.

- **Evidence [R]:**
  - "Roughly 70% of outages are due to changes in a live system" (Google SRE book, 2016).
  - Microservice practitioners name "change impact analysis efforts" as a key API-evolution challenge and call for automation (Lercher et al., 2023/2024).
- **Evidence [V], eShop:**
  - Renaming `OrderStatusChangedToPaidIntegrationEvent` in Ordering.API breaks 3 consumers silently. The RabbitMQ routing key is the class name (`RabbitMQEventBus.cs:33`), and each service has its own copy of the record (HC-1).
  - OrderProcessor runs `SELECT "Id" FROM ordering.orders` against another service's schema (HC-2).
  - The mobile BFF routes are string paths (HC-5).
  - `src/Shared` is compiled into 5 projects through linked source (HC-9).
- **Code0 today:** blast radius over "modules, directories, dependencies and repositories" [L]. Whether it includes these edge kinds isn't stated [H]. A blast radius that misses them gives **false confidence**.

## 2. Users and jobs to be done

| User | Job | Current workaround |
|---|---|---|
| Backend engineer changing a contract | "Tell me who I'll break before I push." | Grep across repositories, ask in Slack, wait for a staging failure |
| Reviewer or tech lead | "Is this PR safe to merge, and who should review it?" | Tribal knowledge, CODEOWNERS |
| Coding agent (Claude Code, Codex and others) | "Give me the full set of files this change has to touch." | It guesses from the open files (P7 in [03](../03_developer_problem_research.md)) |

## 3. Proposed solution

1. **Contract edge extraction.** Extend the local index with typed edges. Each edge has a kind, a source, a target, **evidence (file:line)** and a **confidence** (exact, heuristic or inferred). The kinds:
   - `publishes` and `subscribes` (by event type or topic)
   - `queries-table` (raw SQL and ORM mappings)
   - `calls-route` (HTTP client → server route template)
   - `calls-rpc` (gRPC client → service and method)
   - `wired-by-config` (orchestrator or environment wiring)
   - `includes-source` (linked or shared files)
2. **Logical contracts.** Group same-named or same-shaped declarations across services into one contract, and flag field drift between the copies (OP-04).
3. **Impact report.** You can ask for it from a symbol (CodeLens or right-click), from chat (`/impact`), from the Graph, or from a diff. It lists affected consumers grouped by service and repository, marks the **silent breakers** (no compile-time link), and shows each edge's confidence and evidence plus a coverage disclosure.
4. **Agent hand-off.** One click sends the report to the selected agent as task context, for example "update all 4 copies of the event".

## 4. Scope

| MVP | Later |
|---|---|
| Edge kinds: messaging, SQL tables, HTTP routes, linked source; duplicate-contract grouping | gRPC, config wiring, infrastructure as code; PR and CI check (OP-10); test-gap overlay (OP-11) |
| Entry points: symbol, chat command, Graph | Diff and PR entry, scheduled drift reports |
| Stacks that Code0 already indexes well (assumption: verify against the support matrix) | Custom org rules ("our routing key is the `topic` attribute") |

## 5. Success metrics [H targets]

| Metric | Target after a 90-day beta |
|---|---|
| Precision of "exact" edges (user-confirmed or measured on a benchmark) | ≥ 95% |
| Recall on a labelled benchmark (eShop HC-1, 2, 5, 9 plus 2 partner repositories) | ≥ 85% |
| Weekly users who open an impact report before a contract-changing commit | ≥ 30% of weekly active users |
| Reported "missed consumer" incidents among beta teams | Fewer than at baseline (baseline measured in the alpha) |

## 6. Risks

| Risk | Mitigation |
|---|---|
| Heuristic edges produce noise | Show confidence; default the view to exact and heuristic edges; let users give feedback per edge |
| Conventions vary by framework | Extractor packs per framework; org-level custom rules |
| Users read "no consumers" as "safe" | Always show a coverage disclosure; "no consumers found **in indexed repositories**" |
| Privacy: new edge metadata is shared | Edges are structural, like the existing catalogue [L]; include them in the upload preview (OP-07) |

## 7. Effort and dependencies [H]

About 10–14 person-weeks for the MVP across indexing, UX and evaluation. It depends on the existing indexer and catalogue (internals unknown; integration points are assumptions) and on a labelled benchmark set.

## 8. Alternatives considered

- **LLM-only impact answers in chat.** Cheap, but not verifiable and inconsistent between runs. It makes P5 (trust) worse.
- **Runtime tracing (OpenTelemetry).** Accurate for paths that actually run, but it needs a deployed system and can't see paths that haven't run yet. A complementary signal for later.
- **Contract registries (AsyncAPI, schema registry).** Great where they exist, but most teams don't have one. Impact Lens can *import* them as a high-confidence source.
