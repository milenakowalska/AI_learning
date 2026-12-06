# Evaluating and Improving Agentic Applications

[DeepLearning.AI course](https://learn.deeplearning.ai/courses/evaluating-and-improving-agentic-applications)

## Lesson notes

### Why evals matter

Use unit tests for deterministic code. The same input under the same conditions should give the same result. For an agent, also evaluate how it works toward the goal and whether it meets the user's needs.

- **Behavior varies.** The same request can lead to different answers or actions. One passing run gives little evidence of reliability.
- **Mistakes can look like success.** An agent can complete a task while skipping a product check or making up a claim. Inspect what it did along the way.
- **Users ask in unexpected ways.** A key detail may be buried in a long request or emerge in a follow-up. Include examples that reflect real use.

Start by inspecting a few runs. Then check answers and actions against clear criteria across realistic cases and repeated runs. Use what fails to decide whether to change the instructions, model, or tools, then rerun the evals to see if the change helped.

### The evaluation process

1. **Observe.** Define what the agent should do, then compare its actual behavior with those expectations. If a customer asks for a warm jacket without giving a size, decide whether the agent should ask for the size or suggest options first. Several answers can be acceptable. A failure may reveal unclear instructions or a case where the agent ignored clear ones.
2. **Benchmark.** Build a test set from past failures and everyday tasks the agent handles well. Write a **rubric** that says what to check, what evidence you need, and what counts as a pass or fail. If a result is hard to judge, clarify the rule or gather the missing evidence.
3. **Evaluate.** A human can review the agent’s answers and actions. Use code for explicit checks, such as whether a jacket is in stock in the requested size. Use an **LLM judge** for checks that need interpretation, such as whether the jacket suits winter camping. Compare automated judgments with human reviews before relying on them. Track pass rates by requirement across repeated runs. You can run checks in Python or use a platform like Phoenix.
4. **Improve.** Investigate frequent or serious failures before changing the agent. Compare the old and new versions using the same test cases, criteria, and evaluators. A **regression** is when something that worked before gets worse. Check both versions against your requirements before deciding whether to keep the change.

After deployment, monitor real use and add newly discovered problems to the test set.

### Traces and spans

A **trace** brings together the recorded steps from one agent run. A **span** records one operation, including when it started and ended. The root span covers the whole request. Model calls and tool calls appear as spans nested under it.

- **Tool-call span.** Shows the arguments sent to the tool and what it returned.
- **Model-call span.** Shows what the model received and what it returned, such as a reply or a request to call a tool.

**Instrumentation** records these spans. In this course, Phoenix collects them and lets you inspect their order, inputs, outputs, and duration. A missing span may mean the operation was never recorded. Check what your instrumentation covers before concluding the agent skipped a step.

**Example.** If the agent says a refund went through, check the refund tool’s output in the trace. If the tool reported failure, you can see that the final reply contradicted the tool result.

A conversation can have several runs. A shared session ID links their traces.

