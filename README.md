# QA-GenAI

A collection of GenAI questions and answers, organized by topic.

## RAG and Knowledge Systems

| Question | Answer |
|---|---|
| How do **RAG** and **fine-tuning** differ, and when should each be used? | [Read the answer](Questions/RAGvsFineTuning.md) |
| Is **RAG** needed when a model has a **1M-token context window**? | [Read the answer](Questions/RAGvsLongContext.md) |
| How do **bi-encoders** and **cross-encoders** differ in retrieval and reranking? | [Read the answer](Questions/BiEncodersVsCrossEncoders.md) |
| Why did a support bot invent a refund policy, and how can it be fixed? | [Read the answer](Questions/WhyDidTheBotInventARefundPolicy.md) |
| How do you debug a RAG bot that confidently answers from the wrong document? | [Read the answer](Questions/DebuggingConfidentWrongDocRAG.md) |

## Agent Design and Workflows

| Question | Answer |
|---|---|
| What are 20 important **AI agent concepts**, and why do they matter? | [Read the answer](Questions/Question20AiAgentsConcepts.md) |
| What does a **canonical single-agent architecture** look like? | [Read the answer](Questions/CanonicalSingleAgentArchitecture.md) |
| How is an **agent** different from a **chain** and a **workflow**? | [Read the answer](Questions/AgentVsChainVsWorkflow.md) |
| How do you choose an agent’s **autonomy level**? | [Read the answer](Questions/AgentAutonomySpectrum.md) |
| What is the **core agent loop**, and when should an agent stop? | [Read the answer](Questions/CoreAgentLoopAndStopConditions.md) |
| When should you **not** build an agent? | [Read the answer](Questions/WhenNotToBuildAnAgent.md) |
| What is the difference between **skills** and **sub-agents**, and when should each be used? | [Read the answer](Questions/SkillsVsSubagents.md) |
| How should you redesign a support agent that mixes up orders, refunds, and delivery? | [Read the answer](Questions/RedesignMixedSupportAgent.md) |
| How can flight, hotel, and budget agents collaborate on a trip plan? | [Read the answer](Questions/CollaborativeTripPlannerAgents.md) |

## Evaluation and Reliability

| Question | Answer |
|---|---|
| What do common **AI evaluation** terms mean, and how are they used? | [Read the answer](Questions/AIEvaluationTerminologies.md) |
| What can a one-line prompt change break, and how should it be tested? | [Read the answer](Questions/PromptChangeRegressionTesting.md) |
| Is 99% accuracy enough to trust a fraud model? | [Read the answer](Questions/Is99PercentFraudAccuracyGood.md) |

## Harness and Patterns

| Question | Answer |
|---|---|
| What belongs to the **model** versus the **harness** in an agent? | [Read the answer](Questions/ModelVsAgentHarness.md) |
| Why is **tool calling** not the same as **tool execution**? | [Read the answer](Questions/ToolCallingVsToolExecution.md) |
| **Prompt ownership:** who controls the instructions given to an agent? | [Read the answer](Questions/PromptOwnershipInAgents.md) |
| How should an agent use a **prompt registry** for dynamic prompt construction? | [Read the answer](Questions/DynamicPromptConstruction.md) |
| What are 10 common **software design patterns**, and when should they be used? | [Read the answer](Questions/Question10SoftwareDesignPatterns.md) |

## Engineering and Operations

| Question | Answer |
|---|---|
| Why might an **AI agent cost more after midnight**, and can **prompt caching** explain it? | [Read the answer](Questions/WhyAIAgentCostsMoreAfterMidnight.md) |

## Contributing

Add new question-and-answer documents to the `Questions/` directory and include a link to each one in the table above.
