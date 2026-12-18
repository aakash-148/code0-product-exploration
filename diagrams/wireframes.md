# Wireframes: Impact Lens

These are low-fidelity wireframes for the [PRD](../06_product_requirements_document.md). They show layout and content, not visual style. The data in them is from the eShop benchmark (PRD §13) [V]. The panels are **proposed designs [H]**, not existing Code0 screens.

**Legend:**

| Mark | Meaning |
|---|---|
| ● exact | Resolved through symbols |
| ◐ likely | Heuristic: a string or pattern match |
| ○ possible | Model-inferred; hidden by default |
| ⚠ silent | No compile-time reference |
| ▸ / ▾ | Collapsed / expanded |

---

## W-0. Entry point: CodeLens in the editor

```text
 src/Ordering.API/Application/IntegrationEvents/Events/OrderStatusChangedToPaidIntegrationEvent.cs
┌─────────────────────────────────────────────────────────────────────────────────────┐
│ 1  namespace eShop.Ordering.API.Application.IntegrationEvents.Events;               │
│ 2                                                                                   │
│    ⚡ 3 consumers in 3 services · ⚠ 3 silent · 4 copies   [Show impact]              │
│ 3  public record OrderStatusChangedToPaidIntegrationEvent : IntegrationEvent        │
│ 4  { ...                                                                            │
└─────────────────────────────────────────────────────────────────────────────────────┘
   Right-click menu:  Code0: Show impact   |   Chat:  /impact OrderStatusChangedToPaidIntegrationEvent
```

## W-1. Main state: the report is ready

```text
┌─ CodeZero ─ [Git Tree] [Chat] [Functions] [Tasks] [Graph] [Impact●] ──────────────────────────┐
│ IMPACT  OrderStatusChangedToPaidIntegrationEvent            snapshot f75cb1d · 0.8 s  [⟳] [⋯] │
│ Logical contract: message · 4 copies                                                          │
├───────────────────────────────────────────────────────────────────────────────────────────────┤
│  3 consumers · 3 services · ⚠ 3 silent              Coverage: 1 repo · 4/4 extractors ✓  [▸]  │
│  Filters: [● exact ✓] [◐ likely ✓] [○ possible ☐]   Kind: [all ▾]   Repo: [all ▾]             │
├───────────────────────────────────────────────────────────────────────────────────────────────┤
│ ▾ Catalog.API                                                                                 │
│     ● subscribes  OrderStatusChangedToPaidIntegrationEventHandler   ⚠ silent                  │
│       removes stock for each order item                                                       │
│       evidence: src/Catalog.API/Extensions/Extensions.cs:33                [Open] [✓] [✗]     │
│ ▾ Webhooks.API                                                                                │
│     ● subscribes  OrderStatusChangedToPaidIntegrationEventHandler   ⚠ silent                  │
│       evidence: src/Webhooks.API/Extensions/Extensions.cs:23               [Open] [✓] [✗]     │
│ ▾ WebApp                                                                                      │
│     ● subscribes  OrderStatusChangedToPaidIntegrationEventHandler   ⚠ silent                  │
│       evidence: src/WebApp/Extensions/Extensions.cs:46                     [Open] [✓] [✗]     │
├───────────────────────────────────────────────────────────────────────────────────────────────┤
│ CONTRACT COPIES & FIELD DRIFT                                 4 copies · 0 breaking · 2 notes │
│   Field              Ordering.API (pub)   Catalog.API      Webhooks.API     WebApp            │
│   OrderId            int                  int              int              int               │
│   OrderStatus        OrderStatus (enum)   —                —                string   ◐ note   │
│   BuyerName          string               —                —                string            │
│   BuyerIdentityGuid  string               —                —                string            │
│   OrderStockItems    IEnumerable<…>       IEnumerable<…>   IEnumerable<…>   —                 │
│   ◐ enum → string is compatible: OrderStatus has [JsonConverter(JsonStringEnumConverter)]     │
│   ◐ OrderStockItem is itself a copied contract (3 copies)                     [Compare ▸]     │
│   Consumers reading a subset of fields: compatible (unknown JSON fields are ignored)          │
├───────────────────────────────────────────────────────────────────────────────────────────────┤
│ ⓘ Renaming this type changes the RabbitMQ routing key (class name). Consumers won't fail to   │
│   compile; they'll stop receiving the event.                                                  │
│                                                                                               │
│ [Send to agent ▸]   [Copy as Markdown]   [+ Add missing consumer]                             │
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

*Note:* the field-drift data above is real. It was verified on 2026-12-18 by reading the 4 declarations at `f75cb1d` [V]. It shows why drift detection has to understand serialisation: the WebApp `string` and the publisher's enum look different but are compatible, because of the converter attribute (`Ordering.Domain/AggregatesModel/OrderAggregate/OrderStatus.cs:5`). `OrderStockItem` has 3 copies [V]: in `Ordering.API/.../OrderStatusChangedToAwaitingValidationIntegrationEvent.cs`, `Catalog.API/IntegrationEvents/Events/OrderStockItem.cs` and `Webhooks.API/IntegrationEvents/OrderStockItem.cs`.

## W-2. Loading state

```text
┌─ IMPACT  OrderStatusChangedToPaidIntegrationEvent ──────────────────────────────┐
│ Finding consumers…                                                              │
│  ✓ Resolved symbol → message contract (4 copies)                                │
│  ✓ Local edges (eShop)                                                          │
│  ◌ Organisation edges (2 of 5 repositories)   ▓▓▓▓▓▓░░░░░░░                     │
│  ◌ Coverage check                                                               │
│                                                                                 │
│ Partial results                                                                 │
│  ▾ Catalog.API   ● subscribes … ⚠ silent                                        │
│  ▾ WebApp        ● subscribes … ⚠ silent                                        │
│                                                                    [Cancel]     │
└─────────────────────────────────────────────────────────────────────────────────┘
 If the repository is still indexing: "Indexing eShop: 63% (C# symbols ✓, routes ✓, SQL ◌).
 Results may be incomplete until it finishes."
```

## W-3. Empty state: no consumers found

```text
┌─ IMPACT  CatalogBrand.Brand ────────────────────────────────────────────────────┐
│                                                                                 │
│   No consumers found in indexed repositories.                                   │
│   This doesn't mean the change is safe. Here's what Code0 checked:              │
│                                                                                 │
│ ▾ COVERAGE                                                                      │
│    Repositories indexed in your org      1 of 1  ✓                              │
│    Extractors run                        messaging ✓  tables ✓  routes ✓        │
│                                          linked source ✓   gRPC — (v1.1)        │
│    Dynamic references not resolved       0                                      │
│                                                                                 │
│   Compile-time references: 4 (shown in "Find All References")                   │
│                                                                                 │
│ [Show compile-time references]  [+ Add missing consumer]                        │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## W-4. Partial coverage state

```text
┌─ IMPACT  ordering.orders (table) ───────────────────────────────────────────────┐
│ ⚠ Coverage is incomplete. Results may miss consumers.                [Details ▾]│
│    • 2 repositories in your org are not indexed: payments-gateway, reporting    │
│      [Request indexing]                                                         │
│    • SQL extractor doesn't support: *.sql files in /scripts (3 files)           │
├─────────────────────────────────────────────────────────────────────────────────┤
│ 1 consumer outside Ordering · ⚠ 1 silent                                        │
│ ▾ OrderProcessor                                                                │
│     ◐ queries-table  SELECT "Id" FROM ordering.orders   ⚠ silent                │
│       evidence: src/OrderProcessor/Services/GracePeriodOrdersRepository.cs:25-26│
│       [Open] [✓] [✗]                                                            │
│ ▸ Ordering.Infrastructure (owner: 3 ORM mappings, compile-time)                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## W-5. Stale state

```text
┌─ IMPACT  OrderStatusChangedToPaidIntegrationEvent ──────────────────────────────┐
│ ⟲ Your working tree differs from the indexed snapshot (f75cb1d) on 2 files.     │
│   Results reflect the snapshot.            [Re-index changed files]  [Dismiss]  │
├─────────────────────────────────────────────────────────────────────────────────┤
│ … report as in W-1 …                                                            │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## W-6. Error state

```text
┌─ IMPACT ────────────────────────────────────────────────────────────────────────┐
│ ✗ Couldn't build the impact report                                              │
│                                                                                 │
│   The organisation catalogue didn't respond (timeout after 10 s).               │
│   Local results for eShop are still available.                                  │
│                                                                                 │
│   [Show local results only]   [Retry]   [Copy diagnostics]   [View logs]        │
└─────────────────────────────────────────────────────────────────────────────────┘
 Other error copy:
  • "This symbol isn't a contract Code0 understands yet (kind: generic method).
     Showing compile-time references instead."
  • "The messaging extractor failed on 1 file. Other edge kinds are unaffected. [Details]"
```

## W-7. Chat card (`/impact`)

```text
┌─ Chat ──────────────────────────────────────────────────────────────────────────┐
│ You: /impact OrderStatusChangedToPaidIntegrationEvent                           │
│                                                                                 │
│ ┌ Impact ─────────────────────────────────────────────────────────────────────┐ │
│ │ 3 consumers · 3 services · ⚠ 3 silent · 4 copies · coverage ✓               │ │
│ │ Catalog.API · Webhooks.API · WebApp                     [Open full report]  │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
│ Code-Zero: Renaming this event would silently stop stock removal (Catalog),     │
│ "order paid" webhooks (Webhooks) and the status UI (WebApp). To rename it       │
│ safely, change all 4 copies together…                                          │
│                                                                                 │
│ Mode: Normal ▾   Provider: OpenRouter ▾   Model: ‹pinned model› ▾               │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## W-8. Send-to-agent confirmation (autonomous modes only)

```text
┌─ Send impact report to agent ───────────────────────────────────────────────────┐
│ Mode: Auto. The agent may edit files without asking.                            │
│                                                                                 │
│ Scope it may touch: 4 files in 4 services (Ordering.API, Catalog.API,           │
│ Webhooks.API, WebApp)                                                           │
│                                                                                 │
│ ( ) Continue in Auto                                                            │
│ (•) Switch this task to Planned: review the plan first   (recommended)          │
│                                                                                 │
│                                        [Cancel]   [Send]                        │
└─────────────────────────────────────────────────────────────────────────────────┘
 In Normal or Planned mode, no dialog appears. The agent proposes a plan for approval.
```
