# Why Does Your AI Agent Cost More After Midnight?

## Question

A usage-based AI agent becomes noticeably more expensive around midnight. Could prompt caching explain the increase, and what should you investigate or change?

## Short Answer

A date or other changing value near the beginning of a prompt can break an otherwise reusable cached prefix when it changes at midnight. Requests may then be billed as uncached input until a new prefix is cached. This is a plausible cause—not proof. Confirm it using provider cache-read and cache-write metrics, and also check for scheduled workloads, retries, traffic changes, and agent loops.

## How Prompt Caching Works

### 1. Conversations Are Usually Sent as Context

Many chat APIs are stateless at the request level: an application sends the relevant conversation history along with the new message. The application or provider may manage that history, but the model does not necessarily retain conversational state between independent requests.

### 2. Reuse Depends on a Matching Prefix

Prompt caching can reuse computation for a matching, cacheable prefix from an earlier request. The exact matching rules, cache boundaries, minimum prompt length, cache lifetime, and eligible content vary by provider and model. A change early in the cacheable prompt can invalidate reuse for the content that follows it.

## Why Costs Might Rise at Midnight

Imagine a system prompt is assembled like this:

1. Stable agent instructions
2. `Today's date: 2026-12-19`
3. Tool definitions and conversation history

When the date rolls over, the prompt prefix changes. If that difference occurs before the cached content, a request may miss the previous prefix and process more input as uncached tokens. Once the new prefix is eligible and cached, later matching requests may benefit again.

The cost impact depends on the provider's current pricing and cache behavior. At some providers and for some models, cached input can be substantially cheaper than ordinary input—for example, around one-tenth of the uncached input rate. A cache miss can therefore cost up to roughly ten times the cached-read price for those tokens. Separately, some providers charge a premium to **write** or create a cache entry; that write premium is not the same as the uncached-input price. Check the current model-specific pricing rather than assuming a universal 2–2.5× or 10× multiplier.

## A Strong Diagnostic Answer

> “Prompt caching is one plausible explanation. If a date is near the start of the cacheable prompt, changing it at midnight can invalidate the matching prefix, so requests temporarily pay for more uncached input. I would compare cache-read and cache-write tokens, uncached input tokens, and cost by hour. I would also check cache expiry and minimum-length requirements, scheduled jobs, traffic or context-length changes, retry storms, and runaway agent loops. If the date is not needed early, I would move it later in the prompt and measure whether cache hits improve.”

Treat the midnight timing as a clue, not a diagnosis: batch jobs, increased traffic, longer conversations, or retries may produce the same cost spike.

## Common Cache Breakers

- **Dynamic text near the beginning:** Dates, timestamps, per-user IDs, session IDs, or changing environment values can alter the early prefix.
- **Tool or schema changes:** Editing, reordering, or serializing tool definitions differently may change an early part of the request. The effect depends on how that provider constructs its cacheable prefix.
- **Model changes:** Caches are commonly scoped to a model or model configuration, so switching models may prevent reuse.
- **Non-deterministic serialization:** JSON object keys or other request data emitted in a different order can make otherwise equivalent content differ byte-for-byte, depending on the provider's matching rules.
- **Reordered examples or retrieved content:** Shuffling few-shot examples or retrieved chunks changes the prefix even when the same items are present.
- **Configuration changes:** In some models, settings such as reasoning effort may be encoded in or affect the cacheable request prefix. This is model- and provider-specific; do not assume a fixed token position.
- **Cache expiry or insufficient prompt length:** Providers may require a minimum number of tokens before caching and may expire entries after an idle period. Low traffic can therefore lead to misses even if the prompt itself did not change.

## Cost and Cache-Write Pricing

Distinguish these token categories in billing and telemetry:

- **Uncached input tokens:** Input processed without a cache read.
- **Cache-read tokens:** Previously cached input reused at the provider's cache-read rate.
- **Cache-write tokens:** Input used to create or refresh a cache entry, where separately priced by the provider.

A cache miss means lost reuse; it does not automatically mean a cache-write charge is applied. Some systems write eligible prefixes automatically, while others expose explicit cache controls. Price multipliers and retention options are provider- and model-specific and can change over time.

## Practical Best Practices

1. **Keep stable content first.** Put long-lived instructions and stable tool schemas before changing context, where the provider's API and caching rules allow it.
2. **Move dynamic values later.** Put dates, per-request IDs, and the current user question after reusable content unless the model needs them earlier.
3. **Keep request construction deterministic.** Use a consistent order for tools, schemas, examples, and other repeated material.
4. **Avoid unnecessary changes.** Do not reorder tools or examples between requests unless the change is intentional.
5. **Check eligibility and expiry.** Confirm the provider's minimum cacheable length, cache TTL, model scope, and cache-control settings for the deployed model.
6. **Measure rather than infer.** Chart cache-read, cache-write, and uncached input tokens alongside total tokens, requests, latency, and cost by hour.
7. **Investigate other midnight effects.** Inspect scheduled jobs, traffic, context growth, retries, tool failures, agent loops, and deployments or configuration changes.

## Key Takeaway

A midnight date change can break prompt-cache reuse if it changes an early part of the cacheable prefix. Verify the cause with token-level cache telemetry, account for provider-specific read and write pricing, and keep stable prompt content ahead of dynamic values where possible.
