# Evaluating AI Agents

[DeepLearning.AI course](https://learn.deeplearning.ai/courses/evaluating-ai-agents/)

A short introduction to tracing what an agent did, checking its decisions and results, and comparing changes through experiments.

## Lesson notes

For each lesson, write down the main idea, one example, and any open questions.

### What is an agent?

An AI agent is software that uses a language model to decide what action to take on a user’s behalf. The lesson breaks this into three parts:

- **Reasoning.** Work out what the user needs.
- **Routing.** Choose the right tool or skill.
- **Action.** Run the tool, call an API, or execute code.

### Evaluate each step

If you build an agent that has a workflow defined in multiple steps, check the quality of each step’s output. This helps you find where a problem began.

### Two layers of evaluation

- **LLM model evaluation.** Test the model on a task, such as generating code. Benchmarks help compare models.
- **LLM system evaluation.** Test the whole app on realistic user requests. Check whether it chose the right tool, used the right inputs, and gave an accurate final answer.

### Software tests and agent evals

- **Software tests** often check a specific result for a fixed input, such as whether a function returns the expected value.
- **Agent evals** check whether the agent met clear criteria. The same request can lead to different answers or tool calls, and more than one path can succeed.

Use examples from real usage to build your eval set. Rerun the same cases after prompt or code changes to catch regressions.

### Common system evaluations

- **Hallucinations.** Are the claims supported by the available evidence?
- **Retrieval relevance.** Did the system find information relevant to the question?
- **Q&A on retrieved data.** Did it use that information to answer correctly?
- **Toxicity.** Does the output contain harmful or abusive language?
- **Summarization.** Did it preserve the key points accurately?
- **Code quality.** Does the generated code work, and is it easy to read?

### Evaluation tools and methods

- **Trace instrumentation.** Record the steps an agent takes, including tool calls.
- **Eval runner.** Run the same checks across a set of examples.
- **Datasets.** Collect example inputs and, where useful, expected results.
- **Human feedback.** Ask people to judge the agent’s behavior or responses.
- **Prompt playground.** Try prompt changes and compare their outputs.
