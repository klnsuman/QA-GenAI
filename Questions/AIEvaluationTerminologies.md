# AI Evaluation Terminologies

## Question

What do these 10 common AI evaluation terms mean, and how do they help assess an AI system or agent?

## Answer

AI evaluation combines curated test data, automated measurements, expert review, and observations from real usage. No single metric captures overall quality; choose measures that match the system's risks and intended tasks.

### 1. Golden Dataset

A **golden dataset** is a curated set of representative test cases with trusted expected answers, labels, or outcomes. It is used as a stable reference for measuring quality over time.

**Example:** For a support assistant, cases might include questions about returns, shipping, and account security, each with a reviewed answer or required evidence.

**Good practice:** Include realistic, difficult, and edge cases; document how labels were decided; control access to prevent test leakage; and update the set deliberately as requirements change.

### 2. LLM as a Judge

An **LLM as a judge** uses a language model to score or compare generated responses against a rubric—for example, relevance, completeness, or style.

**Good practice:** Give the judge clear criteria and evidence, test its scores against human judgments, and watch for position, verbosity, or other biases. Use deterministic checks or human review for consequential decisions; a judge score is an estimate, not ground truth.

### 3. Trajectory Evaluation

**Trajectory evaluation** assesses the sequence of steps an agent took, not just its final answer. It can examine planning, tool selection, intermediate reasoning artifacts that are safe to inspect, recovery behavior, and whether the agent followed constraints.

**Example:** A research agent may produce a correct summary, but its trajectory could reveal that it used an unapproved source or skipped a required verification step.

### 4. Tool Call Accuracy

**Tool call accuracy** measures whether the agent selected the appropriate tool and supplied valid, correctly scoped arguments for the task. Depending on the evaluation, it may also check whether the tool result was interpreted correctly.

**Example:** For a request to check an order, evaluate whether the agent called the order-lookup tool with the correct order identifier rather than an unrelated or modifying tool.

### 5. Task Completion Rate

**Task completion rate** is the proportion of evaluated tasks that satisfy their defined success conditions. The denominator and completion criteria should be explicit; attempted actions or a confident final message do not automatically count as success.

**Example:** If 82 out of 100 tasks meet all required outcome checks, the observed completion rate is 82% for that test set.

### 6. Faithfulness

**Faithfulness** measures whether an answer is supported by the provided context, retrieved sources, or tool evidence, rather than introducing unsupported claims. In retrieval-based systems, it is often evaluated alongside answer relevance and source coverage.

**Good practice:** Check claims against cited evidence, distinguish missing evidence from contradictory evidence, and assess faithfulness separately from whether the answer sounds plausible.

### 7. SME Calibration

**SME calibration** is the process of aligning evaluations with the judgments of **subject-matter experts (SMEs)**. Experts review examples, clarify ambiguous criteria, and help validate human or automated graders.

**Example:** If reviewers disagree on what counts as a complete medical-policy answer, SMEs can refine the rubric and adjudicate a shared sample before large-scale scoring.

### 8. Regression Testing

**Regression testing** reruns a known evaluation suite after a model, prompt, tool, retrieval system, or policy changes. It detects quality regressions and can also confirm that targeted improvements did not break other behaviors.

**Good practice:** Keep representative cases versioned, compare results against a baseline, and set thresholds for important dimensions rather than relying only on one average score.

### 9. Production Trace Evaluation

**Production trace evaluation** analyzes records of real system interactions—such as inputs, tool calls, outputs, errors, and timing—to discover failures and measure behavior under real conditions.

**Good practice:** Redact or minimize personal and sensitive data, enforce access controls and retention limits, and sample traces responsibly. Production traces reveal real usage patterns but do not replace controlled tests.

### 10. Multi-turn Evaluation

**Multi-turn evaluation** tests conversations across multiple messages, checking whether the system preserves relevant context, follows evolving instructions, resolves references, and recovers from misunderstandings without forgetting constraints.

**Example:** A test can begin with a user's preferences, add a follow-up that refers to an earlier item, and then check that the assistant uses the right preference while respecting current instructions.

## Putting the Terms Together

A practical evaluation cycle might use a golden dataset to run regression tests, SME-calibrated rubrics to guide an LLM judge, and separate checks for task completion, faithfulness, tool-call accuracy, and agent trajectories. Multi-turn tests cover conversation behavior, while privacy-protected production traces help identify new cases to add to future evaluations.

## Key Takeaway

Define success before measuring it. Combine outcome metrics with evidence, process, expert, and real-world checks—and review failures rather than treating a single score as proof that an AI system is reliable.
