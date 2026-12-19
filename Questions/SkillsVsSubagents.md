# Skills vs. Sub-agents

## Question

What is the difference between a skill and a sub-agent, and when should you use each?

## Answer

A **skill** is a reusable playbook: focused instructions, procedures, and supporting resources that an agent can apply to a task. A **sub-agent** is a separate assistant execution, typically with its own task context and instructions, that can work independently and return findings or results to a coordinating agent. Exact loading, isolation, and delegation behavior depends on the agent platform.

### Level 1: Specialized Instructions vs. Independent Execution

Use a **skill** when the current agent needs a specific procedure or set of guidelines to follow.

- **Example:** Apply the company code-review checklist while reviewing a change.
- The skill guides how the agent performs the work; it does not, by itself, create a separate worker.

Use a **sub-agent** when you need work performed independently, separately, or in parallel.

- **Example:** Have a reviewer independently inspect a change while the main agent implements a feature.
- The sub-agent performs its assigned task and reports its result to the main agent.

### Level 2: Context and Task Size

A sub-agent can be useful for broad, noisy exploration—for example, tracing a bug across a large codebase. Delegating that investigation can keep the main agent's working context focused, depending on how the platform handles sub-agent context and returned results.

A skill is a better fit for lightweight guidance, established procedures, or examples that the current task needs. If the needed instructions are small, keeping the work in one execution can avoid unnecessary handoffs.

### Level 3: Cost, Latency, and Handoffs

A skill usually adds guidance to an existing agent workflow. It can avoid the extra orchestration and handoff involved in delegation, though the skill's instructions and resources still consume context when loaded.

A sub-agent may add setup, model usage, latency, and coordination overhead. Its separate context can also omit details unless the task is framed carefully; the main agent must review and integrate its returned result. The actual cost and latency depend on the platform and model configuration.

Skills and sub-agents are **not mutually exclusive**. A sub-agent can use a skill while doing isolated work—for example, a dedicated code-review agent can follow the team's review playbook.

## Quick Decision Guide

| Need | Prefer |
|---|---|
| Give the current agent a reusable procedure or checklist | Skill |
| Have another assistant investigate or execute an independent task | Sub-agent |
| Split work that can proceed in parallel | Sub-agent, with clear task boundaries |
| Apply the same guidelines during delegated work | Skill used by the sub-agent, if the platform supports it |

## Key Takeaway

Choose a **skill** to shape how an agent does work; choose a **sub-agent** to delegate work to another execution. Use both when independent work needs consistent specialized guidance.
