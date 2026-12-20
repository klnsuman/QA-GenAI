# Your Bot Invented a Refund Policy That Does Not Exist. Why—and How Do You Fix It?

A support bot says, “You can return this item within 60 days,” but the approved policy says 30 days. This is a grounding failure: the model generated a plausible-sounding answer without reliable support from the authoritative source.

## Why it happens

- **No relevant policy was retrieved.** The answer may be absent from the knowledge base, poorly indexed, or missed by search.
- **The wrong source won.** An old draft, FAQ, or unrelated product policy may outrank the current approved policy.
- **The prompt rewards answering.** If the bot is told to be helpful but not told to abstain when evidence is missing, it may fill gaps from its learned patterns.
- **The evidence is ambiguous.** Conflicting versions, unclear dates, or missing product/region qualifiers can leave room for invention.
- **Retrieval and generation are not checked together.** A plausible response can pass unnoticed if evaluation checks fluency rather than policy fidelity.

## How to fix it

1. **Establish a source of truth.** Identify the approved policy, its owner, effective date, and applicable region/product. Remove or label superseded copies.
2. **Inspect retrieval.** For the exact user query, log the retrieved text, source IDs, ranks, scores, and metadata filters. Confirm that the current policy is present and ranked highly.
3. **Make evidence mandatory.** Require the answer to be supported by retrieved passages. If no passage supports the requested detail, the bot should say it cannot verify the policy and route the user to an approved channel.
4. **Return traceable citations.** Include a policy title or link and the applicable version/date so unsupported claims are easier to detect.
5. **Add a policy check.** For high-impact answers, validate key claims against structured policy fields or have a deterministic rule decide eligibility.
6. **Test both answer and abstention behavior.** Include questions with answerable policies, missing policies, outdated policies, and conflicting sources.

## Debugging checklist

- What exact text did the retriever return?
- Was it the approved, current version for this product and region?
- Did the answer introduce a number, exception, or condition absent from that text?
- Was the system allowed to answer without evidence?
- Can the bot reliably say “I can’t confirm that” on deliberately unanswerable questions?

The fix is not simply “tell the model not to hallucinate.” Repair the source data and retrieval path, constrain unsupported claims, and measure whether the system grounds or abstains correctly.

## Practice

Create a test set with policy questions whose answer is explicit, missing, and contradictory. Measure the rate of unsupported policy claims and the rate of correct abstentions before and after each change.
