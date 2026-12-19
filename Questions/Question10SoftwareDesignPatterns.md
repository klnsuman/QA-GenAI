# 10 Common Software Design Patterns

## Question

What are the 10 software design patterns shown in the image, how do they work, and when should they be used?

## Answer

These patterns address different architecture concerns. They are not a checklist: choose a pattern to solve a demonstrated problem, and account for its operational and maintenance costs.

### 1. API Gateway Pattern

![API Gateway pattern diagram](images/design-patterns/01-api-gateway.png)

An **API gateway** is a single entry point between clients and backend services. It can route requests and provide shared edge functions such as authentication, rate limiting, request shaping, and logging.

**Example:** A mobile app calls `/orders`; the gateway authenticates the request and routes it to the Order Service. It may also combine responses from several services when that suits the client API.

**Use it when:** You have multiple client types or want a consistent place for cross-cutting API concerns. Avoid putting business logic in the gateway; it can otherwise become a bottleneck or a single point of failure. Deploy it with appropriate scaling and redundancy.

### 2. Service Discovery Pattern

![Service Discovery pattern diagram](images/design-patterns/02-service-discovery.png)

**Service discovery** lets services locate healthy instances dynamically rather than depending on fixed addresses. A service registry or platform may record instance addresses and health; clients or a proxy use that information to route requests.

**Example:** When an Order Service needs Inventory Service, discovery returns a currently available instance instead of a hard-coded host.

**Use it when:** Instances are created, removed, or moved frequently, such as in containerized or cloud environments. Health checks, stale registrations, and failure handling still need careful design.

### 3. Circuit Breaker Pattern

![Circuit Breaker pattern diagram](images/design-patterns/03-circuit-breaker.png)

A **circuit breaker** stops sending calls to a dependency that is repeatedly failing. Common states are **closed** (calls flow normally), **open** (calls fail fast or use a fallback), and **half-open** (a limited trial checks whether recovery has occurred).

**Example:** If a payment provider is timing out, the breaker temporarily stops calls so application threads are not exhausted waiting for it.

**Use it when:** A remote dependency can fail or become slow and cascading failures are a concern. Choose thresholds and recovery behavior based on observed latency and failure rates; a breaker does not fix the dependency itself.

### 4. Retry Pattern

![Retry pattern diagram](images/design-patterns/04-retry.png)

The **retry pattern** makes another attempt after a request fails for a likely transient reason, such as a short network interruption. Exponential backoff increases the delay between attempts; random jitter helps prevent many clients from retrying at the same time.

**Example:** A service retries a temporary connection failure after increasing delays, then returns an error when its attempt or time budget is exhausted.

**Use it when:** The operation may succeed on a later attempt. Retry only appropriate failures, cap attempts and total elapsed time, and ensure non-idempotent operations cannot accidentally be duplicated. Retries can worsen overload, so coordinate them with timeouts and circuit breakers.

### 5. Event-Driven Pattern

![Event-Driven pattern diagram](images/design-patterns/05-event-driven.png)

In an **event-driven architecture**, a producer publishes an event describing something that happened, and consumers react asynchronously. A broker can buffer and distribute events to one or more consumers.

**Example:** After an order is placed, an `OrderCreated` event is published. Inventory reserves stock, notifications send a confirmation, and analytics records the event without making the order service call each consumer synchronously.

**Use it when:** Services can be decoupled in time, asynchronous processing is useful, or events have multiple consumers. Design for duplicate delivery, ordering needs, delayed consumers, schema evolution, and observability; publishing an event does not guarantee every consumer has completed its work.

### 6. Saga Pattern

![Saga pattern diagram](images/design-patterns/06-saga.png)

A **saga** coordinates a business transaction that spans multiple services without one global database transaction. Each step commits locally. If a later step fails, the workflow may run **compensating actions** to semantically undo earlier work.

**Example:** A travel booking may reserve a flight, then a hotel. If the hotel reservation fails, the saga requests cancellation of the flight reservation.

**Use it when:** A workflow crosses service or database boundaries. Compensation is not always a literal rollback—for example, a refund is a new transaction—and can itself fail, so sagas need durable state, retries, timeouts, and a way to resolve incomplete workflows.

### 7. CQRS (Command Query Responsibility Segregation)

![CQRS pattern diagram](images/design-patterns/07-cqrs.png)

**CQRS** separates the model used to change data (commands) from the model used to read it (queries). In some systems, the two sides use separate data stores or read projections; in simpler implementations they may share storage while keeping responsibilities separate.

**Example:** Commands validate and update an order, while a read-optimized projection serves a customer's order history.

**Use it when:** Read and write workloads have meaningfully different needs or a complex domain benefits from separate models. Separate stores and projections add synchronization and operational complexity; reads may be temporarily stale if projections update asynchronously.

### 8. Event Sourcing Pattern

![Event Sourcing pattern diagram](images/design-patterns/08-event-sourcing.png)

With **event sourcing**, the system stores a sequence of accepted state-changing events as the source of truth. Current state is derived by replaying events, often with snapshots to speed up reconstruction.

**Example:** An account's balance can be reconstructed from events such as `FundsDeposited` and `FundsWithdrawn`, rather than retaining only the latest balance.

**Use it when:** You need an auditable history, historical reconstruction, or the ability to build different projections from the same events. Event versioning, replay behavior, data retention, privacy requirements, and projection maintenance make this more complex than storing current state alone. It can be combined with CQRS, but neither pattern requires the other.

### 9. Bulkhead Pattern

![Bulkhead pattern diagram](images/design-patterns/09-bulkhead.png)

The **bulkhead pattern** isolates resources so that overload or failure in one area does not consume all resources needed by other areas. Isolation can use separate thread or connection pools, queues, concurrency limits, or other resource boundaries.

**Example:** Calls to a slow reporting service use a limited worker pool, leaving capacity for customer-facing order requests.

**Use it when:** Workloads have different criticality or one dependency could exhaust shared capacity. Set limits based on capacity planning and monitor rejected or queued work; excessive isolation can waste resources or move the bottleneck elsewhere.

### 10. Strangler Fig Pattern

![Strangler Fig pattern diagram](images/design-patterns/10-strangler-fig.png)

The **Strangler Fig pattern** gradually replaces a legacy system. A routing layer directs selected capabilities to new services while the remaining functionality continues to run in the old application. The old parts can be retired as replacements become safe and complete.

**Example:** A company first routes new customer-profile requests to a new service, then migrates billing and other functions in stages.

**Use it when:** A full rewrite is too risky, and migration can be divided into independently replaceable capabilities. Keep behavior compatible during transition, monitor both paths, plan data ownership and synchronization, and define how the old system will eventually be decommissioned.

## Quick Selection Guide

| Problem | Pattern to consider |
|---|---|
| Many clients need a consistent API entry point | API Gateway |
| Service instances change dynamically | Service Discovery |
| A failing dependency causes cascading failures | Circuit Breaker |
| Failures are temporary and safe to retry | Retry |
| Consumers can process updates asynchronously | Event-Driven |
| One business operation spans multiple services | Saga |
| Read and write needs differ substantially | CQRS |
| A full change history is required | Event Sourcing |
| One workload can starve another of resources | Bulkhead |
| A legacy application must be replaced incrementally | Strangler Fig |

## Key Takeaway

These patterns are complementary, not interchangeable. For example, an event-driven workflow may use a saga to coordinate steps, retries for transient delivery failures, and a bulkhead to isolate consumers. Start with the system requirement, then introduce only the patterns whose benefits justify their complexity.
