# 6. Canonical Single-Agent Architecture

A **single-agent system** has one model-driven decision-maker. The harness surrounds it with context, tools, state, and controls, then runs the model–tool loop.

```mermaid
flowchart LR
    U[User] --> H[Harness / orchestrator]
    H <--> C[Context and memory]
    H --> M[Model]
    M -->|Final answer| H
    M -->|Tool request| H
    H --> G[Guardrails and authorization]
    G -->|Allowed| T[Tool or API]
    G -->|Denied| H
    T -->|Observation| H
    H -->|Next turn| M
    H --> O[Response and trace]
    O --> U
```

## Six building blocks

1. **User interface:** Receives the task and returns the result.
2. **Harness / orchestrator:** Builds model messages, routes tool requests, manages the loop, and decides when to stop.
3. **Model:** Interprets the task and proposes a response or next action.
4. **Tools:** Perform real work—such as search, calculations, or API operations—when dispatched by the harness.
5. **Context and state:** Supplies relevant conversation history, retrieved information, and persisted task state.
6. **Controls and observability:** Enforces permissions and limits, records traces, and supports verification and recovery.

**Key distinction:** the model proposes; the harness validates and coordinates; the tool performs the operation. Even with one agent, keep permissions and important business rules outside the model prompt.
