# Week 02 – ReAct: Reasoning and Acting in Language Models

## Learning Resources

- **Title:** ReAct: Synergizing Reasoning and Acting in Language Models
- **Author / Organization:** Shunyu Yao and Yuan Cao, Google Research (Brain Team)
- **Published:** November 8, 2022
- **Source:** https://research.google/blog/react-synergizing-reasoning-and-acting-in-language-models/

---

## 1. Concepts

### 1.1 The problem: two approaches that each fall short

- **Reasoning only (chain-of-thought, CoT):** the model writes out reasoning steps before answering. It works well for arithmetic, common sense and symbolic tasks. But it uses only the model's internal knowledge. It is not connected to the outside world, so it cannot check facts or update what it knows, which can lead to hallucination.
- **Acting only:** the model maps what it sees (text) to actions, such as in text games, web navigation or robotics. But it does not reason about the high-level goal and does not keep a working memory for long tasks.

### 1.2 ReAct

ReAct (Reason + Act) makes the model produce **reasoning and actions in an interleaved way**. The two help each other:

- **Reason to act:** reasoning creates, maintains and adjusts the high-level plan for acting.
- **Act to reason:** acting on an external environment (for example Wikipedia) brings new information into the reasoning.

### 1.3 Thought, Action, Observation

| Part | What it does |
|---|---|
| **Thought** (reasoning trace) | Does not touch the environment. It only updates the model's own context with useful information to support future reasoning and acting. |
| **Action** | Interacts with the external environment (for example a search, or moving in a room). |
| **Observation** | The feedback that comes back from the environment after an action. |

### 1.4 Kinds of useful thoughts

- Breaking a goal into an action plan
- Adding common-sense knowledge relevant to the task
- Picking the important parts out of an observation
- Tracking progress while following the plan
- Handling exceptions by changing the plan

### 1.5 ReAct prompting

- A frozen model (PaLM-540B) is given a few examples in the prompt (few-shot) that show the thoughts and actions for a task. No training is needed.
- Actions depend on the task (for example "search" for question answering, "go to" for room navigation).
- For tasks where reasoning matters most, thoughts and actions alternate at every step.
- For tasks with many actions, thoughts appear only at the most important points (sparse reasoning), and the model decides when to think and when to act.

### 1.6 ReAct fine-tuning

To avoid expensive human-written examples, the large prompted model generates trajectories. Only the successful ones are used to fine-tune smaller models (PaLM-8B and 62B).

### 1.7 Human in the loop

A human inspector can edit ReAct's thoughts. In the example, replacing a hallucinated thought with a hint changed the agent's behavior and it completed the task. This makes ReAct easier to understand, debug and control, and it opens new ways for humans and machines to work together.

---

## 2. Key Learnings

- Reasoning and acting work better together than alone: reasoning decides what to look for, and acting brings in facts that correct the reasoning.
- Thoughts do not change the world, they change the model's context. Actions change the world and return observations.
- ReAct is not always better than CoT, but combining them gave the best results.
- Readable thoughts make agents easier to debug, and a human can fix a bad thought to correct behavior.
- ReAct works by prompting a frozen model with a few examples, and smaller models can be fine-tuned on successful trajectories.

---

## 3. References

- Yao, S., Cao, Y. *ReAct: Synergizing Reasoning and Acting in Language Models.* Google Research Blog, 2022. https://research.google/blog/react-synergizing-reasoning-and-acting-in-language-models/
- *ReAct: Synergizing Reasoning and Acting in Language Models* (research paper, linked from the blog). https://arxiv.org/pdf/2210.03629.pdf

---

> **Note:** These notes are based only on my own understanding of the blog. They may have mistakes or miss details, so please refer to the original blog and paper for the complete and accurate version.
