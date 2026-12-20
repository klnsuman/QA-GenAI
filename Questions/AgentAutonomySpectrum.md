# The Agent Autonomy Spectrum: Where Should Your Agent Sit?

**Autonomy is a design choice, not a feature to maximize.** Give an agent only the decision-making freedom needed for its task, and keep stronger controls around higher-impact actions.

## A practical spectrum

| Level | Mode | What the system does | Example |
|---|---|---|---|
| **0 — Assist** | Suggest only | The model explains, drafts, or recommends; a person decides and acts. | Draft a reply for a support representative to review. |
| **1 — Human-approved actions** | Prepare, then confirm | The agent gathers information and proposes a specific action; a person approves before it executes. | Check refund eligibility and request confirmation before issuing the refund. |
| **2 — Bounded autonomy** | Act within clear rules | The agent may perform low-risk, reversible actions within explicit limits and escalate exceptions. | Update a ticket category or send a routine status update under policy. |
| **3 — High autonomy** | Plan and act across steps | The agent selects tools and sequences actions toward a goal, with monitoring, limits, and recovery controls. | Investigate an incident by collecting diagnostics and opening a change request, but not deploying a production fix. |

These levels are a useful design aid, not a universal standard. A system can use different autonomy levels for different actions in the same task.

## Where should your agent sit?

Start at the **lowest autonomy level that meets the user need**. Consider:

- **Impact of error:** Could a mistake cause financial loss, safety issues, privacy exposure, legal consequences, or irreversible changes?
- **Reversibility:** Can the action be undone reliably, and is the recovery cost acceptable?
- **Uncertainty:** Are inputs, evidence, and tool results dependable, or are ambiguous cases common?
- **Verification:** Can the system check that the intended result really happened?
- **Authorization:** Is the agent acting for an authenticated user with permission for this exact action?
- **Operational maturity:** Do you have evaluations, logging, monitoring, rate limits, incident response, and a human fallback?

When **impact or uncertainty is high**, keep the agent at assist or approval-required levels. Increase autonomy only for actions that are **well-defined, bounded, and verifiable**.

## A practical rollout

1. Begin in **assist or shadow mode** and compare recommendations with the existing process.
2. Evaluate representative cases, including edge cases, tool failures, and adversarial inputs.
3. Allow **human-approved execution** for actions the agent handles reliably but that still carry meaningful risk.
4. Automate only narrow, low-risk actions with explicit limits, audit logs, and a reliable undo or recovery path.
5. Expand scope gradually based on measured results, and provide a way to pause or roll back the automation.

## Example: customer refunds

An agent can autonomously **look up an order** and summarize the current policy. It can **recommend** a refund after checking eligibility. Issuing the refund may require **user confirmation** or remain with an employee, depending on amount, policy, and business risk. An exception—such as conflicting records or a disputed transaction—should **escalate rather than improvise**.

The key principle: **grant autonomy per action, not as a blanket property of the agent.** Keep permissions narrow, enforce limits in application code, and verify outcomes before reporting completion.

## Practice

For an agent that schedules meetings, identify which actions can be automatic (such as finding available times), which should require approval (such as sending an invitation to external attendees), and which should be escalated. Explain your choices based on impact, reversibility, and verification.
