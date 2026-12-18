# FP-3: Repo Tour, guided onboarding generated from the graph

> **One-liner:** when a repository finishes indexing, Code0 offers a **guided tour** built from its own graph: an architecture map, the 3–5 most important flows, a glossary, "where do I change X?" recipes, and a coverage report saying what the tour may be missing.
>
> Status: proposal · Opportunities: OP-09, OP-06

## 1. Problem

Open-ended chat assumes newcomers know what to ask. Most don't.

- **Evidence [R]:**
  - New-hire ramp-up "can span up to several weeks or months" (Rastogi et al., Microsoft, 2015).
  - "Finding information (services, docs, APIs)" is the top developer friction (Atlassian 2025).
  - 30% say knowledge silos hurt them 10+ times a week (Stack Overflow 2024).
- **Evidence [V], eShop:** a newcomer asked to "add a field to catalog items" has to discover 3 model copies, an EF migration, seed data, two API versions, two UIs and functional tests. They can't ask about what they don't know exists.
- **Evidence [O]:** Code0's empty state invites questions ("Ask Code-Zero to explore your repositories") but offers no starting path.

## 2. Users and jobs to be done

| User | Job |
|---|---|
| A new team member (week 1) | "Give me a mental model of this system in an hour, not a month." |
| An engineer borrowed from another team | "I need to change one thing in a repo I've never seen." |
| A tech lead | "I'm tired of giving the same architecture walkthrough." |

## 3. Proposed solution

1. **Auto-generated tour**, with each step linked to real files and graph nodes:
   1. System map: services, stores, messaging.
   2. Key flows, chosen by graph centrality and entry points, such as eShop's "place order".
   3. Glossary of domain terms taken from type names.
   4. "Where to change X" recipes for common changes.
   5. Hidden couplings worth knowing, taken from FP-1 edges where available.
2. **Checkpoints.** Short self-check questions ("Which service removes stock after payment?") with the answer linked to code.
3. **Lead annotations.** A tech lead can pin notes, reorder steps and mark a step "important". The tour becomes shared, living onboarding material.
4. **Coverage report** before step 1: what was indexed and what wasn't (OP-06).

## 4. Scope

| MVP | Later |
|---|---|
| A tour for one repository: map, 3 flows, glossary, coverage | Org-level tours across repositories; role-specific tours (front end, SRE) |
| Read-only, generated on demand | Lead annotations; progress tracking; refresh when the architecture changes |

## 5. Success metrics [H targets]

- At least 50% of newly indexed repositories have their tour opened within 7 days.
- At least 40% of people who start a tour finish it.
- Self-reported time to first meaningful pull request improves compared with each team's baseline (survey at day 30).

## 6. Risks

| Risk | Mitigation |
|---|---|
| A generated tour states wrong architecture confidently | Use FP-2 evidence badges on every step; let the lead review it |
| Tours go out of date | Regenerate on significant graph changes and flag changed steps |
| Not differentiated (generic "explain repo" prompts exist) | Ground the tour in the org graph and FP-1 contract edges, which chat-only tools lack |

## 7. Effort [H]

About 6 person-weeks for the MVP. The value grows a lot once FP-1 edges exist.
