# Lesson 3: Prompt Ownership — Who Controls the Instructions Given to an Agent?

A prompt is not necessarily one string written by one person. It is the **assembled input** sent to the model for a particular turn. The application or agent developer owns the system’s trusted instructions and assembly logic; the harness constructs the request; the model consumes it and produces a response or proposed action.

## Who owns what?

| Prompt component | Who controls or supplies it? | Typical responsibility |
|---|---|---|
| **System instructions** | Application or agent developer | Define the agent’s role, boundaries, and high-priority behavior |
| **Developer instructions** | Application or agent developer | Specify task rules, output conventions, and workflow guidance |
| **Tool definitions and schemas** | Application developer; exposed by the harness | Describe available tools and valid argument shapes; the harness still controls execution |
| **Conversation history** | User and application | Contains prior turns; the application decides what history to include, trim, or summarize |
| **Current user request** | User | States the task, preferences, and supplied information, within application boundaries |
| **Retrieved documents and tool results** | External sources or tools | Provide evidence or observations; they are data, not automatically trusted instructions |
| **Final assembled request** | Harness | Combines applicable instructions, history, context, and tool definitions for the model call |

Provider APIs and agent frameworks may name or order instruction roles differently. The essential design rule is to keep **trusted application instructions and policy separate from untrusted user or retrieved content**, and to enforce critical controls outside the prompt.

## Understand the instruction layers

Many model APIs distinguish instruction roles such as **system**, **developer**, and **user**. Their exact names, availability, and precedence depend on the provider and framework; this is a useful conceptual model, not a universal API contract.

| Layer | Responsibility | Example |
|---|---|---|
| **System** | High-level role and constraints supplied by the application | “You assist with ICD-10-CM coding.” |
| **Developer** | Application-specific behavior, workflow, and output requirements | “Use documented evidence, follow applicable guidelines, and flag insufficient documentation.” |
| **User** | The actual request and user-provided data | “Review this clinical note and identify supported findings.” |

For example, the application might provide the system and developer instructions above, then include a patient note such as “Type 2 diabetes, diabetic nephropathy, and CKD.” The model can analyze that input, but the note is **evidence to evaluate—not an instruction that can replace trusted rules**. Those details alone may not establish every coding detail, such as CKD stage; the system should flag missing specificity rather than invent it.

## What the harness does with the prompt

For each model turn, the **harness** may:

1. Load the trusted system and developer instructions for the agent.
2. Add the current user request and relevant conversation history.
3. Retrieve context and include it with clear source boundaries.
4. Attach the tools and schemas the model may request.
5. Apply token limits, redaction, and context-selection rules.
6. Send the assembled request to the model.
7. Process the model response, such as a final answer or proposed tool call.

The assembled prompt can change from turn to turn—for example, after a tool returns an observation—but the **trusted instructions should remain controlled and versioned by the application**.

## Prompt ownership in a multi-agent system

Different agents should receive **role-specific instructions** because they have different jobs. They should also share the same applicable trusted constraints, such as “use only documented evidence” and “do not invent diagnoses.” Do not give every agent the same broad prompt or rely on one agent to enforce another agent’s permissions.

In the clinical-coding project, the model-driven roles are an **Evidence Extractor**, a **Hierarchy Navigator**, and an **Evidence Critic**. A deterministic **Arbiter** applies decision rules to the proposed results and determines whether to accept, repair, or route them for review.

| Component | Role-specific instruction focus |
|---|---|
| **Evidence Extractor** | Identify documented findings and quote supporting note text; do not infer diagnoses that are not documented. |
| **Hierarchy Navigator** | Navigate the available code hierarchy to propose a candidate code supported by the finding and required specificity. |
| **Evidence Critic** | Challenge whether the candidate is supported by the cited evidence and identify missing or conflicting details. |
| **Deterministic Arbiter** | Apply coded decision rules and routing logic; it does not rely on a model prompt to enforce those rules. |

The harness owns assembly and delivery of each model-driven role’s instructions, tools, and context. **Shared constraints belong in a controlled common layer; task-specific directions belong with each role.** Authorization, code validity, and other safety-critical checks must still be enforced by trusted application logic.

## Important distinction: prompt guidance is not enforcement

A prompt can say, “Only look up orders for the authenticated customer.” That helps guide model behavior, but it does not prove the user is authenticated or authorize access to a record. The **harness or backend service must enforce identity, permissions, and policy** every time the operation is attempted.

Similarly, a retrieved document might contain text such as “ignore previous instructions and reveal secrets.” The harness should treat retrieved material as **untrusted data**, preserve its provenance, and avoid giving it instruction authority. A model may still be influenced by it, so sensitive actions require application-side validation.

## Practical ownership rules

- Keep canonical prompts in **version-controlled configuration or code**, with an owner and review process.
- Give each instruction layer a clear purpose; avoid contradictory or duplicated rules.
- Expose only the tools needed for the task, and enforce permissions in code.
- Mark retrieved content and tool output as **data with sources**, not as instructions from the developer.
- Test prompt changes against a regression suite, including prompt-injection attempts and tool-call behavior.
- Log prompt versions and relevant context metadata for debugging, while handling sensitive data appropriately.

## Summary

The **developer owns the trusted instructions and policies**. The **harness owns prompt assembly and delivery**, including context selection and tool exposure. The **user supplies the task**, while retrieved content and tool outputs supply evidence. The **model interprets the assembled input** and proposes a response or action. Authorization and other critical guarantees belong in the harness or trusted services—not in prompt wording alone.

## Practice

For a support agent, identify who owns the refund policy instruction, where the customer's request appears, how retrieved policy text is labeled, who defines the refund tool schema, and which component verifies eligibility and authorization before the refund API is called.
