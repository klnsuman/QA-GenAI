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
