# Code0 Product Exploration

A product exploration of **Code0**, listed on the VS Code Marketplace as "CodeZero AI IDE" by Frigga Labs ([listing](https://marketplace.visualstudio.com/items?itemName=frigga.code0)). It asks how well Code0 helps developers and coding agents **understand an unfamiliar codebase before changing it**, which developer problems it addresses, and where it could improve.

| | |
|---|---|
| **Product studied** | Code0 VS Code extension, version **2.3.5** |
| **Test codebase** | [dotnet/eShop](https://github.com/dotnet/eShop) at commit `f75cb1d` (2026-11-30): 19 projects; HTTP, gRPC and RabbitMQ; a database per service |
| **Date** | 2026-12-18 |

## Deliverables

| Deliverable | Where |
|---|---|
| Product experience report | [01_product_experience_report.md](01_product_experience_report.md) |
| Supporting analysis of the test repository | [02_repository_analysis.md](02_repository_analysis.md) |
| Developer problem research (dated sources) | [03_developer_problem_research.md](03_developer_problem_research.md) |
| **12** product improvement opportunities, with a prioritisation matrix | [04_product_improvement_opportunities.md](04_product_improvement_opportunities.md) |
| **3** feature proposal documents | [05_feature_proposals/](05_feature_proposals/README.md): [FP-1 Impact Lens](05_feature_proposals/01_impact_lens_contract_aware_impact.md) · [FP-2 Evidence Ledger](05_feature_proposals/02_evidence_ledger.md) · [FP-3 Repo Tour](05_feature_proposals/03_repo_tour_guided_onboarding.md) |
| One complete PRD, with user flows and wireframes | [06_product_requirements_document.md](06_product_requirements_document.md) and [diagrams/](diagrams/): [user journey](diagrams/user_journey.mmd), [feature workflow](diagrams/feature_workflow.mmd), [system architecture](diagrams/system_architecture.mmd), [wireframes](diagrams/wireframes.md) |
| Code0 usage reflection with 5 examples | [07_code0_usage_reflection.md](07_code0_usage_reflection.md) |

## Key findings

1. **Code0 targets the right problem.** Developers spend about 58% of their time understanding code (IEEE TSE, 2018), and "finding information" is the top developer friction (Atlassian, 2025). Code0's org-wide structural graph, feeding the coding agent you already use, is a distinctive position.
2. **First-run trust gaps were observed.** The mode selector came up preselected on **Auto** while the header said "asks first", and the default model, "Auto (free)", doesn't say which model answers. Both are cheap to fix (OP-01, OP-02).
3. **The core risk is invisible coupling.** In eShop, the riskiest dependencies aren't compile-time references. For example, an integration event is declared in **4 separate copies** and routed by class name, so a rename compiles but silently breaks 3 services. A blast radius that misses these gives false confidence.
4. **Recommended bet: Impact Lens** (the PRD). Contract-aware edges cover messaging, SQL tables, HTTP routes, linked source and duplicate contracts. Each consumer comes with evidence and a confidence level, the coverage is always disclosed, and the report can be handed to the agent in one step. It's paired with quick trust fixes, and with an Evidence Ledger as a companion.

## Method and limits

| Phase | Work | Status |
|---|---|---|
| 1 | Workspace inspection; a private company repository was rejected for privacy | Done |
| 2 | Static analysis of eShop, with 9 verified hidden couplings | Done ([02](02_repository_analysis.md)) |
| 3 | Hands-on Code0 evaluation | **Partial:** setup and first-run UI observed; tasks T1–T9 designed with reference answers but **not run** |
| 4 | Developer problem research | Done: 16 dated sources |
| 5–7 | Opportunities, proposals, PRD and diagrams | Done |

**Limits.** Only the setup and first-run experience were observed in Code0. Statements about Code0's behaviour on T1–T9 are **projections [H]**, and examples 2–5 in [07](07_code0_usage_reflection.md) are **illustrative [I]**. Code0's internal architecture isn't public, so every proposed design is labelled as an assumption. The Mermaid diagrams were written for GitHub's renderer but were not test-rendered.

## Evidence labels

| Label | Meaning | Source |
|---|---|---|
| **[L]** Listing claim | Stated by the vendor; not tested | Code0 Marketplace page and `frigga-cloud/code-zero` README, read 2026-12-18 |
| **[O]** Observed | Seen while using Code0 hands-on | The explorer's own Code0 session |
| **[V]** Verified | Confirmed by reading the source code | eShop at `f75cb1d`, file and line cited |
| **[R]** Research | Supported by an external, dated source | Surveys, papers, engineering publications ([03](03_developer_problem_research.md#sources)) |
| **[H]** Hypothesis | An assumption, projection or target not yet confirmed | Marked for validation |
| **[I]** Illustrative | A constructed usage scenario, not an observation | [07](07_code0_usage_reflection.md) examples 2–5 |

## Repository layout

```text
.
├── README.md
├── 01_product_experience_report.md
├── 02_repository_analysis.md
├── 03_developer_problem_research.md
├── 04_product_improvement_opportunities.md
├── 05_feature_proposals/
│   ├── README.md                                 comparison and PRD selection
│   ├── 01_impact_lens_contract_aware_impact.md
│   ├── 02_evidence_ledger.md
│   └── 03_repo_tour_guided_onboarding.md
├── 06_product_requirements_document.md
├── 07_code0_usage_reflection.md
├── diagrams/
│   ├── user_journey.mmd
│   ├── feature_workflow.mmd
│   ├── system_architecture.mmd
│   └── wireframes.md
└── screenshots/
    └── t0-01-chat-panel-first-view.png
```

## Open questions for the Code0 team

| Question | Why it matters |
|---|---|
| Which languages and frameworks are supported, and how deeply? | Not stated publicly; it decides the PRD's MVP stack |
| Where is the org catalogue hosted, and how long is it kept? | Not stated; needed for enterprise adoption (OP-07) |
| What does pricing look like beyond "Free"? | Needed for the business case behind Impact Lens |
| Does blast radius include messaging, SQL or route edges today? | If it partly does, the PRD's scope shrinks |
