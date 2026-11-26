# Week 01 – Agentic AI Fundamentals

## Learning Resources

- **Title:** Building Effective Agents
- **Author / Organization:** Anthropic (Engineering blog)
- **Source:** https://www.anthropic.com/engineering/building-effective-agents

---

## 1. Concepts

### 1.1 Workflows vs Agents

The article groups both under the term **agentic systems**. The difference is who controls the flow of the task.

- **Workflow:** LLMs and tools are connected through paths that are defined in code beforehand. The developer decides the order of the steps.
- **Agent:** the LLM itself decides what to do next and which tools to use. It works in a loop: it takes an action, gets a result from the environment, and decides the next action. It stops when the task is complete, and a stopping condition (such as a maximum number of steps) is used to keep it under control. It can also ask a human for input when it is blocked.

### 1.2 Augmented LLM

The basic building block of all these systems: an LLM extended with **retrieval, tools and memory**. The model can generate its own search queries, choose the right tools, and decide what information to keep.

### 1.3 Workflow patterns

**Prompt chaining**
- The output of one LLM call becomes the input of the next.
- A **gate** (a programmatic check) can be added between steps to catch mistakes early.
- Used when a task can be split cleanly into fixed subtasks.
- Trade-off: more latency for higher accuracy.
- Example: write marketing copy, then translate it.

**Routing**
- An input is classified first, then sent to a specialized follow-up path (different prompt, tool or model).
- Used when there are distinct categories that are better handled separately.
- Example: customer support queries sorted into types, or easy questions sent to a small, cheap model and hard ones to a bigger model.

**Parallelization**
- Several LLM calls run at the same time and their outputs are combined by code. It has two forms:
  - **Sectioning:** a task is split into independent parts that run in parallel. Example: one call answers the user while another checks the request against safety rules.
  - **Voting:** the same task is run multiple times to get higher confidence. Example: several reviews of the same code looking for vulnerabilities.

**Orchestrator-workers**
- A central LLM breaks the task into subtasks, assigns them to worker LLMs, and then combines their results.
- Difference from parallelization: the subtasks are not fixed in advance. The orchestrator decides them at runtime based on the input.
- Used for complex tasks where the required subtasks cannot be predicted, such as coding changes that touch many files.

**Evaluator-optimizer**
- One LLM call generates a response and another gives evaluation and feedback, in a loop.
- Works well when there are clear evaluation criteria and when repeated revision actually improves the result.
- Example: literary translation, or complex searches that need multiple rounds.

### 1.4 Agents: when to use and when not to

- Use agents for open-ended problems where it is hard or impossible to predict the number of steps and a fixed path cannot be hard-coded.
- Agents cost more and are slower, and mistakes can build up over many steps, so they need a lot of testing in safe environments and proper guardrails.
- The article's main advice is to start simple. For many applications, a single LLM call with retrieval and in-context examples is already enough. Increase complexity only when it is truly needed.

### 1.5 Frameworks

Frameworks make it easy to start, but they add abstraction layers that can hide the actual prompts and responses and make debugging harder. The article suggests starting with direct API calls and using a framework only if I understand what it does underneath.

### 1.6 Three core principles for building agents

1. **Simplicity:** keep the design simple.
2. **Transparency:** show the agent's planning steps.
3. **Agent-Computer Interface (ACI):** design the tools carefully, with good documentation and thorough testing.

### 1.7 Tool design tips (ACI)

- Give the model enough tokens to think before it commits to an output.
- Keep the tool format close to text the model has seen naturally on the internet.
- Avoid formatting overhead, such as code inside JSON where everything needs escaping.
- Design tools so mistakes are harder to make. The article's example is using absolute file paths instead of relative ones.

---

## 2. Architecture

### Prompt chaining

```mermaid
flowchart LR
    A["Input"] --> B["LLM call 1"]
    B --> C{"Gate"}
    C -- "pass" --> D["LLM call 2"]
    C -- "fail" --> E["Stop or retry"]
    D --> F["Output"]
```

### Routing

```mermaid
flowchart LR
    A["Input"] --> R["Router LLM"]
    R --> H1["Handler 1"]
    R --> H2["Handler 2"]
    R --> H3["Handler 3"]
    H1 --> O["Output"]
    H2 --> O
    H3 --> O
```

### Parallelization

```mermaid
flowchart LR
    A["Input"] --> B["LLM A"]
    A --> C["LLM B"]
    A --> D["LLM C"]
    B --> E["Aggregate"]
    C --> E
    D --> E
    E --> F["Output"]
```

### Orchestrator-workers

```mermaid
flowchart LR
    A["Input"] --> O["Orchestrator LLM"]
    O --> W1["Worker 1"]
    O --> W2["Worker 2"]
    O --> W3["Worker N"]
    W1 --> S["Orchestrator combines results"]
    W2 --> S
    W3 --> S
    S --> F["Output"]
```

### Evaluator-optimizer

```mermaid
flowchart LR
    A["Task"] --> G["Generator LLM"]
    G --> E["Evaluator LLM"]
    E -- "feedback" --> G
    E -- "good enough" --> F["Output"]
```

### Agent

```mermaid
flowchart TD
    T["Task"] --> L["LLM decides next action"]
    L --> U["Use tool"]
    U --> R["Result from environment"]
    R --> L
    L -- "done" --> F["Final answer"]
    L -. "blocked" .-> H["Ask human"]
```

---

## 3. Key Learnings

- The difference between a workflow and an agent is who decides the flow: the code or the LLM.
- Start with the simplest solution and add complexity only when it is needed.
- Agents give flexibility but cost more, are slower, and need careful testing and guardrails.
- Tool design matters as much as prompt design.
- Frameworks should be used only with an understanding of what they do underneath.

---

## 4. References

- Anthropic. *Building Effective Agents.* https://www.anthropic.com/engineering/building-effective-agents

---

> **Note:** These notes are based only on my own understanding of the article. They may have mistakes or miss details, so please refer to the original article for the complete and accurate version.
