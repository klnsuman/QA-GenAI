# Tool Calling Is Not Tool Execution: What Actually Happens?

**A tool call is a request from the model. Tool execution is an action performed by the application or harness.** They are connected, but they are not the same event.

## What the model returned

For example, a framework may represent a model response like this:

```python
AIMessage(
    content="",
    tool_calls=[
        {
            "name": "search_icd_guidelines",
            "args": {
                "code": "E11.21",
                "query": "diabetic nephropathy guidelines",
            },
        }
    ],
)
```

This says the model **requests** that `search_icd_guidelines` be called with those arguments. At this point, the message itself has **not** connected to Chroma, run a similarity search, retrieved documents, or verified any result. It is a structured proposal—not evidence that the operation occurred.

## The execution sequence

1. **Model generates a tool-call request.** It selects a tool from those exposed to it and supplies arguments.
2. **Harness validates the request.** It checks that the tool is allowlisted, the arguments match the expected schema, the operation is authorized, and applicable policies and limits are satisfied.
3. **Harness executes the tool.** The harness dispatches the request to the registered Python function, service, or external API. The tool implementation performs the actual work—for example, querying Chroma or another retrieval system.
4. **Tool returns an observation.** The result or error is packaged as a tool result, often represented by a `ToolMessage` in frameworks such as LangChain.
5. **Harness sends the observation back to the model.** The model receives the result in a follow-up invocation as part of the conversation state.
6. **Model reasons again.** It may request another tool, ask the user a question, or produce a final answer. The harness continues the loop or stops according to its rules.

**Reason → request tool → validate and execute → observe → reason again.**

## Where structured output fits

**Structured output** and **tool calling** can both use schemas, but they serve different purposes:

| Mechanism | Purpose | Does it execute an action? |
|---|---|---|
| Structured output | Return data in a required shape, such as a JSON object matching a schema | No; it returns data for the caller to consume |
| Tool calling | Request that an available operation be invoked, with a tool name and arguments | Not by itself; the harness must validate and dispatch the request |

For example, a model can return structured output describing a candidate diagnosis for another component to review. A tool call instead requests that a named search function run. In either case, schema-valid output does **not** prove that the content is correct or authorized; the application must validate what matters.

## Responsibility split

- **Model:** Interprets the task and proposes a tool name and arguments.
- **Harness:** Exposes tools, validates and authorizes requests, dispatches approved calls, handles failures and limits, and returns observations to the model.
- **Tool implementation:** Performs the actual operation and returns its result.

A prompt can describe when a tool should be used, but a prompt is **not** a permission boundary. Enforce access controls and safety-critical rules in the harness or trusted service.

## Common misconception

Seeing a tool call in an `AIMessage` means the model **asked** for the tool. It does not mean the tool ran, data was retrieved, or the result was checked. To confirm execution, inspect the harness/tool trace and the returned observation.
