# How Is an Agent Different from a Chain and a Workflow?

These terms describe different ways of organizing model-driven work. They are sometimes used inconsistently, but a useful distinction is **who or what determines the next step**.

## Chain

A **chain** is a sequence of steps connected in a predetermined order. The output of one step becomes the input to the next, and the same basic path runs for each request.

**Example:** Retrieve documents → summarize them → format an answer.

- **Strength:** Predictable, straightforward to test, and easy to debug.
- **Limitation:** It follows the prescribed path, so it may not adapt well when a step fails or the input needs a different approach.

## Workflow

A **workflow** is a predefined process. It can include branches, loops, parallel steps, waits for people or external events, and calls to models or agents. The developer defines the overall structure and decision points, even if a model helps make a decision within that structure.

**Example:** Classify a support ticket → if it is about billing, call the billing service → if key details are missing, ask the user → then respond.

- **Strength:** Provides control, visibility, and auditable paths for processes with known requirements.
- **Limitation:** Its structure and allowed transitions must be designed in advance; unforeseen cases need a fallback or human escalation.

## Agent

An **agent** uses a model to choose actions at run time based on its goal and what it has observed so far. It may choose tools, gather more information, revise its plan, and decide when to stop. In practice, agents operate within boundaries set by the application, such as allowed tools, step limits, budgets, and approval requirements.

**Example:** Given a bug report, an agent examines the code, runs relevant tests, proposes a fix, and checks whether the tests pass—stopping or escalating if it reaches its limits.

- **Strength:** Can adapt to open-ended tasks where the exact sequence of steps is difficult to specify ahead of time.
- **Limitation:** It is less predictable and can make poor choices or repeat itself, so it needs guardrails, monitoring, and verification.

## Quick comparison

| Approach | Who determines the next step? | Typical use |
|---|---|---|
| Chain | The developer, through a fixed sequence | Predictable transformations |
| Workflow | The developer, through a defined graph; models may decide within bounded steps | Processes with known branches, approvals, or integrations |
| Agent | The model at run time, within application-defined limits | Tasks that need flexible, goal-directed decisions |

## How they fit together

These are not mutually exclusive categories. A workflow may contain a chain for a predictable transformation and an agent for one step that requires flexible investigation. The workflow can then validate the agent's result, request approval, or route exceptions to a person.

A practical design rule is to use the **most constrained approach that reliably handles the task**. Prefer a chain when the steps are fixed, a workflow when the process has known branches, and an agent when meaningful choices cannot be scripted in advance. Add autonomy gradually, with permissions and checks proportional to the risk.

## Practice

For a customer-support request that may need an order lookup, a refund eligibility check, and user confirmation, decide which parts should be fixed workflow steps and whether any part genuinely needs agent autonomy. Explain how you would handle missing information and prevent an unapproved refund.
