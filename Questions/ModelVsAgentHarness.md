# What Belongs to the Model vs. the Harness in an Agent?

An agent is not just a model prompt. It is a system in which the **model proposes interpretations or next actions**, while the **harness**—the surrounding application—controls execution, state, permissions, and verification.

## At a glance

```mermaid
flowchart LR
	U[User request] --> H1[Harness: build context and enforce limits]
	H1 --> M[Model: interpret and propose next step]
	M --> D{Harness: validate proposal}
	D -->|Answer or ask user| R[Harness returns response]
	D -->|Tool call allowed| T[Harness executes authorized tool]
	D -->|Invalid or unauthorized| E[Reject, recover, or escalate]
	T --> O[Tool result / observation]
	O --> H2[Harness updates state]
	H2 --> M
	R --> U
```

## What the model does

The model is useful for tasks that benefit from flexible language understanding and probabilistic judgment. Depending on the design, it can:

- Interpret a user request and identify likely intent.
- Summarize evidence and propose a plan.
- Choose among the tools it has been told are available.
- Produce a structured tool-call request or a user-facing response.
- Reconsider its next step after seeing tool results.

The model's output is a **proposal**, not proof that an action happened or that the result is correct. A tool call written by the model has no effect until the application decides whether and how to execute it.

## What the harness does

The **harness** is the runtime and application code that makes the agent operate as a controlled system. It typically:

- Builds the model request from system instructions, conversation state, retrieved context, and tool schemas.
- Runs the agent loop: sends requests, receives model output, executes approved tool calls, and returns observations.
- Validates tool names and arguments, checks identity and authorization, and enforces policy.
- Applies step, time, token, and cost limits; handles timeouts, retries, and loop detection.
- Manages state, persistence, retrieval, and what context is passed forward.
- Requires human approval for actions that cross a risk threshold.
- Verifies important outcomes, records audit logs, handles errors, and decides when to stop or escalate.

The exact boundary varies by system, but **execution authority and safety-critical enforcement should live in trusted application code**, not depend on the model obeying a prompt.

## Quick comparison

| Responsibility | Model | Harness |
|---|---|---|
| Understand a question | Interprets intent and ambiguity | Supplies context; asks for clarification when needed |
| Reason and propose a plan | Yes | No; may constrain or validate the plan |
| Generate a response | Drafts the response | Delivers it and may apply formatting or policy checks |
| Decide which tool may help | Proposes a tool call | Validates permissions and arguments, then executes or rejects it |
| Construct prompts | Consumes the prompt | Builds and owns the prompt and context assembly |
| Retrieve context | Interprets retrieved content | Orchestrates retrieval and supplies the results |
| Maintain persistent state | No guarantee; uses the state it is given | Stores, scopes, updates, and retrieves state |
| Enforce permissions | Cannot be trusted to enforce them alone | Owns authorization and policy enforcement |
| Retry failed operations | No guarantee; may suggest another attempt | Applies bounded retry and recovery rules |
| Checkpoint execution | No | Saves progress and manages resumable execution |
| Trace execution | No reliable guarantee | Records tool calls, observations, and outcomes |
| Evaluate output quality | Can critique or self-check its output | Runs evaluation, validation, and monitoring frameworks |

## A useful design rule

Use the model for **flexible judgment**; use the harness for **control and guarantees**. Keep exact calculations, permissions, input validation, irreversible actions, and business rules in deterministic services wherever practical. Let the model handle ambiguity or language-heavy reasoning, then validate its output before acting.

For example, in a refund assistant, the model can understand the request and summarize relevant evidence. The harness should authenticate the user, check the current refund policy and order state, enforce any amount limit, require approval when necessary, execute the refund through an authorized API, and verify the resulting transaction before reporting completion.

## Common mistake

A prompt saying “never issue an unauthorized refund” is not an authorization system. The model may misunderstand, hallucinate, or be influenced by untrusted content. The harness must enforce permissions and action boundaries even if the model requests something unsafe or out of scope.

## Practice

For an agent that edits files and runs tests, decide which parts belong to the model and which belong to the harness. Include tool permissions, patch validation, command limits, user approval, test execution, and how the system verifies that the change worked.
