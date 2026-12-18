# 04: Product Improvement Opportunities

> **12 opportunities**, each tied to an observation ([01](01_product_experience_report.md)), a verified eShop fact ([02](02_repository_analysis.md)) or dated research ([03](03_developer_problem_research.md)). The scores are **product judgements [H]**: inputs to discuss with the Code0 team, not measurements. Nothing here assumes how Code0 is built internally; implementation notes are labelled as assumptions.

## Summary

| ID | Opportunity | Theme | Evidence | RICE | Quadrant |
|---|---|---|---|---|---|
| OP-01 | Safe-by-default session mode, with one clear mode indicator | Trust and safety | [O] U-1, U-2, U-4 | **160** | Quick win |
| OP-02 | Model provenance and pinning on every answer | Trust | [O] U-3 | **36** | Quick win |
| OP-08 | A provider setup wizard with CLI detection | Activation | [O] F-2, [V] F-3 | **32** | Quick win |
| OP-06 | An index coverage report and a published support matrix | Trust, activation | [R] G-1 | **27** | Quick win |
| OP-07 | A catalogue upload preview, with a retention and region statement | Privacy, enterprise | [R] G-2 | **25** | Quick win |
| OP-05 | An evidence ledger: cited, verifiable answers | Trust | [R] P5 | **18** | Strategic bet |
| OP-04 | Duplicate-contract and drift detection | Change safety | [V] HC-1, HC-6, HC-7 | **10** | Quick win (ships with the PRD) |
| OP-12 | Value metrics in Session Usage | Monetisation | [R] P6 | **8.3** | Fill-in |
| OP-03 | Contract-aware edges in the graph and blast radius | Change safety (core) | [V] HC-1, 2, 5, 8, 9; [R] P4 | **7.5** | **Strategic bet: PRD** |
| OP-09 | A guided repository tour for onboarding | Onboarding | [R] P3 | **6.7** | Strategic bet |
| OP-10 | An impact report in PR Reviewer and CI | Change safety | [R] P4 | **6.3** | Strategic bet (after OP-03) |
| OP-11 | A test-gap overlay on blast radius | Quality | [V] §10 | **3.8** | Fill-in |

**RICE** = Reach × Impact × Confidence ÷ Effort.
- **Reach:** the share of active users affected in a quarter, as a percentage.
- **Impact:** 3 massive, 2 high, 1 medium, 0.5 low.
- **Confidence:** a percentage.
- **Effort:** person-weeks.

In the chart below, effort is placed on a scale where 1 week ≈ 0.08, 4 weeks ≈ 0.3, 6 weeks ≈ 0.52 and 12 weeks ≈ 0.9. Value combines Impact, Reach and strategic fit [H].

All four inputs are assumptions [H].

## Opportunity details

### OP-01: Safe-by-default session mode

- **Problem [O]:** the mode pill opened on **Auto** while the header said "asks first" and the empty state promised nothing happens without approval (U-1). The badge didn't change when the mode did (U-2), and Coffee mode sits behind an unlabelled icon (U-4).
- **Proposal:**
  - New sessions start in **Normal**, or in the user's last *explicitly chosen* mode.
  - Merge the badge and the pill into **one mode control**, with a short description of each mode's consequences.
  - Ask for confirmation the first time a user selects Auto or Coffee in a workspace.
  - Add an org admin policy that sets the "maximum autonomy".
- **Why it matters:** DORA links AI adoption to lower stability [R]. Unintended autonomy is the fastest way to lose a team's trust.
- **Success metric:** the share of sessions that start in an autonomous mode without an explicit choice goes to 0%. Accidental-autonomy reports go to 0.
- **RICE:** R 100 × I 2 × C 80% ÷ E 1 = **160**.

### OP-02: Model provenance and pinning

- **Problem [O]:** "Auto (free)" doesn't reveal which model answered. Quality, latency and the data path all depend on it.
- **Proposal:**
  - Show the resolved model and provider on every answer, for example "answered by ‹model› via OpenRouter".
  - Let the user **pin** a model for a session.
  - Record the model in Session Usage and in shared plans.
- **Success metric:** 100% of answers carry provenance. Track the share of sessions with a pinned model.
- **RICE:** R 90 × I 1 × C 80% ÷ E 2 = **36**.

### OP-03: Contract-aware edges in the graph and blast radius ★ PRD

- **Problem [V]:** most of eShop's change risk is in edges that aren't compile-time references: messaging by class name (HC-1), raw SQL across services (HC-2), string proxy routes (HC-5), runtime callback wiring (HC-8) and linked source (HC-9). "70% of outages are due to changes" [R], and practitioners name change impact analysis as a top microservice challenge [R].
- **Proposal:** extract **contract edges**: publish and subscribe by event or topic, SQL to table, HTTP client to route, gRPC client to service, config wiring, and linked or shared source. Give each edge a confidence level and an evidence location. Turn them into a **cross-boundary impact report**.
- **Why RICE undervalues it:** the effort is large, but it makes Code0's core promise ("system-wide context") true for event-driven systems, and it's the hardest feature for an IDE or compiler to copy. It's chosen as a **strategic bet** despite its RICE score.
- **RICE:** R 60 × I 3 × C 50% ÷ E 12 = **7.5**.

### OP-04: Duplicate-contract and drift detection

- **Problem [V]:** `OrderStatusChangedToPaidIntegrationEvent` exists in 4 copies, `CatalogItem` in 3 and `basket.proto` in 2. Each can drift silently.
- **Proposal:**
  - Detect types and schemas that share a name or shape across services.
  - Group them as **one logical contract**.
  - Flag field differences, such as a property present in the publisher but not in a consumer.
  - Show drift in chat, in the Graph and in PR review.
- **RICE:** R 40 × I 2 × C 50% ÷ E 4 = **10**. It's delivered as part of the PRD scope (FR-4).

### OP-05: Evidence ledger for answers

- **Problem [R]:** 46% of developers distrust AI accuracy, and 66% cite "almost right" answers (Stack Overflow 2025).
- **Proposal:**
  - Each claim in an answer links to its **evidence** (file:line, graph edge, the tool call that found it).
  - Each claim shows a **status**: verified by a deterministic graph or index query, or inferred by the model.
  - Each answer lists **coverage gaps** ("I couldn't see: runtime config").
  - A "re-verify" action re-runs the deterministic checks.
- **RICE:** R 90 × I 2 × C 60% ÷ E 6 = **18**. See [FP-2](05_feature_proposals/02_evidence_ledger.md).

### OP-06: Index coverage report and support matrix

- **Problem [R]:** supported languages aren't stated anywhere, so users can't tell whether their stack will index well (F-5, G-1).
- **Proposal:**
  - Publish a support matrix: languages, frameworks, and which edge types each supports.
  - After indexing, show a **coverage report** per repository: files parsed or skipped, symbols, routes, tables and queue references found, and the parts of the stack the index doesn't understand.
- **RICE:** R 100 × I 1 × C 80% ÷ E 3 = **27**.

### OP-07: Catalogue upload preview and governance

- **Problem [L] / [R]:** a structure catalogue is shared with the organisation, but retention and hosting region aren't stated (G-2). Self-hosting exists, but you can only find it in settings.
- **Proposal:**
  - Before the first upload of a repository, show a **preview and summary** of what will be shared (counts by kind, sample entries).
  - Add per-path exclusions, a published retention and region policy, a "delete this repository from the org graph" action, and an audit log.
- **RICE:** R 70 × I 2 × C 70% ÷ E 4 = **25**.

### OP-08: Provider setup wizard with CLI detection

- **Problem [O] / [V]:** choosing a provider is a blind decision (F-2). A user with the Claude Code VS Code extension but no CLI on PATH may not see Claude Code as an option (F-3).
- **Proposal:**
  - A first-run wizard that detects available CLIs, including ones bundled with IDE extensions where their terms allow it.
  - A comparison of quality, cost and data path, and a health check, for example "send a test prompt".
- **RICE:** R 80 × I 1 × C 80% ÷ E 2 = **32**.

### OP-09: Guided repository tour

- **Problem [R]:** ramp-up takes weeks to months (Rastogi 2015), and chat assumes the newcomer knows what to ask.
- **Proposal:** a generated, navigable tour built from the graph: architecture map, key flows, a glossary, "where to change X" recipes, and checkpoints. See [FP-3](05_feature_proposals/03_repo_tour_guided_onboarding.md).
- **RICE:** R 40 × I 2 × C 50% ÷ E 6 = **6.7**.

### OP-10: Impact report in PR Reviewer and CI

- **Problem [R]:** most outages come from changes, and impact is easiest to act on *at review time*.
- **Proposal:** run the OP-03 impact report on a diff and post it as a PR comment or check, listing affected consumers, owners and untested paths. This depends on OP-03.
- **RICE:** R 50 × I 2 × C 50% ÷ E 8 = **6.3**.

### OP-11: Test-gap overlay on blast radius

- **Problem [V]:** PaymentProcessor and OrderProcessor have no test project, and nothing tests the cross-service event contracts.
- **Proposal:** mark each node in the blast radius as **tested, partly tested or untested**, using test-to-code references. Hand untested nodes to the Test Writer agent.
- **RICE:** R 30 × I 1 × C 50% ÷ E 4 = **3.8**.

### OP-12: Value metrics in Session Usage

- **Problem [R]:** perceived AI speed-ups can be wrong (METR 2025: 19% slower, but believed 20% faster). Buyers need outcome evidence.
- **Proposal:** add outcome metrics next to tokens and time:
  - impact reports viewed before merge
  - answers with full evidence
  - plans completed without rework
  - a team-level weekly digest
- **RICE:** R 50 × I 1 × C 50% ÷ E 3 = **8.3**.

### Also considered, not prioritised

- Exporting graphs and traces as Mermaid or Markdown for design docs.
- Free-tier rate-limit and budget warnings.
- Memory governance: view, edit and scope agent memory, and spot memory that's out of date after commits. Partly covered by the listing's approval flow [L].

## Prioritisation matrix

```mermaid
quadrantChart
    title Value vs effort (assumption-based scores)
    x-axis Low effort --> High effort
    y-axis Low value --> High value
    quadrant-1 Strategic bets
    quadrant-2 Quick wins
    quadrant-3 Fill-ins
    quadrant-4 Deprioritise
    OP-01 Safe mode: [0.08, 0.85]
    OP-02 Model provenance: [0.15, 0.6]
    OP-08 Provider wizard: [0.15, 0.55]
    OP-06 Coverage report: [0.22, 0.68]
    OP-07 Upload preview: [0.3, 0.62]
    OP-05 Evidence ledger: [0.52, 0.78]
    OP-04 Contract drift: [0.3, 0.7]
    OP-03 Contract edges: [0.9, 0.95]
    OP-09 Repo tour: [0.52, 0.56]
    OP-10 PR impact: [0.65, 0.72]
    OP-11 Test gaps: [0.3, 0.35]
    OP-12 Value metrics: [0.25, 0.4]
```

## Recommended sequencing

| Release | Contents | Rationale |
|---|---|---|
| **Now: trust hygiene** (about 1 sprint) | OP-01, OP-02, OP-08 | Cheap; removes first-run trust and safety problems seen in testing [O] |
| **Next: transparency** (about 1 quarter) | OP-06, OP-07, OP-05 (MVP) | Users can see what Code0 knows, what it shares, and why it says what it says |
| **Bet: change safety** (about 2 quarters) | **OP-03 + OP-04** (the PRD), then OP-10, OP-11 | Makes "system-wide context" true for event-driven and polyglot systems; the hardest to copy |
| **Growth** | OP-09, OP-12 | Onboarding and proof of value once the graph is trustworthy |
