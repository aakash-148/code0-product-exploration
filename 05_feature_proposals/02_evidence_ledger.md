# FP-2: Evidence Ledger, verifiable answers with provenance

> **One-liner:** every Code0 answer comes with a ledger showing what each claim rests on (file:line, graph edge, tool call), whether it was **checked deterministically** or **inferred by the model**, which **model** produced it, and what Code0 **couldn't see**.
>
> Status: proposal · Opportunities: OP-05, OP-02, OP-12

## 1. Problem

Developers don't trust AI answers, and a comprehension tool is only useful if its answers can be relied on.

- **Evidence [R]:**
  - Stack Overflow 2025: 46% distrust AI accuracy and 33% trust it; 66% cite "almost right, but not quite" answers; 45.2% say debugging AI output takes longer.
  - DORA 2025: 30% report little or no trust in AI-generated code.
- **Evidence [O]:** Code0 defaults to "Auto (free)" and doesn't show which model answered (U-3).
- **Evidence [V]:** in eShop, a plausible but incomplete answer, such as "the basket is deleted by the Basket service", is *almost right*. It misses the second, direct gRPC path (HC-3). Without evidence, the user can't tell.

## 2. Users and jobs to be done

| User | Job |
|---|---|
| Developer exploring code | "Can I act on this answer without re-checking everything by hand?" |
| Reviewer reading a shared plan | "Why does the plan say these files? Show me." |
| Engineering manager or buyer | "Is this tool right often enough to roll out?" |

## 3. Proposed solution

1. **Claim-level citations.** Answers are split into claims, and each claim links to its evidence: a file range, a graph edge or a tool call.
2. **Verification status.** A deterministic re-check against the index gives each claim a badge:
   - ✅ **verified**: the symbol, reference or edge exists
   - ◐ **partly verified**
   - ○ **model inference**: no deterministic check was possible
3. **Coverage gaps.** A footer such as "Not searched: 2 repositories not indexed; SQL strings not analysed in `OrderProcessor`".
4. **Provenance.** The model, provider, mode and agent, plus the index snapshot (commit) the answer used.
5. **Re-verify.** After the code changes, one click re-runs the checks and marks claims that are now out of date.
6. **Ledger metrics** in Session Usage: share of claims verified, share of answers with gaps (OP-12).

## 4. Scope

| MVP | Later |
|---|---|
| Citations, a verified or inferred badge, and model provenance for chat answers | Ledgers for plans and agent outputs; staleness after new commits |
| Coverage footer for repositories and extractors that weren't searched | Team quality dashboard; exporting the ledger with a PR |

## 5. Success metrics [H targets]

- At least 80% of factual claims carry evidence.
- At least 60% of claims are deterministically verified.
- Users click through to the evidence on at least 25% of answers. This shows the evidence is used, not decorative.
- Thumbs-down rate for "wrong answer" falls by at least 30% compared with control.

## 6. Risks

| Risk | Mitigation |
|---|---|
| Splitting answers into claims is imperfect | Start with structural claims (symbol X exists, A calls B, file F handles route R), which are easiest to check |
| Visual clutter | Collapse the ledger by default and show a one-line summary ("9/11 claims verified · 1 gap") |
| Extra latency | Verify asynchronously after streaming; badges appear when ready |

## 7. Effort [H]

About 6–8 person-weeks for the MVP. It builds on tools the listing already names (symbol find, references, file read) [L].
