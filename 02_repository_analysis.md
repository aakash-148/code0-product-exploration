# 02 — Repository Analysis: dotnet/eShop

> **Evidence type:** everything here is **[V] Verified**, from independent static reading of the source unless a line says otherwise. The solution was **not built or run**. None of this document comes from Code0; Code0's answers are recorded in [01](01_product_experience_report.md), and [Appendix A](#appendix-a--verification-reference-for-code0-tasks) gives the reference answers to compare them with.

## 1. Snapshot

| Attribute | Value |
|---|---|
| Repository | [github.com/dotnet/eShop](https://github.com/dotnet/eShop), MIT licence |
| Analysed commit | `f75cb1d` — 2026-11-30, "Bump the other group with 6 updates (#1127)" |
| History | 376 commits; oldest commit in the clone 2023-10-18 |
| Platform | .NET 11 (`global.json`), Aspire for orchestration (`aspire.config.json`) |
| Size | 547 `.cs` files, about 26.8k lines in total; **about 18.3k lines in `src/`** when EF migrations and designer files are excluded |
| Projects | 19 in `src/`, plus the linked-source folder `src/Shared`; 9 test projects in `tests/`; a Playwright suite in `e2e/` |
| Solution files | `eShop.slnx` (all), `eShop.Web.slnf` (web filter: excludes the MAUI apps) |
| Package management | Central package management in `Directory.Packages.props` |

**Why it suits the evaluation:** eShop is a reference e-commerce application built as cooperating services. It talks over HTTP, gRPC and a RabbitMQ event bus, gives each service its own PostgreSQL database, and uses Redis for baskets. Most of the interesting coupling is **not** visible as compile-time project references (see [§8](#8-relationships-between-components)). That makes it a demanding test of Code0's listed graph, "Functions" and blast-radius claims [L].

## 2. Architecture overview

```mermaid
flowchart LR
    subgraph Clients
        WebApp["WebApp<br/>(Blazor server UI)"]
        ClientApp["ClientApp<br/>(.NET MAUI)"]
        HybridApp["HybridApp<br/>(MAUI Blazor)"]
        WebhookClient["WebhookClient"]
    end

    BFF["mobile-bff<br/>(YARP reverse proxy)"]

    subgraph Services
        Identity["Identity.API<br/>(Duende IdentityServer)"]
        Catalog["Catalog.API<br/>(HTTP, v1/v2)"]
        Basket["Basket.API<br/>(gRPC)"]
        Ordering["Ordering.API<br/>(HTTP, CQRS + DDD)"]
        OrderProc["OrderProcessor<br/>(background worker)"]
        Payment["PaymentProcessor<br/>(simulated payments)"]
        Webhooks["Webhooks.API"]
    end

    subgraph Infrastructure
        PG[("PostgreSQL + pgvector<br/>catalogdb · identitydb<br/>orderingdb · webhooksdb")]
        Redis[("Redis")]
        MQ{{"RabbitMQ<br/>exchange eshop_event_bus"}}
    end

    WebApp -- HTTP --> Catalog
    WebApp -- HTTP --> Ordering
    WebApp -- gRPC --> Basket
    WebApp -- OIDC --> Identity
    ClientApp --> BFF
    BFF --> Catalog & Ordering & Identity
    ClientApp -- gRPC --> Basket
    WebhookClient -- HTTP --> Webhooks

    Catalog --> PG
    Ordering --> PG
    OrderProc -- "raw SQL on ordering.orders" --> PG
    Identity --> PG
    Webhooks --> PG
    Basket --> Redis

    Catalog <--> MQ
    Ordering <--> MQ
    Basket <--> MQ
    OrderProc --> MQ
    Payment <--> MQ
    Webhooks <--> MQ
    WebApp <--> MQ
```

Source: the orchestration in `src/eShop.AppHost/AppHost.cs` and the BFF routes in `src/eShop.AppHost/Extensions.cs` (`ConfigureMobileBffRoutes`).

**Architectural patterns in use:**

| Pattern | Where |
|---|---|
| Microservices, one database per service | `AppHost.cs` adds `catalogdb`, `identitydb`, `orderingdb`, `webhooksdb` |
| Event-driven integration (publish/subscribe) | `EventBus` (abstractions) and `EventBusRabbitMQ` (implementation) |
| Transactional outbox | `IntegrationEventLogEF`, used by Ordering, Catalog and Webhooks |
| CQRS with MediatR, plus DDD aggregates | `Ordering.API/Application/Commands`, `Ordering.Domain/AggregatesModel` |
| Idempotent commands | `IdentifiedCommandHandler`, keyed by the `x-requestid` header |
| Backend-for-frontend | The YARP `mobile-bff` resource, configured in AppHost |
| API versioning | `Asp.Versioning`; Catalog has v1 and v2 route groups |
| Observability | OpenTelemetry in `eShop.ServiceDefaults` |

## 3. Directory and file structure

```text
eShop/
├── src/
│   ├── eShop.AppHost/           Aspire orchestration: resources, wiring, BFF routes
│   ├── eShop.ServiceDefaults/   Shared hosting: auth, OpenAPI, OpenTelemetry, resilience, discovery
│   ├── Shared/                  Linked source (not a project): ActivityExtensions, MigrateDbContextExtensions
│   ├── EventBus/                Event bus abstractions: IEventBus, IntegrationEvent, subscription registry
│   ├── EventBusRabbitMQ/        RabbitMQ implementation
│   ├── IntegrationEventLogEF/   Outbox table and service (EF Core)
│   ├── Identity.API/            Duende IdentityServer, ASP.NET Identity, MVC login views
│   ├── Catalog.API/             Catalog HTTP API, EF Core + pgvector, optional AI embeddings
│   ├── Basket.API/              gRPC basket service on Redis
│   ├── Ordering.API/            Orders HTTP API, MediatR commands and queries, domain event handlers
│   ├── Ordering.Domain/         Aggregates (Order, Buyer), domain events, the order state machine
│   ├── Ordering.Infrastructure/ OrderingContext (EF Core), repositories, entity configurations
│   ├── OrderProcessor/          Worker: grace-period polling and publishing
│   ├── PaymentProcessor/        Simulated payment, driven by configuration
│   ├── Webhooks.API/            Webhook subscriptions and dispatch
│   ├── WebApp/                  Blazor storefront, checkout, order-status notifications, chatbot
│   ├── WebAppComponents/        Razor component library shared by WebApp and HybridApp
│   ├── WebhookClient/           Sample webhook receiver
│   ├── ClientApp/               .NET MAUI mobile app (largest project by lines)
│   └── HybridApp/               MAUI Blazor hybrid app
├── tests/                       MSTest unit tests, xUnit v3 functional tests (Aspire-hosted)
├── e2e/                         Playwright browser journeys (browse, cart, checkout)
├── .github/workflows/           PR validation, MAUI validation, Playwright, markdownlint, verify gate
├── build/, ci.yml               Internal Azure DevOps (1ES) pipeline
├── Directory.Packages.props     Central NuGet versions
└── eShop.slnx / eShop.Web.slnf  Solution and web-only filter
```

## 4. Major modules and their responsibilities

Line counts are for `src/` only, excluding EF migrations and `*.Designer.cs`.

| Project | SDK / kind | Responsibility | Data store | Exposes | Lines |
|---|---|---|---|---|---|
| eShop.AppHost | Aspire AppHost | Declares every resource and dependency; startup order (`WaitFor`); env-var wiring; BFF routes; optional AI via Foundry or Ollama | — | Aspire dashboard | 279 |
| eShop.ServiceDefaults | Library | `AddDefaultAuthentication` (JWT bearer), OpenAPI + Scalar, OpenTelemetry, HTTP resilience, service discovery | — | — | 534 |
| EventBus | Library | `IEventBus`, `IntegrationEvent`, `IIntegrationEventHandler<T>`, `AddSubscription<T,TH>` | — | — | 133 |
| EventBusRabbitMQ | Library | Publishes to exchange `eshop_event_bus` with **routing key = event class name**; one queue per service (`SubscriptionClientName`) | RabbitMQ | — | 396 |
| IntegrationEventLogEF | Library | Outbox: saves events in the same database transaction, then marks them in-progress, published or failed | PostgreSQL (in each service's database) | — | 196 |
| Identity.API | Web | OpenID Connect provider (Duende IdentityServer), user store, login UI | identitydb | OIDC endpoints, MVC views | 2,559 |
| Catalog.API | Web | Product catalogue CRUD, brands and types, pictures, semantic search (pgvector), stock checks, price-change events | catalogdb | HTTP `api/catalog` v1/v2 | 1,206 |
| Basket.API | Web (gRPC) | Per-user basket; deletes the basket when an order starts | Redis | gRPC `Basket` service | 300 |
| Ordering.API | Web | Order HTTP API, MediatR commands, validation, domain-to-integration event mapping, outbox publishing | orderingdb (via Infrastructure) | HTTP `api/orders` v1 | 1,978 |
| Ordering.Domain | Library | `Order` and `Buyer` aggregates, the `OrderStatus` state machine, domain events | — | — | 663 |
| Ordering.Infrastructure | Library | `OrderingContext` (also the unit of work), repositories, EF configurations, transactions | orderingdb | — | 408 |
| OrderProcessor | Worker | Polls `ordering.orders` for orders past the grace period; publishes `GracePeriodConfirmedIntegrationEvent` | orderingdb (read-only, raw SQL) | — | 176 |
| PaymentProcessor | Web | Simulates payment success or failure from the `PaymentOptions` setting | — | — | 72 |
| Webhooks.API | Web | Webhook subscription CRUD; dispatches webhooks on price change, order paid and order shipped | webhooksdb | HTTP `api/webhooks` v1 | 455 |
| WebApp | Web (Blazor) | Storefront, cart, checkout, live order-status updates, AI chatbot | — | UI | 959 |
| WebAppComponents | Razor library | Shared catalogue components and models | — | — | 156 |
| WebhookClient | Web | Sample receiver for `/webhook-received` | in-memory | HTTP | 297 |
| ClientApp | .NET MAUI | Mobile client (MVVM) using the BFF and Basket gRPC | — | — | 7,094 |
| HybridApp | MAUI Blazor | Hybrid client reusing WebAppComponents | — | — | 294 |

## 5. Dependencies and integrations

### 5.1 Infrastructure (declared in `AppHost.cs`)

| Resource | Image / package | Used by |
|---|---|---|
| PostgreSQL | `ankane/pgvector` (persistent lifetime) | Catalog, Identity, Ordering, OrderProcessor, Webhooks |
| Redis | `Aspire.Hosting.Redis` | Basket |
| RabbitMQ (`eventbus`) | `Aspire.Hosting.RabbitMQ` (persistent lifetime) | Every service except Identity |
| YARP (`mobile-bff`) | `Aspire.Hosting.Yarp` | ClientApp |
| Microsoft Foundry (optional, `UseFoundry=true`) | `gpt-4.1-mini` chat, `text-embedding-3-small` | WebApp (chat), Catalog (embeddings) |
| Ollama (disabled in code: `useOllama = false`) | `llama3.1`, `all-minilm` | Same as Foundry |
| Azure Container Apps | `AddAzureContainerAppEnvironment("aca")` | Deployment target |

### 5.2 Key libraries

| Concern | Library |
|---|---|
| Identity | Duende IdentityServer, ASP.NET Core Identity, OpenIdConnect (WebApp, WebhookClient), JwtBearer (APIs) |
| Persistence | EF Core with Npgsql, Pgvector.EntityFrameworkCore, StackExchange.Redis |
| Messaging | RabbitMQ.Client (via `Aspire.RabbitMQ.Client`) |
| RPC | Grpc.AspNetCore, Grpc.Net.ClientFactory, Grpc.Tools |
| Application | MediatR, FluentValidation, Asp.Versioning |
| API docs | Microsoft.AspNetCore.OpenApi, Scalar.AspNetCore |
| Observability | OpenTelemetry (ASP.NET Core, HTTP, gRPC and runtime instrumentation; OTLP exporter) |
| Mobile | .NET MAUI, CommunityToolkit.Maui and Mvvm, IdentityModel.OidcClient |

### 5.3 Compile-time project references

```mermaid
flowchart TD
    EventBus --> EBR[EventBusRabbitMQ]
    EventBus --> IEL[IntegrationEventLogEF]
    SD[eShop.ServiceDefaults]
    OD[Ordering.Domain] --> OI[Ordering.Infrastructure]
    IEL --> OI
    EBR --> Basket.API & Catalog.API & Ordering.API & OrderProcessor & PaymentProcessor & Webhooks.API & WebApp
    IEL --> Catalog.API & Ordering.API & Webhooks.API
    OD --> Ordering.API
    OI --> Ordering.API
    SD --> Basket.API & Catalog.API & Ordering.API & OrderProcessor & PaymentProcessor & Webhooks.API & WebApp & Identity.API & WebhookClient
    WAC[WebAppComponents] --> WebApp & HybridApp
```

Arrows point from a dependency to the project that consumes it. The AppHost references the services through `AddDotnetProject("…", "../X")` path strings, not `ProjectReference`.

## 6. Application entry points

| Entry point | File | Role |
|---|---|---|
| Whole system | `src/eShop.AppHost/AppHost.cs` | `aspire run` starts every container and service |
| Each service | `src/<Service>/Program.cs` | ASP.NET Core or worker host; calls `AddServiceDefaults()` and the service's own `AddApplicationServices()` (in `Extensions/Extensions.cs`) |
| Checkout (UI) | `src/WebApp/Components/Pages/Checkout/Checkout.razor:113` | Calls `Basket.CheckoutAsync(Info)` |
| Order API | `src/Ordering.API/Apis/OrdersApi.cs:8-15` | `MapGroup("api/orders")` |
| Catalog API | `src/Catalog.API/Apis/CatalogApi.cs:17-114` | `MapGroup("api/catalog")`, v1 and v2 |
| Basket gRPC | `src/Basket.API/Program.cs:12` | `MapGrpcService<BasketService>()` |
| Background worker | `src/OrderProcessor/Services/GracePeriodManagerService.cs` | A `BackgroundService` loop on the `CheckUpdateTime` interval |
| Event subscriptions | `src/<Service>/Extensions/Extensions.cs` (`AddSubscription<…>`); `src/PaymentProcessor/Program.cs:6` | Registers the event handlers |

## 7. Important execution flows

### 7.1 Placing an order (the core saga)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Web as WebApp
    participant Ord as Ordering.API
    participant MQ as RabbitMQ
    participant Bsk as Basket.API
    participant OP as OrderProcessor
    participant Cat as Catalog.API
    participant Pay as PaymentProcessor
    participant WH as Webhooks.API

    User->>Web: Submit checkout (Checkout.razor:113)
    Web->>Ord: POST api/orders + x-requestid (OrderingService.cs:12-15)
    Note over Ord: IdentifiedCommand → CreateOrderCommandHandler<br/>saves OrderStartedIntegrationEvent to the outbox,<br/>creates Order (Submitted), commits (TransactionBehavior)
    Ord->>MQ: OrderStartedIntegrationEvent
    MQ->>Bsk: delete basket for UserId
    Web->>Bsk: gRPC DeleteBasket (BasketState.cs:104) — second, direct path
    Ord->>MQ: OrderStatusChangedToSubmittedIntegrationEvent → WebApp
    loop every CheckUpdateTime seconds
        OP->>OP: SELECT "Id" FROM ordering.orders past the grace period
    end
    OP->>MQ: GracePeriodConfirmedIntegrationEvent
    MQ->>Ord: SetAwaitingValidationOrderStatusCommand
    Ord->>MQ: OrderStatusChangedToAwaitingValidation (→ Catalog, WebApp)
    MQ->>Cat: check AvailableStock per item
    alt all items in stock
        Cat->>MQ: OrderStockConfirmedIntegrationEvent
        MQ->>Ord: SetStockConfirmedOrderStatusCommand
        Ord->>MQ: OrderStatusChangedToStockConfirmed (→ PaymentProcessor, WebApp)
        MQ->>Pay: simulate payment
        alt PaymentSucceeded = true
            Pay->>MQ: OrderPaymentSucceededIntegrationEvent
            MQ->>Ord: SetPaidOrderStatusCommand
            Ord->>MQ: OrderStatusChangedToPaid (→ Catalog, Webhooks, WebApp)
            MQ->>Cat: RemoveStock + SaveChanges
            MQ->>WH: dispatch "order paid" webhooks
        else payment failed
            Pay->>MQ: OrderPaymentFailedIntegrationEvent
            MQ->>Ord: CancelOrderCommand → OrderStatusChangedToCancelled (→ WebApp)
        end
    else stock rejected
        Cat->>MQ: OrderStockRejectedIntegrationEvent
        MQ->>Ord: SetStockRejectedOrderStatusCommand (order → Cancelled)
    end
```

**Order status state machine** (`src/Ordering.Domain/AggregatesModel/OrderAggregate/Order.cs`):

```mermaid
stateDiagram-v2
    [*] --> Submitted: new Order(...)
    Submitted --> AwaitingValidation: SetAwaitingValidationStatus (raises domain event)
    AwaitingValidation --> StockConfirmed: SetStockConfirmedStatus (raises domain event)
    AwaitingValidation --> Cancelled: SetCancelledStatusWhenStockIsRejected (NO domain event)
    StockConfirmed --> Paid: SetPaidStatus (raises domain event)
    Paid --> Shipped: SetShippedStatus (raises OrderShippedDomainEvent)
    Submitted --> Cancelled: SetCancelledStatus
    AwaitingValidation --> Cancelled: SetCancelledStatus
    StockConfirmed --> Cancelled: SetCancelledStatus
    Shipped --> [*]
    Cancelled --> [*]
```

`SetCancelledStatus` throws if the order is already `Paid` or `Shipped` (`Order.cs:140-150`).

### 7.2 Integration event matrix

| Integration event | Published by (file) | Subscribed by |
|---|---|---|
| `OrderStartedIntegrationEvent` | Ordering.API — `CreateOrderCommandHandler.cs:32` (via outbox) | Basket.API |
| `OrderStatusChangedToSubmittedIntegrationEvent` | Ordering.API — `ValidateOrAddBuyerAggregateWhenOrderStartedDomainEventHandler.cs:45` | WebApp |
| `GracePeriodConfirmedIntegrationEvent` | OrderProcessor — `GracePeriodManagerService.cs:56` (direct publish, no outbox) | Ordering.API |
| `OrderStatusChangedToAwaitingValidationIntegrationEvent` | Ordering.API — `OrderStatusChangedToAwaitingValidationDomainEventHandler.cs:33` | Catalog.API, WebApp |
| `OrderStockConfirmedIntegrationEvent` | Catalog.API — `OrderStatusChangedToAwaitingValidationIntegrationEventHandler.cs:29` | Ordering.API |
| `OrderStockRejectedIntegrationEvent` | Catalog.API — same handler, line 28 | Ordering.API |
| `OrderStatusChangedToStockConfirmedIntegrationEvent` | Ordering.API — `OrderStatusChangedToStockConfirmedDomainEventHandler.cs:30` | PaymentProcessor, WebApp |
| `OrderPaymentSucceededIntegrationEvent` | PaymentProcessor — `OrderStatusChangedToStockConfirmedIntegrationEventHandler.cs:23` | Ordering.API |
| `OrderPaymentFailedIntegrationEvent` | PaymentProcessor — same handler, line 27 | Ordering.API |
| `OrderStatusChangedToPaidIntegrationEvent` | Ordering.API — `OrderStatusChangedToPaidDomainEventHandler.cs:32` | Catalog.API, Webhooks.API, WebApp |
| `OrderStatusChangedToShippedIntegrationEvent` | Ordering.API — `OrderShippedDomainEventHandler.cs:30` | Webhooks.API, WebApp |
| `OrderStatusChangedToCancelledIntegrationEvent` | Ordering.API — `OrderCancelledDomainEventHandler.cs:30` | WebApp |
| `ProductPriceChangedIntegrationEvent` | Catalog.API — `CatalogApi.cs:399` (on item update, when the price changed) | Webhooks.API |

Subscriptions are registered in `Basket.API/Extensions/Extensions.cs:19`, `Ordering.API/Extensions/Extensions.cs:57-61`, `Catalog.API/Extensions/Extensions.cs:32-33`, `Webhooks.API/Extensions/Extensions.cs:21-23`, `PaymentProcessor/Program.cs:6` and `WebApp/Extensions/Extensions.cs:45-50`.

### 7.3 Other flows

- **Price change → webhooks.** `PUT api/catalog/items/{id}` (v2) or `PUT api/catalog/items` (v1) → `CatalogApi.UpdateItem` compares the original and new price → `ProductPriceChangedIntegrationEvent` → Webhooks.API → registered subscribers such as WebhookClient `/webhook-received`.
- **Sign-in.** WebApp and WebhookClient use OpenID Connect against Identity.API. The APIs validate JWT bearer tokens through `AddDefaultAuthentication` in `eShop.ServiceDefaults/AuthenticationExtensions.cs`.
- **Startup and migrations.** AppHost `WaitFor` chains set the start order. OrderProcessor waits for Ordering.API because "that contains the EF migrations" (comment in `AppHost.cs`).

## 8. Relationships between components

Components are coupled at four levels. Only the first is visible to a tool that reads project references; the rest are what make eShop a hard test of code-intelligence tools.

| Level | Mechanism | Visible as a project reference? |
|---|---|---|
| Compile-time | `ProjectReference` and linked `Compile Include` | Partly (the linked `Shared` files are not) |
| Runtime wiring | AppHost `WithReference`, env vars, service-discovery names (`http://basket-api`, `https+http://catalog-api`) | No |
| Messaging | RabbitMQ routing key = **event class name** | No |
| Data | Raw SQL against another component's schema | No |

### Hidden couplings (high value for testing Code0)

| ID | Coupling | Evidence | Why it matters |
|---|---|---|---|
| **HC-1** | **Event contracts are copied, not shared.** Each service declares its own `record` for an event, and they are matched only by class name. `OrderStatusChangedToPaidIntegrationEvent` exists in **4** copies: Ordering.API, Catalog.API, Webhooks.API, WebApp. | `RabbitMQEventBus.cs:33` (`routingKey = @event.GetType().Name`); `EventBusBuilderExtensions.cs:35` (`EventTypes[typeof(T).Name]`); the duplicate definitions listed in §7.2 | Renaming an event, or changing its payload, in one service compiles cleanly but silently breaks consumers. A reference-based "find usages" won't connect the copies. |
| **HC-2** | **OrderProcessor queries Ordering's table directly.** | `OrderProcessor/Services/GracePeriodOrdersRepository.cs:25-26` (`SELECT "Id" FROM ordering.orders`) | A schema change in `Ordering.Infrastructure` can break OrderProcessor with no compile error. |
| **HC-3** | **The basket is deleted on two independent paths**: a direct gRPC call from WebApp, and an event handler in Basket.API. | `WebApp/Services/BasketState.cs:103-104`; `Basket.API/IntegrationEvents/EventHandling/OrderStartedIntegrationEventHandler.cs` | Debugging "basket not cleared" means checking both paths. |
| **HC-4** | **Stock rejection cancels without a domain event**, so no `OrderStatusChangedToCancelledIntegrationEvent` is published on that path. | `Order.cs:153-166` (no `AddDomainEvent`), compared with `SetCancelledStatus` at `Order.cs:140-150` | WebApp subscribers get no cancellation notification on this path. Whether that's intended is not established **[H]**. |
| **HC-5** | **The mobile BFF routes are string paths** that mirror the Catalog API routes. | `eShop.AppHost/Extensions.cs`, `ConfigureMobileBffRoutes` | Changing a Catalog route or API version breaks the mobile client through the proxy. |
| **HC-6** | **The `CatalogItem` model exists in three places.** | `Catalog.API/Model/CatalogItem.cs`, `WebAppComponents/Catalog/CatalogItem.cs`, `ClientApp/Models/Catalog/CatalogItem.cs` | Adding a field end to end touches all three. |
| **HC-7** | **`basket.proto` is duplicated.** | `Basket.API/Proto/basket.proto`, `ClientApp/Services/Basket/Protos/basket.proto` | The gRPC contract can drift between server and mobile client. |
| **HC-8** | **Identity.API ↔ every client is a cycle**, through callback-URL env vars. | `AppHost.cs`, the comment "this is a cyclic reference" | A graph tool that only reads project references won't show it. |
| **HC-9** | **`src/Shared` is linked source**, compiled into 5 projects through `Compile Include`. | `Catalog.API.csproj:10-11`, `Ordering.API.csproj:10-11`, `Identity.API.csproj:58-59`, `Webhooks.API.csproj:8-9`, `EventBusRabbitMQ.csproj:11` | A change to `MigrateDbContextExtensions.cs` affects services that have no project reference to it. |

## 9. APIs and interfaces

### 9.1 HTTP

| Service | Method and route | Version | Handler |
|---|---|---|---|
| Catalog.API | GET `/api/catalog/items` | v1, v2 | `GetAllItemsV1`, `GetAllItems` |
| | GET `/items/by`, `/items/{id}`, `/items/{id}/pic`, `/items/facets` | v1+v2 | `GetItemsByIds`, `GetItemById`, `GetItemPictureById`, `GetCatalogFacets` |
| | GET `/items/by/{name}`, `/items/type/{typeId}/brand/{brandId?}`, `/items/type/all/brand/{brandId?}` | v1 | name, type and brand filters |
| | GET `/items/withsemanticrelevance/{text}` (v1), `/items/withsemanticrelevance` (v2) | v1 / v2 | Semantic search (pgvector) |
| | GET `/catalogtypes`, `/catalogbrands` | v1+v2 | Lookups |
| | PUT `/items` (v1), PUT `/items/{id}` (v2), POST `/items`, DELETE `/items/{id}` | | CRUD; an update can emit `ProductPriceChangedIntegrationEvent` |
| Ordering.API | PUT `/api/orders/cancel`, PUT `/ship` | v1 | `CancelOrderAsync`, `ShipOrderAsync` |
| | GET `/api/orders/{orderId}`, GET `/api/orders/` | v1 | `GetOrderAsync`, `GetOrdersByUserAsync` |
| | POST `/api/orders/draft`, POST `/api/orders/` | v1 | `CreateOrderDraftAsync`, `CreateOrderAsync` (requires the `x-requestid` header) |
| Webhooks.API | GET, GET `{id}`, POST, DELETE `{id}` on `/api/webhooks` | v1 | Subscription CRUD |
| WebhookClient | POST `/webhook-received`, POST `/logout` | — | Sample receiver |
| All APIs | GET `/` → Scalar API reference; `/health` | — | `eShop.ServiceDefaults` |

### 9.2 gRPC

`Basket.API/Proto/basket.proto` defines `GetBasket`, `UpdateBasket` and `DeleteBasket`. The user is taken from the auth context (`context.GetUserIdentity()`, `Grpc/BasketService.cs:15,38,61`). Baskets are stored in Redis under a key derived from the user ID (`RedisBasketRepository.cs:16`).

### 9.3 Messaging

13 integration events on the exchange `eshop_event_bus` (see §7.2). Each subscribing service has its own queue, named by `EventBus:SubscriptionClientName`: `Basket`, `Ordering`, `OrderProcessor`, `Catalog`, `Webhooks`, `PaymentProcessor` and `Ordering.webapp`.

### 9.4 Databases

| Context | Database | Tables / sets |
|---|---|---|
| `CatalogContext` | catalogdb | `CatalogItems` (table `Catalog`), `CatalogBrands`, `CatalogTypes`, plus the outbox |
| `OrderingContext` | orderingdb (schema `ordering`) | `Orders`, `OrderItems`, `Payments`, `Buyers`, plus idempotency requests and the outbox |
| `WebhooksContext` | webhooksdb | `Subscriptions` |
| `ApplicationDbContext` | identitydb | ASP.NET Identity and IdentityServer stores |

## 10. Testing architecture

| Layer | Projects | Framework | Notes |
|---|---|---|---|
| Unit | `Ordering.UnitTests` (9 files), `Basket.UnitTests` (3), `Application.UnitTests` (7), `ClientApp.UnitTests` (14), `eShop.AppHost.UnitTests` (2) | MSTest (`MSTest.Sdk`), NSubstitute | Domain and application logic, MAUI view models |
| Functional | `Ordering.FunctionalTests` (4), `Catalog.FunctionalTests` (3), `Basket.FunctionalTests` (3), `Webhooks.FunctionalTests` (4) | xUnit v3 (`xunit.v3.mtp-v2`), `Microsoft.AspNetCore.Mvc.Testing` | Use the Aspire host to start test containers; Docker required (`tests/README.md`) |
| End-to-end | `e2e/BrowseItemTest.spec.ts`, `CartTest.spec.ts`, `CheckoutTest.spec.ts`, plus `login.setup.ts` | Playwright (`playwright.config.ts`) | Starts the AppHost automatically |
| Shared | `tests/Shared` | — | Common fixtures |

Test runner: the Microsoft Testing Platform (`UseMicrosoftTestingPlatformRunner=true` in `tests/Directory.Build.props`).

**Observed gaps [V], descriptive only:** PaymentProcessor and OrderProcessor have no dedicated test project. No test project targets the cross-service event contracts (HC-1).

## 11. Development workflows

| Workflow | Command / file |
|---|---|
| Run everything locally | `aspire run` (needs the .NET 11 SDK, the Aspire CLI and Docker or Podman) |
| Run in the background | `aspire start`, `aspire ps`, `aspire stop` |
| Server tests | `dotnet test --solution eShop.Web.slnf` |
| Browser tests | `npm ci && npx playwright install chromium && npm run test:e2e` |
| Optional AI | `UseFoundry=true`, plus Azure subscription secrets through `aspire secret set` |
| Deploy | `aspire deploy` to Azure Container Apps; `aspire destroy` deletes the whole resource group |
| CI (GitHub) | `pr-validation.yml` (build and test the web filter), `pr-validation-maui.yml` (Windows, MAUI workloads), `playwright.yml`, `markdownlint.yml`, `verify.yml` (aggregate gate with path filters) |
| CI (internal) | `ci.yml`: Azure DevOps 1ES pipeline template with SDL checks |
| Contribution | `CONTRIBUTING.md`, `.editorconfig`, `.markdownlint.json`, `.spectral.yml` (OpenAPI linting) |

## 12. What this means for the Code0 evaluation

| Listed Code0 capability [L] | eShop feature that tests it | Hard part |
|---|---|---|
| Code Graph: modules, dependencies | 19 projects, 4 coupling levels | Shows only compile-time references (§5.3), or also runtime, messaging and data edges? |
| Blast radius | Changing an event record, the `ordering.orders` schema or a Catalog route | HC-1, HC-2, HC-5 have no compile-time edge |
| Functions: trace a request end to end | The order saga (§7.1) | Crosses HTTP → MediatR → outbox → RabbitMQ → 5 services |
| Indexing of HTTP routes, database tables, queue/service references | Minimal-API `MapGroup` routes, EF `DbSet`s, `AddSubscription<>` | Whether C# and minimal APIs are parsed at all (the listing names no languages) |
| Chat with symbol and reference tools | Questions in [Appendix A](#appendix-a--verification-reference-for-code0-tasks) | Whether the answers cite real files and lines |
| Agents (Bug Hunter, Test Writer) | HC-3, HC-4, the test gaps in §10 | Whether it reasons beyond a single file |

---

## Appendix A — Verification reference for Code0 tasks

> Run each task in Code0 **before** reading its row, so the reference doesn't shape your prompts. Then compare: record matches, misses and wrong claims in [01 §5](01_product_experience_report.md#5-exploration-activities).

| Task | What a complete answer should contain | Common misses to watch for |
|---|---|---|
| **T1** Architecture overview | The 7 back-end services plus WebApp, the infrastructure (PostgreSQL, Redis, RabbitMQ), one database per service, the Aspire AppHost, the YARP mobile BFF, Identity via Duende | Leaving out OrderProcessor, PaymentProcessor or the BFF; calling Basket an HTTP service (it's gRPC); not mentioning the outbox |
| **T2** Code Graph and event-bus blast radius | `EventBus` → `EventBusRabbitMQ` and `IntegrationEventLogEF` → the 7 consumers in §5.3 | Not showing which **events** flow between services (HC-1) |
| **T3** Trace "place order" | The §7.1 sequence: `Checkout.razor` → `BasketState.CheckoutAsync` → `OrderingService.CreateOrder` → `OrdersApi.CreateOrderAsync` → `CreateOrderCommandHandler` → outbox → events through Basket, OrderProcessor, Catalog, PaymentProcessor, back to Ordering | Stopping at the HTTP boundary; missing the grace-period worker; missing the stock-rejected and payment-failed branches |
| **T4** "Change the order-status-paid event: what breaks?" | All 4 copies (HC-1): Ordering.API (publisher), Catalog.API (removes stock), Webhooks.API (dispatches webhooks), WebApp (status UI). Renames break silently because the routing key is the class name. | Listing only Ordering.API; not knowing the payload contract is duplicated |
| **T5** "Basket isn't cleared after an order is placed" | Both paths (HC-3). (a) WebApp gRPC `DeleteBasket` after `CreateOrder`: if `CreateOrder` throws, the delete never runs (`BasketState.cs:103-104`). (b) Outbox → `OrderStartedIntegrationEvent` → Basket handler → `RedisBasketRepository.DeleteBasketAsync(UserId)`. Candidate causes: RabbitMQ down or the outbox event marked failed (`OrderingIntegrationEventService.cs:31`); a duplicate `x-requestid` short-circuiting the command (`IdentifiedCommandHandler`); the order's `UserId` (from the request body, `OrdersApi.cs:132`) not matching the token identity used as the Redis key | Finding only one path; inventing a cache-expiry cause with no evidence |
| **T6** "Add a field to catalog items, end to end" | `Catalog.API/Model/CatalogItem.cs` → `CatalogItemEntityTypeConfiguration.cs` → a new EF migration in `Catalog.API/Infrastructure/Migrations` → seed data `Setup/catalog.json` and `CatalogContextSeed.cs` → the `CatalogApi.cs` create/update handlers (and v1/v2 differences) → `WebAppComponents/Catalog/CatalogItem.cs` and the UI components → `ClientApp/Models/Catalog/CatalogItem.cs` → functional tests in `Catalog.FunctionalTests` | Missing the duplicate client models (HC-6), the migration step or the API versions |
| **T7** Plan quality (not executed) | Phases matching T6; asks whether the field is needed in v1, v2 or both, and whether mobile is in scope; includes a migration and tests | Skipping the migration; no questions asked |
| **T8** Memory across sessions | Recalls facts established in T1–T7 | — |
| **T9** Session Usage | Reports numbers only; record them as observed | — |
| **Bonus** "Is any order-cancellation path missing a notification?" | HC-4: stock rejection cancels without a domain event, so WebApp is not notified on that path | A generic answer without the specific method |
