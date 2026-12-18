# 03: Developer Problem Research

> **Purpose:** to establish, with dated external evidence, which developer problems Code0 addresses, how big they are, and where gaps remain. Every statistic is labelled [R] and was checked against its primary source on **2026-12-18**. eShop examples are [V] (see [02](02_repository_analysis.md)). Code0 claims are [L]. Inferences are [H].

## Summary

| # | Problem | Strength of evidence | Code0's claimed answer [L] | Gap left open [H] |
|---|---|---|---|---|
| P1 | Understanding code takes most of a developer's time | Strong (a field study of 3,148 hours) | A structural graph, chat, tracing | Whether answers are *verifiably* right |
| P2 | Information is hard to find and knowledge is siloed | Strong (large industry surveys, 2024–2025) | An org-wide index, including repositories that aren't cloned | Coverage beyond compile-time links |
| P3 | New engineers take weeks to months to ramp up | Moderate | Chat, graph, Functions | No guided path; the user has to know what to ask |
| P4 | Changes break things across service boundaries | Strong (Google SRE; interview study) | Blast radius | Messaging, data and contract edges |
| P5 | Developers don't trust AI output | Strong (Stack Overflow 2025, DORA 2024/25) | Local tools, plans needing approval | No evidence ledger; opaque model routing |
| P6 | AI's productivity gain is often perceived, not real | Moderate (one RCT plus a weaker follow-up) | Planning before acting | No measurement of time saved |
| P7 | Coding agents lack repository-level context | Strong (SWE-bench, RepoCoder) | "Hands your coding agent the context" | Whether the context includes cross-service contracts |

## P1. Understanding code dominates developer time

**Evidence [R]**
- Professional developers "spend ~58% of their time on program comprehension activities". Junior developers spend more than seniors. The study tracked 78 professionals across 7 projects and 3,148 working hours. *Xia, Bao, Lo, Xing, Hassan, Li, "Measuring Program Comprehension: A Large-Scale Field Study with Professionals", IEEE TSE 44(10), Oct 2018.*

**How it shows in eShop [V]:** understanding "what happens when an order is placed" means following HTTP → MediatR → the outbox → RabbitMQ → 5 services → a timer-driven SQL poll ([02 §7.1](02_repository_analysis.md#71-placing-an-order-the-core-saga)). No single file or call hierarchy shows it.

**Implication [H]:** a tool that shortens comprehension competes for the largest block of engineering time. The value depends on whether the user can *trust* the explanation without re-checking it by hand (see P5).

## P2. Information is hard to find, and knowledge is siloed

**Evidence [R]**
- **Atlassian State of DevEx 2025** (3,500 developers and managers, 6 countries; published 9 Jul 2025): 50% lose **10+ hours a week**, and 90% lose 6+, to organisational inefficiencies. The top friction is **"finding information (services, docs, APIs)"**, ahead of adapting to new technology and context switching.
- **Atlassian State of DevEx 2024** (with DX; more than 2,100 respondents): **69%** lose **8+ hours a week** to inefficiencies.
- **Stack Overflow Developer Survey 2024**, professional developers: about **64%** spend more than 30 minutes a day searching for answers. The page's table gives 37.9% for 30–60 min, 18.3% for 60–120 min and 7.6% for over 120 min; its headline says 61%. **30%** say knowledge silos hurt their productivity **ten or more times a week**, and **53%** agree that waiting on answers disrupts their workflow.

**How it shows in eShop [V]:** the most important facts aren't in any one place. Topology is in `AppHost.cs`, event contracts are copied into 4 services, the mobile routes are strings in `Extensions.cs`, and OrderProcessor reads Ordering's table through raw SQL.

**Implication [H]:** an org-wide index is the right shape of solution. The open question is whether it indexes the *implicit* knowledge (conventions, runtime wiring) that is exactly what people lose to silos.

## P3. Onboarding and ramp-up are slow

**Evidence [R]**
- At Microsoft, the "ramp-up journey of new hires can span up to several weeks or months", shaped by aids (mentors, docs) and impediments (codebase complexity, missing documentation). *Rastogi, Thummalapenta, Zimmermann, Nagappan, Czerwonka, "Ramp-up Journey of New Hires: Tug of War of Aids and Impediments", ESEM 2015.*
- Industry data (vendor; treat as indicative): time to the 10th pull request was **49 days** for daily AI users and **91 days** for non-users, across 6 enterprises. *DX (Laura Tacho), updated 10 Sep 2025.*

**How it shows in eShop [V]:** "add a field to catalog items" touches 3 model copies, an EF migration, seed data, two API versions, the web and mobile UIs, and functional tests ([02 App. A, T6](02_repository_analysis.md#appendix-a--verification-reference-for-code0-tasks)). A newcomer doesn't know what they don't know.

**Implication [H]:** open-ended chat assumes the newcomer can ask the right question. A **guided** path, such as an architecture tour, key flows and a "where to change X" map, would serve this group better (see [05, FP-3](05_feature_proposals/03_repo_tour_guided_onboarding.md)).

## P4. Changes break things across service boundaries

**Evidence [R]**
- "SRE has found that roughly **70% of outages are due to changes in a live system**." *Google, Site Reliability Engineering (O'Reilly, 2016), Introduction.*
- Interviews with 17 practitioners at 11 companies on microservice API evolution: "The challenges include **change impact analysis efforts**, ineffective communication of changes", along with tight organisational coupling and consumer lock-in. The authors recommend *automating* change impact analysis. *Lercher, Glock, Macho, Pinzger, "Microservice API Evolution in Practice", arXiv 2311.08175 (Nov 2023); J. Systems & Software, 2024.*
- Practitioners report that "finding an appropriate service granularity with low coupling and high cohesion" is challenging. *Bogner et al., ICSME 2019 (arXiv 1906.05013).*

**How it shows in eShop [V]:** renaming `OrderStatusChangedToPaidIntegrationEvent` in Ordering.API **compiles cleanly** but silently stops stock removal in Catalog, webhook dispatch and the UI status update. The routing key is the class name (HC-1). A schema change in `Ordering.Infrastructure` breaks OrderProcessor's raw SQL with no compile error (HC-2).

**Implication [H]:** this is where a code graph can show value that a compiler or IDE "find references" can't. It's also where a graph limited to compile-time references gives **false confidence**. This problem drives the PRD ([06](06_product_requirements_document.md)).

## P5. Developers don't trust AI output

**Evidence [R]**
- **Stack Overflow Developer Survey 2025, AI section:** 84% use or plan to use AI tools. **More developers distrust AI accuracy (46%) than trust it (33%)**; only 3.1% "highly trust" it. The top frustration is **"AI solutions that are almost right, but not quite" (66%)**, and 45.2% say debugging AI-generated code takes more time. (The page carries no publication date; the survey was released in 2025.)
- **DORA 2024** (Google, 23 Oct 2024): a 25% increase in AI adoption is associated with **−1.5% delivery throughput and −7.2% delivery stability**, alongside +7.5% documentation quality. 39% report little or no trust in AI-generated code.
- **DORA 2025, State of AI-assisted Software Development** (Google, 24 Sep 2025; nearly 5,000 respondents): 90% use AI at work; 30% report little or no trust in AI-generated code. AI "amplifies what's already there", and it still has a **negative relationship with delivery stability**.

**Implication [H]:** for a comprehension tool, trust is the product. Answers need **inspectable evidence** (file:line, graph edge, how it was found), **visible model provenance**, and honest **coverage limits**. These line up with the observed issues U-1 and U-3 in [01](01_product_experience_report.md#7-usability-issues) and with FP-2 in [05](05_feature_proposals/02_evidence_ledger.md).

## P6. AI productivity gains are often perceived rather than measured

**Evidence [R]**
- **METR RCT** (10 Jul 2025; 16 experienced open-source developers, 246 issues, mostly Cursor Pro with Claude 3.5/3.7 Sonnet): with AI, developers took **19% longer**, yet afterwards believed AI had sped them up by **20%**.
- **METR follow-up** (24 Feb 2026; 57 developers, 800+ tasks, late-2025 tools): the estimates moved towards a speed-up (returning developers about 18% faster, 95% CI −38% to +9%; new recruits about 4%). METR calls this "only very weak evidence" because of selection effects.

**Implication [H]:** buyers will ask for proof. Code0 already has Session Usage (tokens, prompts, time) [L]. Linking it to **outcomes**, such as impact reports viewed before merge or questions answered with evidence, would turn activity metrics into value metrics.

## P7. Coding agents lack repository-level context

**Evidence [R]**
- **SWE-bench** (Jimenez et al., ICLR 2024; arXiv 2310.06770): real GitHub issues need "coordinating changes across multiple functions, classes, and even files simultaneously". The best model at the time solved "a mere 1.96%".
- **RepoCoder** (Zhang et al., EMNLP 2023; arXiv 2303.12570): completion tools find it "difficult to utilize the useful information scattered in different files". Repository-level retrieval improved on the in-file baseline "by over 10% in all settings".

**Implication [H]:** model capability has risen a lot since 2023, but cross-file and cross-repository context is still the input that agents can't infer from one file. Code0 positions itself as that input layer [L]. The quality of the context, meaning *which* edges it includes, decides the quality of the agent's change.

## Problem → opportunity map

| Problem | Opportunities ([04](04_product_improvement_opportunities.md)) | Feature proposal ([05](05_feature_proposals/README.md)) |
|---|---|---|
| P1, P2 | OP-03, OP-04, OP-06 | FP-1, FP-3 |
| P3 | OP-06, OP-09 | FP-3 |
| P4 | OP-03, OP-04, OP-10, OP-11 | **FP-1 (PRD)** |
| P5 | OP-01, OP-02, OP-05, OP-07 | FP-2 |
| P6 | OP-05, OP-12 | FP-2 |
| P7 | OP-03, OP-05 | FP-1, FP-2 |

## Sources

All accessed 2026-12-18.

| # | Source | Date | URL |
|---|---|---|---|
| 1 | Xia et al., *Measuring Program Comprehension*, IEEE TSE 44(10) | Oct 2018 | https://xin-xia.github.io/publication/TSE17.pdf |
| 2 | Stack Overflow Developer Survey 2025, AI | 2025 | https://survey.stackoverflow.co/2025/ai |
| 3 | Stack Overflow Developer Survey 2024, Professional Developers | 2024 | https://survey.stackoverflow.co/2024/professional-developers |
| 4 | METR, *Measuring the Impact of Early-2025 AI on Experienced OS Developer Productivity* | 10 Jul 2025 | https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ |
| 5 | METR, uplift update | 24 Feb 2026 | https://metr.org/blog/2026-02-24-uplift-update/ |
| 6 | Google Cloud, *Announcing the 2024 DORA report* | 23 Oct 2024 | https://cloud.google.com/blog/products/devops-sre/announcing-the-2024-dora-report |
| 7 | Google Cloud, *Announcing the 2025 DORA report* | 24 Sep 2025 | https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report |
| 8 | Atlassian, *State of Developer Experience 2025* | 9 Jul 2025 | https://www.atlassian.com/blog/developer/developer-experience-report-2025 |
| 9 | Atlassian, *State of Developer Experience 2024* | 2024 (page dated 14 Jan 2025) | https://www.atlassian.com/blog/developer/developer-experience-report-2024 |
| 10 | Rastogi et al., *Ramp-up Journey of New Hires*, ESEM | 2015 | https://thomas-zimmermann.com/publications/files/rastogi-esem-2015.pdf |
| 11 | DX, *AI cuts developer onboarding time in half* (vendor data) | 10 Sep 2025 | https://getdx.com/blog/ai-cuts-developer-onboarding-time-in-half/ |
| 12 | Google, *Site Reliability Engineering*, Introduction | 2016 | https://sre.google/sre-book/introduction/ |
| 13 | Jimenez et al., *SWE-bench*, ICLR 2024 | Oct 2023 | https://arxiv.org/abs/2310.06770 |
| 14 | Zhang et al., *RepoCoder*, EMNLP 2023 | Mar 2023 | https://arxiv.org/abs/2303.12570 |
| 15 | Lercher et al., *Microservice API Evolution in Practice* | Nov 2023 | https://arxiv.org/abs/2311.08175 |
| 16 | Bogner et al., *Microservices in Industry*, ICSME 2019 | Jun 2019 | https://arxiv.org/abs/1906.05013 |
| 17 | Code0 Marketplace listing and `frigga-cloud/code-zero` README | 2026-12-18 | https://marketplace.visualstudio.com/items?itemName=frigga.code0 · https://github.com/frigga-cloud/code-zero |

**Caveats:** the Stack Overflow pages don't state their publication dates. The 2024 headline (61%) and its table (63.8%) disagree, so this document quotes the table. DX's onboarding figure is vendor data. No authoritative academic figure gives average ramp-up time in months.
