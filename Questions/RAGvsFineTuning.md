# RAG vs. Fine-Tuning

## Level 1: The Basics

- **Retrieval-Augmented Generation (RAG)** retrieves relevant external information at answer time.
- **Fine-tuning** adapts a model by training it further, changing its weights to improve its behavior on a task or domain.
- If an application depends on frequently changing information, RAG is often a sensible starting point because you can update the knowledge base without retraining the model.
- If you want a model to consistently behave in a particular way or perform a specialized task, fine-tuning may be appropriate.

## Level 2: Trade-offs and Combining Approaches

A strong answer should explain how both approaches can fail:

- **RAG:** Retrieval may return irrelevant, incomplete, or outdated information. The knowledge base and retrieval pipeline need to be maintained.
- **Fine-tuning:** It can teach specialized behavior, but it requires high-quality examples. When the desired behavior changes, you may need new training data and another training run, increasing maintenance costs.
- **They are not mutually exclusive.** For example, a customer assistant could use RAG to answer questions from current product documentation and fine-tuning to follow a consistent support style or workflow.

## Level 3: When to Consider Fine-Tuning

Fine-tuning should usually not be the first option. Consider it when:

- You have a specific, recurring failure pattern you want to address.
- You have enough high-quality, representative examples.
- You have a baseline and can measure whether fine-tuning improves it.

Poor or narrow training data can make a model perform well on the examples it saw but poorly on new, unseen inputs.

---

## Is RAG Needed with a 1M-Token Context Window?

*Notes dated Saturday, December 5, 2026, at 9:02 PM*

### Level 1: The Basic Choice

- **Use RAG** to retrieve a small set of relevant chunks for a focused question. This can avoid sending an entire collection of documents to the model.
- **Use long context** when you need to synthesize information across many documents or reason about the collection as a whole—provided the full input fits within the model's actual context limit.
- For a large source, estimate its token count with the tokenizer for the specific model. Page count alone is not enough: layout, tables, language, and formatting can change the token count. Also leave room for instructions, the question, and the model's answer.

### Level 2: Trade-Offs and Cost

- A long-context approach can avoid building an index and retrieval pipeline, but repeatedly sending thousands of document tokens can increase cost and latency.
- RAG can reduce the amount of text sent per question, but it requires indexing and retrieval, and it can miss useful evidence if the right passages are not retrieved.
- If the same document prefix is sent repeatedly, **prompt caching** may reduce the cost of processing that repeated prefix when the model provider supports caching. Keep the stable document content at the start of the prompt and put the changing question after it. Caching is a cost optimization; it does not, by itself, make answers more accurate.

### Level 3: Validate Long-Context Performance

A large context window is a capacity limit, not a guarantee that the model will reliably use every part of a long input. Models can overlook relevant details, including information buried in the middle of a document—a behavior often called the **lost-in-the-middle problem**.

Build an evaluation set with questions whose answers are located in different sections (including early, middle, and late sections). Compare long-context and RAG approaches on answer quality, evidence coverage, latency, and cost. Choose based on measured performance for your documents and questions, rather than context-window size alone.
