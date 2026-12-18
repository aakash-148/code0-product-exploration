# 01: Product Experience Report, Code0

> **Scope and honesty note.** Hands-on testing covered **installation, sign-in state and the first view of the chat panel** (task T0, part 1) in Code0 **2.3.5** on 2026-12-18. Tasks T1–T9 were designed and given verified reference answers ([02 Appendix A](02_repository_analysis.md#appendix-a--verification-reference-for-code0-tasks)) but were **not run**. Wherever this report talks about how Code0 behaves on them, the statement is a **projection [H]** based on the listing, the public Code0 repository and the structure of eShop. None of it is an observation.
>
> Labels: [L] listing claim · [O] observed · [V] independently verified · [R] external research (dated) · [H] hypothesis or projection · [I] illustrative scenario. See the [README](README.md#evidence-labels).

## Executive summary

- **What Code0 is:** a VS Code extension that indexes repositories **locally** into a structural graph, shares a "catalogue of structure" with your organisation, and puts a chat, an agent team, a code graph, a function tracer, a Git tree and a planning workflow on top of it. You can run it on free OpenRouter models or on a coding-agent CLI you already have [L].
- **Its strongest idea:** "understand your codebase before you change it". That targets the most expensive part of software work: developers spend about 58% of their time on comprehension (Xia et al., IEEE TSE, 2018) [R], and "finding information" is the top friction in Atlassian's 2025 DevEx report [R].
- **First-run impressions [O]:** the panel is clean, sets expectations in plain words ("it cannot touch your code until you approve a plan"), and works straight away on a free model. But the **mode selector came up preselected on "Auto" while the header badge said "asks first"**, and the default model, **"Auto (free)"**, doesn't say which model will answer.
- **The biggest open question [H]:** does the graph see coupling that **isn't a compile-time reference**? In eShop that means messaging by class name, raw SQL across services, string-based proxy routes, duplicated contracts and linked source. Most of eShop's real change risk sits there ([02 §8](02_repository_analysis.md#8-relationships-between-components)) [V]. Nothing public says whether Code0 covers it, and **supported languages are not stated anywhere** [R].
- **Verdict:** a promising, differentiated product: an org-wide graph, bring-your-own-agent, and local-first privacy. Its trust surfaces (mode safety, model provenance, index coverage, answer evidence) aren't yet as strong as the promise. Those gaps feed the opportunities in [04](04_product_improvement_opportunities.md) and the PRD in [06](06_product_requirements_document.md).

## 1. Product overview

| Attribute | Value | Label |
|---|---|---|
| Marketplace name | "CodeZero AI IDE" (also written Code0 and CodeZero); category: SCM Providers | [L] |
| Publisher | Frigga Labs | [L] |
| Version tested | **2.3.5**. The installed extension folder is `frigga.code0-2.3.5`; the Marketplace shows it last updated 2026-12-18, first published 2026-09-03 | [V] / [R] |
| Price badge | Free. No pricing is shown for the organisation tier; paid OpenRouter models and agent CLIs run on the user's own keys or subscriptions | [L] |
| Adoption, 2026-12-18 | About 5,150–5,200 installs; 18 ratings, averaging about 4.8 | [L] / [R] |
| Positioning | "Understand your codebase before you change it, with system-wide context for you and your coding agents." | [L] |
| Model access | Free OpenRouter models, or an installed CLI: Claude Code, Codex, Copilot CLI (≥ 1.0.113) or Cursor | [L] |
| Account | A Frigga account in an organisation is required | [L] |
| Data handling | Indexing, Git and agent turns run locally, and source files never leave the machine. A structural map (symbols, imports, routes, dependencies, tables, queue/service references) is shared with the organisation through a Frigga backend. The backend can be self-hosted via `code0.backendUrl`, `code0.identityUrl` and `code0.accountsUrl`. **Hosting region and retention are not stated.** | [L] / [R] |
| Public repository | `github.com/frigga-cloud/code-zero` contains documentation only. The extension is proprietary. On 2026-12-18 it had 0 issues, so it offers no public feedback trail | [R] |
| Supported languages | **Not stated** on the listing or in the README | [R] |

## 2. Intended users

| Segment | Basis | Label |
|---|---|---|
| Engineering teams with many repositories | "indexes your team's repositories into one graph" | [L] |
| Developers who work with coding agents | "hands your coding agent the context it would otherwise have to guess at" | [L] |
| Engineers new to a codebase | Inferred from "understand your codebase before you change it" | [H] |
| Reviewers and tech leads judging change impact | Inferred from the blast-radius and PR Reviewer features | [H] |
| Coding agents themselves (a "machine user") | Code0 sits under Claude Code, Codex, Copilot CLI and Cursor as a context supplier | [L] / [H] |

## 3. Core capabilities: claimed vs tested

| Capability | Vendor claim [L] | Tested? | Result | Verdict |
|---|---|---|---|---|
| Codebase chat | Runs over the org index; text search, symbol lookup, references, reading files without a clone, path dependency graph | UI only | [O] The panel, composer, provider, model and agent selectors are present; no prompt was sent | Untested beyond the UI |
| Modes | Normal, Auto, Planned, Coffee | Partly | [O] The composer pill switches modes; it came up on **Auto**; the header badge "asks first" did not change when it was switched | **Issue found** (see §7, U-1) |
| Model / provider | OpenRouter free, or a CLI | Partly | [O] Defaults: OpenRouter with "Auto (free)". [V] No supported CLI on PATH on the test machine, only the Claude Code *VS Code extension* | Works out of the box; the model is opaque |
| Agent team | Lead agent plus PR Reviewer, Security Reviewer, Git Helper, Bug Hunter, Test Writer | No | The agent selector exists (shows "Code-Zero") [O] | Untested |
| Code Graph and blast radius | Modules, directories, dependencies, repositories | No | The "Graph" tab exists [O] | Untested. Key risk: non-compile-time edges [H] |
| Functions | Trace a function or request end to end across repositories | No | The "Functions" tab exists [O] | Untested |
| Git Tree | History, diff, blame, branches, merge, rebase | No | The "Git Tree" tab exists [O] | Untested |
| Plans and Tasks | Phased plans; one commit per task; shared with the org | No | The "Tasks" tab exists; no separate "Plans" tab [O] | Untested |
| Memory | A diary and fact sheet per agent, with changes proposed for approval | No | — | Untested |
| Skills | `SKILL.md` from `.agents/skills`, `~/.code0/skills`, `~/.claude/skills` | No | — | Untested |
| Session Usage | Tokens, prompts, tool calls and time per day | No | — | Untested |

### Competitive position [H], supported in [03](03_developer_problem_research.md)

| Category | Main job | Where Code0 differs [L] |
|---|---|---|
| Inline completion assistants | Suggest code while you type | Code0 is about **understanding before changing**, not generating |
| Agentic IDE assistants | Answer and edit using the open workspace | An **organisation-wide** index, including repositories that aren't cloned; it supplies context to the agents you already use instead of replacing them |
| Code search and intelligence platforms | Cross-repository search, references, ownership | Combines the graph with agents, plans and tasks **inside the editor** |

## 4. Repository selected

**[dotnet/eShop](https://github.com/dotnet/eShop)** at commit `f75cb1d` (2026-11-30). It's a public reference microservice application: 19 projects, HTTP, gRPC and RabbitMQ, a database per service, and **9 verified hidden couplings** (HC-1 to HC-9). A private company repository was rejected because Code0 uploads a structure catalogue to the organisation. Full analysis: [02](02_repository_analysis.md).

## 5. Exploration activities

### Test plan

| # | Task | Code0 feature | Prompt or action | What "good" looks like (from [02 App. A](02_repository_analysis.md#appendix-a--verification-reference-for-code0-tasks)) | Status |
|---|---|---|---|---|---|
| T0 | Setup and indexing | Sign In, provider, Add Repository, Indexing Status | Add eShop | Indexes C# symbols, routes and tables; a clear upload disclosure | **Partly run** |
| T1 | Architecture overview | Chat | "Give me an architecture overview: services, what each owns, and how they communicate." | The 7 services plus WebApp, Basket as **gRPC**, the outbox, the BFF | Not run |
| T2 | Graph and blast radius | Code Graph | The blast radius of `EventBus` | Its 7 consumers plus **which events** flow (HC-1) | Not run |
| T3 | End-to-end trace | Functions | Trace "place order" | The full saga across 5 services, including the grace-period worker and failure branches | Not run |
| T4 | Change impact | Chat or Graph | "If I change OrderStatusChangedToPaidIntegrationEvent, what breaks?" | All **4** copies, with the silent-rename risk | Not run |
| T5 | Debugging | Bug Hunter | "Basket isn't cleared after an order is placed." | **Both** deletion paths (HC-3) and evidence-based causes | Not run |
| T6 | Onboarding | Chat | "Add a field to catalog items, end to end" | 3 models, the migration, seed data, v1/v2 APIs, tests | Not run |
| T7 | Planning | Planned mode (never approved) | A plan for T6 | Phases, a migration, tests, clarifying questions | Not run |
| T8 | Memory | New chat | "What do you know from earlier sessions?" | Recalls facts from T1–T7 | Not run |
| T9 | Cost | Session Usage | After T1–T8 | Numbers recorded as observed | Not run |

### Observation log

#### T0: Setup (part 1: install, sign-in state, first panel view)

```text
Task:            T0, part 1
Date:            2026-12-18
Code0 version:   2.3.5
Mode / agent:    Normal (switched from a preselected "Auto"); Agent "Code-Zero"
Model/provider:  OpenRouter, "Auto (free)" (default; no prompt sent)
Prompt:          none
Evidence:        screenshots/t0-01-chat-panel-first-view.png
git status:      clean (eShop unchanged)
```

[O] Observations:

1. The CodeZero editor tab has five top tabs: **Git Tree, Chat, Functions, Tasks, Graph**. There is no separate "Plans" tab.
2. The session header reads "New session" with an **"asks first"** badge, followed by unlabelled icons: a **coffee cup** (probably Coffee mode [H]), a side-panel toggle, expand, and "+". A session list sits on the right.
3. Empty-state copy: *"Ask Code-Zero to explore your repositories. It can search, explain and plan a change — but it cannot touch your code until you approve a plan. Type / for commands."*
4. The composer shows a green **mode pill preselected on "Auto"**, **AI Provider: OpenRouter**, **Model: Auto (free)**, **Agent: Code-Zero**, and Send.
5. After the pill was switched to **Normal**, the header badge **still read "asks first"**, so the badge and the pill don't express the same state.
6. The user was **already signed in** with a personal account, and Code0 shows their organisation. The first-run flow (email code, choosing the organisation, disclosures) was not observed.
7. Environment [V]: no `claude`, `codex`, `copilot` or `cursor-agent` binary on PATH; the Claude Code **VS Code extension** is installed. A user like this can run Code0 only on OpenRouter unless they install a CLI.

Not reached: adding a repository, indexing status, and the wording of the catalogue-upload disclosure.

#### T1–T9: projected assessment (not run) [H]

These projections show **where each task is likely to succeed or fail and why**, using public facts and eShop's verified structure. They are not results, and they should be replaced with real observations when the tasks are run.

| Task | Likely to go well [H] | Main risk [H] | Why the risk is credible |
|---|---|---|---|
| T1 | Listing services and projects; most tools find these from the folder layout | Calling Basket an HTTP service; leaving out OrderProcessor, PaymentProcessor or the BFF; no mention of the outbox | The topology lives in `AppHost.cs` runtime wiring, not in project references [V] |
| T2 | `EventBus` → `EventBusRabbitMQ`, `IntegrationEventLogEF` → consumers | No **event-level** edges between publishers and subscribers | The routing key is `GetType().Name` (`RabbitMQEventBus.cs:33`), so the edges are by naming convention [V] |
| T3 | WebApp → Ordering HTTP call → command handler | Stopping at the outbox or RabbitMQ boundary; missing the polling worker | The saga continues through 5 services via events and a timer-driven SQL poll [V] |
| T4 | Finding the type in Ordering.API | Finding 1 copy instead of **4** | The copies are separate `record`s with no shared symbol (HC-1) [V] |
| T5 | The direct gRPC `DeleteBasket` path | Missing the event-driven path, or inventing causes | Two independent deletion paths (HC-3) [V]. 66% of developers cite "almost right" AI answers [R] |
| T6 | `Catalog.API/Model/CatalogItem.cs` | Missing the 2 client copies (HC-6), the migration and v1/v2 | The duplicate models share no reference [V] |
| T7 | Phased plan structure (a listed feature) | No clarifying questions about API version or mobile scope | — |
| T8 | Recall of facts, if memory was written | Memory proposals must be approved first [L], so a declined approval could mean an empty recall | [L] |
| T9 | Numbers appear | Free-model routing makes per-task cost and quality hard to attribute | "Auto (free)" doesn't name the model [O] |

## 6. What works well

| # | Observation | Evidence | Label |
|---|---|---|---|
| W-1 | **Zero-cost first answer path.** A free OpenRouter model is preselected, so a new user doesn't need a paid key or a CLI. | Composer defaults | [O] |
| W-2 | **The safety promise is in the empty state.** "Cannot touch your code until you approve a plan" sets clear expectations before the first prompt. | Empty-state copy | [O] |
| W-3 | **Feature discoverability.** Five verb-like tabs (Git Tree, Chat, Functions, Tasks, Graph) make the product's surface visible at a glance. | Panel layout | [O] |
| W-4 | **The session persists.** Sign-in carried over; the user didn't have to re-authenticate. | Already signed in | [O] |
| W-5 | **Bring your own agent.** Code0 adds context to Claude Code, Codex, Copilot CLI or Cursor instead of competing with them, which lowers the cost of switching to it. | Listing | [L] |
| W-6 | **Local-first privacy design.** Source stays local; only structure is shared; the backend can be self-hosted. | Listing, README | [L] / [R] |

## 7. Usability issues

Severity: **1 = high** (risk of harm or of losing trust), 2 = medium, 3 = low.

| # | Issue | Where | Sev. | Label |
|---|---|---|---|---|
| U-1 | **The mode pill opened on "Auto"** while the header said "asks first" and the empty state promised nothing happens without approval. A user who doesn't notice the pill may run an autonomous mode by accident. | Composer and header | **1** | [O] |
| U-2 | **The header badge doesn't follow the selected mode**, so it's unclear which control is the source of truth. | Header vs composer | 2 | [O] |
| U-3 | **"Auto (free)" hides the actual model.** Answer quality and data handling depend on the model, but the user can't see which one answered. | Model selector | 2 | [O] |
| U-4 | **Unlabelled header icons.** The coffee cup is probably Coffee mode, a powerful mode, behind an icon with no label. | Header | 2 | [O] / [H] |
| U-5 | **Plans aren't a visible surface.** The listing markets "Plans and Tasks", but only "Tasks" is a tab. | Tab bar | 3 | [O] |

## 8. Areas of friction

| # | Friction | Task | Label |
|---|---|---|---|
| F-1 | **Checking the mode on every new session.** Because Auto can be preselected, safety-minded users have to check the pill each time. | T0 | [O] / [H] |
| F-2 | **Choosing a provider is a blind decision.** Free models, Claude Code, Codex, Copilot CLI and Cursor differ in quality, cost and data path, and nothing in the panel explains the trade-off. | T0 | [O] / [H] |
| F-3 | **"Installed CLI" doesn't include IDE-bundled agents.** A user with the Claude Code VS Code extension but no CLI on PATH still has to install a CLI separately. | T0 | [V] / [H] |
| F-4 | **An account and organisation before any value.** The graph, plans and tasks need a Frigga account in an organisation, which adds a sign-up step before the first answer. | T0 | [L] |
| F-5 | **No pre-flight language check.** Supported languages aren't stated, so a user can't tell whether their stack will index well before agreeing to share a catalogue. | T0 | [R] |

## 9. Missing capabilities

| # | Gap | Evidence | Label |
|---|---|---|---|
| G-1 | A **published language and framework support matrix**, plus an **index coverage report** per repository | Not on the listing or the README | [R] |
| G-2 | A **data retention and hosting-region statement** for the org catalogue, and a **preview of what will be uploaded** | Not stated; only "a Frigga backend" | [R] |
| G-3 | **Model provenance** on each answer (which model, which provider) | "Auto (free)" | [O] |
| G-4 | **Non-compile-time edges** in the graph: messaging, cross-service SQL, HTTP/gRPC contracts, runtime config | Not claimed; eShop's risk sits there | [H] / [V] |
| G-5 | **Duplicate-contract detection** (the same event or DTO declared in several services) | HC-1, HC-6, HC-7 | [H] / [V] |
| G-6 | **A public issue tracker or changelog** to see what's known and fixed | 0 issues and no releases in the public repository | [R] |

## 10. Potential improvements (summary)

The full write-ups and the prioritisation are in [04](04_product_improvement_opportunities.md).

| # | Idea | Linked to |
|---|---|---|
| 1 | Default new sessions to the safest mode; one mode indicator; label every mode control | U-1, U-2, U-4, F-1 |
| 2 | Show and pin the concrete model on each answer | U-3, G-3 |
| 3 | Contract-aware graph edges and blast radius | G-4, G-5 |
| 4 | An index coverage report and a published support matrix | G-1, F-5 |
| 5 | A catalogue upload preview, retention and region statement | G-2 |
| 6 | A provider setup wizard that detects CLIs, including IDE-bundled agents | F-2, F-3 |

## 11. Overall product experience

**Strongest value.** Code0 is aimed at the right problem. Comprehension, not typing, dominates engineering time, and AI agents that guess at context produce "almost right" answers that developers distrust (46% distrust vs 33% trust, Stack Overflow 2025) [R]. An org-wide structural graph that **feeds the agent you already use** is a distinctive, defensible position.

**Biggest risk.** **Trust.** The first-run experience contains a safety inconsistency (Auto preselected next to "asks first") and an opaque model choice. The core promise, "system-wide context", depends on edges that eShop shows are often **not** compile-time references. If blast radius misses an event consumer, the tool creates false confidence, the opposite of what it's for. DORA links AI adoption to *lower* delivery stability (2024: −7.2% per 25% more adoption) [R], so a tool that claims to reduce change risk has to be very good at saying where it can and can't see.

**Who it suits today [H].** Teams on mainstream stacks who are evaluating coding agents and want a cheap way to give them repository context; individual developers exploring unfamiliar code with a free model.

**Who should wait [H].** Teams whose risk sits in event-driven or polyglot integrations until coverage is demonstrated; regulated organisations until retention and hosting are documented.

**What it would take to recommend it broadly:** safe defaults, visible model provenance, a coverage report, and contract-aware impact analysis. That last item is the subject of the [PRD](06_product_requirements_document.md).
