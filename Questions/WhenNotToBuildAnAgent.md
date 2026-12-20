# When Should You *Not* Build an Agent?

Do not build an agent just because a task involves an LLM or multiple steps. An agent adds value when the system must make meaningful run-time choices—such as choosing tools, gathering information iteratively, or adapting its plan—and those choices cannot be handled reliably with a simpler design.

## Prefer something simpler when

- **The steps are fixed and predictable.** Use a function, chain, or deterministic workflow instead of asking a model to choose every next step.
- **A rule or ordinary software already solves the task.** Use code for exact calculations, validation, permissions, routing, and other deterministic decisions.
- **The task is a one-shot response.** A direct model call may be enough if it needs no tools, iterative investigation, or state.
- **The cost of a wrong action is high.** Avoid autonomous actions where errors could cause financial, legal, safety, privacy, or irreversible consequences unless strong controls and human approvals are in place.
- **You cannot verify success.** If the result has no reliable checks, logs, or measurable acceptance criteria, it will be difficult to know whether the agent actually completed the task.
- **The required tools or data are not trustworthy or available.** An agent cannot compensate for missing information, unreliable integrations, or unclear authorization.
- **You do not have a way to evaluate and monitor it.** Without representative tests, operational monitoring, and a fallback path, added autonomy is hard to manage responsibly.

## A practical decision test

Ask:

1. Does the task require choices at run time that a fixed workflow cannot reasonably cover?
2. Do those choices improve outcomes enough to justify added latency, cost, complexity, and variability?
3. Can the agent be restricted to the minimum tools and permissions it needs?
4. Can important outputs and actions be checked, and can the system stop or hand off when uncertain?
5. Can you test realistic success cases, edge cases, and failure modes before deployment?

If the first answer is **no**, start with a function, chain, or workflow. If the others are **no**, first improve the controls, evaluation, or integration—or keep the task human-led.

## Use the least autonomy that works

A good design can combine approaches: deterministic code for rules and side effects, a workflow for known branches and approvals, and a bounded agent only for an open-ended step. For example, an agent can research support evidence, while a workflow validates eligibility and requires approval before issuing a refund.

The goal is not to maximize autonomy. It is to solve the problem reliably with the simplest system that meets the need.
