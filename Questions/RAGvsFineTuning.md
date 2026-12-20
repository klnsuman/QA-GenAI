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

## Practice Questions

1. **A company’s product catalog changes every day. Would you use RAG or fine-tuning to keep answers current, and why?**
2. **A model has access to the right documents but regularly ignores the required response format. Which approach might help, and what would you measure?**
3. **What are two ways a RAG system can give a wrong answer even when the language model itself is capable?**
4. **Give an example where combining RAG and fine-tuning makes sense. What role would each approach play?**
5. **What evidence would you gather before deciding to fine-tune a model rather than improve its prompts or retrieval pipeline?**
