# Canonical Single-Agent Architecture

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

## Six common single-agent patterns

These are common design patterns, not a universal or exhaustive taxonomy. A system can combine more than one.

1. **Tool-calling loop:** The model requests a tool; the harness validates and runs it, then returns the result to the model. Use when the model needs external information or actions.
2. **ReAct:** The model alternates between reasoning, taking an action, and observing its result. Use for tasks that need iterative investigation; cap steps and detect loops.
3. **Plan-and-execute:** The model proposes a multi-step plan, then the harness executes steps and checks progress. Use when a task has several stages; re-plan or stop if assumptions fail.
4. **Router:** A model or classifier directs each request to a specific tool or workflow. Use when requests fall into a known set of categories; provide a fallback for ambiguous inputs.
5. **Reflection / critic:** A model drafts an answer or action, then reviews it against evidence or a rubric. Use where review can catch errors; do not treat self-review as a guarantee.
6. **Workflow-driven agent:** A predefined workflow controls branches, approvals, and transitions while a model handles selected reasoning steps. Use when process control and auditability matter.

**How to choose:** Start with the simplest pattern that meets the task. Prefer a **router** for known task types, **ReAct** for open-ended investigation, **plan-and-execute** for multi-step goals, and a **workflow-driven design** when explicit process controls are essential.
