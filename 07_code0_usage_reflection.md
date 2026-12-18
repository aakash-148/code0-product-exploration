# 07: Code0 Usage Reflection

Five practical examples of using Code0 on an unfamiliar codebase (eShop).

> **Read this first.** Example 1 is **observed [O]** in Code0 2.3.5 on 2026-12-18. Examples 2–5 are **illustrative scenarios [I]**: realistic workflows that show *how* Code0's listed features [L] are meant to be used on eShop, what a correct result must contain (verified in [02](02_repository_analysis.md) [V]), and what to watch out for [H]. **They don't report Code0 outputs.** Where an example says what Code0 "should" or "might" do, that's a projection.

---

## Example 1: First run: a safe setup before the first question [O]

**Situation.** I opened eShop in VS Code with Code0 installed and signed in, and opened the CodeZero panel to start exploring.

**What happened [O]**
- The panel was clear: five tabs (Git Tree, Chat, Functions, Tasks, Graph) and a reassuring promise: *"It can search, explain and plan a change — but it cannot touch your code until you approve a plan."*
- The composer's mode pill was **preselected on "Auto"**, while the header badge said **"asks first"**.
- I switched to **Normal**, and the badge didn't change.
- The model was **"Auto (free)"** through OpenRouter. It worked without setup, but it didn't name the model that would answer.
- My machine had no agent CLI on PATH, only the Claude Code VS Code extension, so OpenRouter was the only option ready to use.

**Reflection**
- **Check the mode pill every time you start a session.** The safety promise in the empty state depends on the mode, and the default didn't match it.
- **Choose a specific model for any evaluation.** With "Auto (free)", two answers might come from different models, so you can't tell whether a bad answer is Code0's fault or the model's.
- This experience produced the opportunities **OP-01** (safe defaults), **OP-02** (model provenance) and **OP-08** (provider wizard) in [04](04_product_improvement_opportunities.md).

---

## Example 2: Building a mental model of a 19-project system [I]

**Situation.** I'm new to eShop and need an architecture picture before my first change.

**How to use Code0**
1. **Chat (Normal mode):**

   > "Give me an architecture overview: services, what each owns, and how they communicate. Cite the file that proves each claim."

2. **Graph tab:** open the repository graph and check the overview against it. Does every service in the answer appear as a node? Are there nodes the answer left out?
3. Follow up on whatever is missing, for example:

   > "What does OrderProcessor do, and which file starts it?"

**What a correct answer must contain [V]**
- 7 back-end services plus WebApp.
- Basket over **gRPC**, not HTTP.
- PostgreSQL per service, Redis and RabbitMQ.
- The Aspire AppHost as the topology source.
- The YARP mobile BFF.
- The transactional outbox.

**Watch-outs [H]:** overviews tend to leave out background workers (OrderProcessor) and infrastructure-defined components (the BFF exists only in `AppHost/Extensions.cs`). Asking for **citations** turns a fluent summary into something you can check.

**Reflection.** Use chat for the *narrative* and the graph for *completeness*. They fail in different ways, so comparing them is the fastest way to find gaps.

---

## Example 3: "If I rename this event, what breaks?" [I]

**Situation.** I want to rename `OrderStatusChangedToPaidIntegrationEvent` in Ordering.API.

**How to use Code0**
1. **Graph → blast radius** on the event type.
2. **Chat**, asking **by name, across repositories**, not by symbol:

   > "Find every type, handler and subscription named OrderStatusChangedToPaidIntegrationEvent in all indexed repositories, and explain how the event is routed."

**What a correct answer must contain [V]**
- **Four** separate declarations: Ordering.API, Catalog.API, Webhooks.API and WebApp.
- Three subscriptions:
  - `Catalog.API/Extensions/Extensions.cs:33`
  - `Webhooks.API/Extensions/Extensions.cs:23`
  - `WebApp/Extensions/Extensions.cs:46`
- The fact that the RabbitMQ routing key is the **class name** (`RabbitMQEventBus.cs:33`), so a rename compiles but silently stops the stock removal, the webhooks and the UI status update.
- The copies differ: WebApp reads `OrderStatus` as a `string`; it works because the publisher's enum uses `JsonStringEnumConverter`.

**Watch-outs [H]:** a blast radius built on symbol references will see **one** declaration, because the four copies share no symbol. A text search finds them all, but only if you ask for it.

**Reflection.** This is the most important finding of the exploration. In event-driven systems, *the dangerous edges aren't references*. That's the basis for **Impact Lens**, the feature in the [PRD](06_product_requirements_document.md).

---

## Example 4: Debugging "the basket isn't cleared after checkout" [I]

**Situation.** A tester reports that after placing an order, the basket still shows the items.

**How to use Code0**
1. **Bug Hunter agent** (Normal mode). Ask about **paths** before **causes**:

   > "List every code path that deletes a user's basket after an order is placed, with file and line."

2. Then:

   > "For each path, what could stop it from running? Only include causes you can point to in code."

3. Decline any fix it offers; I only want a diagnosis.

**What a correct answer must contain [V]**
- **Two** paths:
  - (a) WebApp calls gRPC `DeleteBasket` directly after `CreateOrder` (`BasketState.cs:103-104`). If `CreateOrder` throws, the delete never runs.
  - (b) Ordering's outbox publishes `OrderStartedIntegrationEvent`, which the Basket.API handler receives and acts on through `RedisBasketRepository.DeleteBasketAsync`.
- Candidate causes with evidence:
  - RabbitMQ is down, or the outbox entry is marked failed.
  - A duplicate `x-requestid` short-circuits the command.
  - The order's `UserId` (from the request body) doesn't match the token identity used as the Redis key.

**Watch-outs [H]:** agents tend to stop at the first path they find, and to suggest generic causes such as cache expiry with no evidence. 66% of developers name "almost right" AI answers as their top frustration (Stack Overflow 2025) [R].

**Reflection.** Splitting the prompt into "paths first, causes second" makes the agent cover everything before it starts guessing. Asking for "evidence only" cuts out invented causes. This is the pattern behind **FP-2, Evidence Ledger**.

---

## Example 5: Planning a cross-cutting change without letting the agent edit [I]

**Situation.** Product wants a new `Rating` field on catalog items, shown on web and mobile.

**How to use Code0**
1. Switch to **Planned mode**:

   > "Plan adding a Rating field to catalog items end to end. Ask me clarifying questions first."

2. Read the plan as a **checklist**, and **decline approval**. Plans and tasks are shared with the organisation [L], so don't create them carelessly in a shared org.

**What a good plan must contain [V]**
1. `Catalog.API/Model/CatalogItem.cs` and `CatalogItemEntityTypeConfiguration.cs`.
2. A new EF migration.
3. Seed data: `Setup/catalog.json` and `CatalogContextSeed.cs`.
4. The `CatalogApi.cs` create and update handlers, with a decision on **v1, v2 or both**.
5. `WebAppComponents/Catalog/CatalogItem.cs` and the UI.
6. `ClientApp/Models/Catalog/CatalogItem.cs` if mobile is in scope.
7. Catalog functional tests.

Good clarifying questions: which API versions? Is mobile in scope? Is the field nullable for existing rows?

**Watch-outs [H]:** plans often leave out the migration and the **duplicate client models** (HC-6), because nothing links them to the server model.

**Reflection.** Planned mode is most valuable when you use it as a **scoping tool**, not an execution tool. Comparing the plan against what you know about hidden copies is a fast review. If the plan misses them, the code would have too.

---

## What these examples add up to

| When to use Code0 | When plain tools are enough |
|---|---|
| Cross-service questions ("who consumes…", "trace from UI to payment") | Questions inside one file or class: use Go to Definition |
| Unfamiliar repositories, especially ones you haven't cloned | A codebase you already know well |
| Scoping a change before an agent edits (Planned mode) | Mechanical refactors with compiler support |
| Giving a coding agent context it can't infer | Throwaway scripts |

**Practices I'd recommend to a teammate**
1. Check the mode pill on every new session. Use Normal or Planned until you trust the setup.
2. Pin a specific model, and write it down when you share an answer.
3. Always ask for **file:line citations**, and check one or two of them.
4. Ask about contracts **by name across repositories**, not just by symbol.
5. Ask for **paths before causes** when debugging.
6. Treat "no impact found" as "none found in what was indexed", and check the coverage.
