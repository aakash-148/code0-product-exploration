# 05: Feature Proposals

There are three independent proposals. Each one stands alone and traces back to the opportunities in [04](../04_product_improvement_opportunities.md) and the problems in [03](../03_developer_problem_research.md).

| # | Proposal | One-liner | Primary problem | Opportunities |
|---|---|---|---|---|
| FP-1 | [Impact Lens: contract-aware change impact](01_impact_lens_contract_aware_impact.md) | Every consumer of a type, table, route or event, including the ones the compiler can't see, with evidence | P4 change risk, P7 agent context | OP-03, OP-04 |
| FP-2 | [Evidence Ledger: verifiable answers with provenance](02_evidence_ledger.md) | Each claim cited, checked or marked as inferred, plus the model used and the coverage gaps | P5 trust, P6 proof of value | OP-05, OP-02, OP-12 |
| FP-3 | [Repo Tour: guided onboarding from the graph](03_repo_tour_guided_onboarding.md) | A generated, navigable architecture tour with checkpoints | P3 onboarding, P2 finding information | OP-09, OP-06 |

## Selection for the PRD

The criteria are weighted. Scores run from 1 to 5 and are product judgements [H].

| Criterion (weight) | FP-1 Impact Lens | FP-2 Evidence Ledger | FP-3 Repo Tour |
|---|---|---|---|
| Severity of the problem (25%) | 5: outages and silent breaks | 4: trust blocks adoption | 3: slow, but not a cause of incidents |
| Differentiation (25%) | 5: needs an org graph; IDEs and compilers can't do it | 3: others can add citations | 3: "explain this repo" is common |
| Strength of evidence (15%) | 5: SRE and research [R], plus 9 verified eShop couplings [V] | 5: Stack Overflow and DORA [R] | 4: research [R] |
| Fit with Code0's promise (20%) | 5: "system-wide context", "blast radius" [L] | 4 | 4 |
| Feasibility (15%) | 2: the most effort | 4 | 4 |
| **Weighted score** | **4.55** | **3.90** | **3.50** |

**FP-1 is selected for the full PRD ([06](../06_product_requirements_document.md)).** It addresses the highest-cost problem, makes Code0's main claim true for event-driven systems, and is the hardest to copy. FP-2 is the recommended **companion**: Impact Lens reports use FP-2's evidence and confidence pattern. FP-3 is more valuable once FP-1 edges exist.
