# You Changed One Line of a Prompt. What Did You Break?

A one-line prompt edit can change more than the wording it targets. It may affect instruction priority, output structure, refusal behavior, tool choice, evidence use, or how edge cases are handled. Treat prompts as versioned application code.

## What can regress?

- **Behavior:** The model may become more verbose, less cautious, or more likely to guess.
- **Format:** A downstream parser may fail if a JSON field, delimiter, or required phrase changes.
- **Tool use:** The model may call a tool too often, too rarely, or with invalid arguments.
- **Grounding and safety:** New wording may weaken evidence requirements or override an important boundary.
- **Cost and latency:** More reasoning or tool calls can increase tokens and response time.
- **Consistency:** A change can help one scenario while harming another or increasing variation across runs.

## A prompt-change workflow

1. **State the intended behavior change.** Describe what should improve and what must remain unchanged.
2. **Keep a baseline.** Save the old prompt, model/version, parameters, tools, and representative outputs.
3. **Run a regression suite.** Include normal cases, edge cases, unanswerable requests, adversarial inputs, malformed inputs, and tool failures.
4. **Check the whole contract.** Validate schema, citations, policy compliance, tool selection and arguments, escalation, latency, and cost—not just whether the response “sounds better.”
5. **Compare and inspect failures.** Use task-specific metrics and human review. For stochastic outputs, run multiple trials where practical.
6. **Roll out gradually.** Version prompts, canary the change, monitor production signals, and keep a rollback path.

## Useful evaluation slices

- Correctness and completeness
- Grounded claims and citation validity
- Required format/schema validity
- Correct tool use and successful task completion
- Refusal and escalation behavior
- Safety and privacy constraints
- Latency, token use, and cost

A prompt change is successful only if it improves the intended behavior without unacceptable regressions elsewhere. Keep a change log that links each prompt version to its evaluation results.

## Practice

Before and after a prompt edit, run the same fixed test set. For every changed result, label whether it was an intended improvement, a harmless variation, or a regression—and add important regressions to the suite.
