# What Is the Core Agent Loop, and When Should an Agent Stop?

An **agent loop** lets a model choose an action, observe its result, and decide what to do next. The application provides the goal, tools, permissions, and limits; the model makes bounded decisions within them.

## The core loop

1. **Set the goal and constraints.** Define the task, success criteria, available tools, permissions, and limits.
2. **Check the current state.** Review the user request, previous steps, and any tool results so far.
3. **Choose the next step.** The model may provide an answer, call a tool, gather more information, ask a clarifying question, or hand off the task.
4. **Validate and execute.** The application checks that a requested action is permitted and that its arguments are valid, then runs the tool if allowed.
5. **Observe the result.** Return the tool output, error, or updated state to the model.
6. **Repeat or finish.** The model uses the observation to decide whether to take another step or stop. Verify important real-world outcomes before reporting success.

**In short:** goal → decide → act → observe → decide again.

## Stop conditions

An agent should stop when one of these conditions is met:

- **Verified success:** The requested outcome is achieved and checked—not merely attempted.
- **No action needed:** The agent can answer from available information without using tools.
- **Clarification needed:** Essential information is missing, so the agent asks the user rather than guessing.
- **Blocked or failed:** A tool or dependency failed, or required information is unavailable; report the blocker and possible next step.
- **Approval required:** The next action is consequential and must wait for user or human approval.
- **A safety or permission boundary is reached:** Do not continue with an unauthorized or disallowed action.
- **A resource limit is reached:** Stop at the maximum number of steps, time, tool calls, or budget, and report the partial result.
- **No progress or a loop is detected:** Stop repeating actions that are not advancing the task; recover or escalate.
- **The user cancels or the system interrupts:** Respect cancellation and stop further actions.

## Design the loop safely

- Define **success criteria** before starting, including how outcomes will be verified.
- Enforce **tool permissions**, **step limits**, and **cost/time budgets** in application code—not just in the prompt.
- Track actions and observations so the process is **auditable** and can detect repeated states.
- Make failures and partial completion explicit; do not claim success based only on the model's assertion.
- Use **human approval** for high-impact or irreversible actions.

## Example

For “find the cause of this test failure and fix it,” an agent might inspect the error, read relevant code, run a focused test, propose a patch, then rerun the test. It should stop when the expected test passes and the change is verified—or when it reaches a blocker, an approval boundary, or its configured limits.

## Practice

For an agent that can look up an order and issue a refund, identify its success criteria, which actions require confirmation, what should happen after a tool timeout, and the step or cost limit that prevents it from looping indefinitely.
