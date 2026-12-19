# 20 Important AI Agent Concepts

## Question

What do these 20 concepts mean, and why do they matter when designing reliable and safe AI agents?

## Answer

### Reliability and Workflow Control

1. **Idempotency** — An operation is idempotent if repeating it has the same effect as doing it once. Idempotency keys help prevent duplicate actions, such as creating the same order twice after a retry.

2. **Durable execution** — A workflow saves its state so it can resume after a process restart, timeout, or infrastructure failure instead of losing all progress.

3. **Saga pattern** — A way to coordinate a multi-step operation across services. If a later step fails, the workflow runs compensating actions for earlier completed steps rather than relying on one global database transaction.

4. **Time-of-check to time-of-use (TOCTOU)** — A condition can change between the time it is checked and the time an action uses that check. Revalidate important conditions as close as possible to the action, especially for permissions and changing resources.

5. **Uncertain tool outcomes** — A timeout or lost response does not prove that a tool action failed; it may have succeeded without returning confirmation. Check the resulting state before retrying, and use idempotent operations where possible.

6. **Outcome verification** — Confirm that the intended real-world result occurred. A tool reporting success is not always enough; verify the resulting record, state, or user-visible outcome.

7. **Agent race conditions** — Concurrent agent tasks can read or change shared state in conflicting orders. Use appropriate coordination, such as transactions, locks, or version checks, and make conflict behavior explicit.

8. **Loop detection** — Detect repeated calls, plans, or states that are not making progress. Set step or time limits and stop, recover, or ask for help when a loop is detected.

9. **Handoff context filtering** — When passing work to another agent or person, include the context needed to continue—such as the goal, relevant evidence, completed steps, and constraints—while excluding unrelated or sensitive data.

10. **Compaction-induced constraint loss** — Summarizing a long conversation can accidentally drop important requirements or restrictions. Preserve critical constraints explicitly and check them again after summarization.

### Memory and Trust Boundaries

11. **Memory poisoning** — Incorrect or malicious content can be stored in an agent's persistent memory and influence future decisions. Validate what is saved, track its source, and scope memory to the appropriate user or task.

12. **Memory invalidation** — Stored information can become stale. Provide ways to update or remove obsolete memories, and invalidate dependent information when its source changes.

13. **Source provenance and authority** — Keep track of where information came from and how trustworthy or authoritative that source is. Distinguish user instructions, trusted system configuration, and untrusted retrieved content; make uncertainty and conflicts visible.

14. **Indirect prompt injection** — Untrusted content, such as a webpage or document, may contain text that tries to redirect an agent. Treat retrieved content as data rather than instructions, and apply policy and permission checks before acting on it.

15. **Confused deputy problem** — An agent with powerful permissions may be manipulated into using those permissions for the wrong requester or purpose. Bind authorization to the user, resource, and action; do not let untrusted content grant authority.

16. **Capability-based permissions** — Give an agent only the specific tools and permissions needed for its task. Narrow, explicit capabilities limit the impact of mistakes or manipulation.

### Evaluation and Completion

17. **LLM-as-judge bias** — A language model used to grade outputs may favor certain styles, positions, or its own preferences. Use a clear rubric, test the judge against human-reviewed examples, and combine automated scoring with independent checks.

18. **Counterfactual evaluation** — Compare what happened with a meaningful alternative—for example, a different tool choice or workflow—to estimate whether the agent's decision helped. Keep comparisons controlled and avoid attributing unrelated changes to the agent.

19. **Shadow mode** — Run an agent alongside the existing process without allowing it to make live changes. Compare its recommendations and performance with the baseline before granting it authority to act.

20. **Completion conditions** — Define what “done” means before a workflow starts. Include required outcomes and verification, not just steps attempted; specify when the agent should stop, report a blocker, or ask for human review.

## Summary

Reliable agents need more than good model responses. They need recoverable workflows, verified outcomes, controlled permissions, trustworthy memory and sources, and evaluations that test real behavior before deployment.