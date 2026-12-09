# Week 03 – LLM Powered Autonomous Agents

## Learning Resources

- **Title:** LLM Powered Autonomous Agents
- **Author / Organization:** Lilian Weng (Lil'Log)
- **Published:** June 23, 2023
- **Source:** https://lilianweng.github.io/posts/2023-06-23-agent/

---

## 1. Concepts

### 1.1 Agent system overview

In an LLM-powered agent, the LLM works as the **brain**, and three main components support it:

1. **Planning:** deciding what to do and how, for a task.
2. **Memory:** keeping information, both short term and long term.
3. **Tool use:** calling external tools and APIs for things the model cannot do itself.

### 1.2 Planning

**Task decomposition**
- **Chain of thought (CoT):** the model is told to think step by step. It uses more computation at test time to break a hard task into smaller, simpler steps, and it makes the model's thinking visible.
- **Tree of Thoughts:** extends CoT by creating several possible thoughts at each step, forming a tree. The tree is searched (breadth-first or depth-first) and each state is evaluated.
- **LLM+P:** the LLM translates the problem into PDDL, an external classical planner creates the plan, and the LLM translates the plan back into natural language.

**Self-reflection**
- The agent criticizes its own past actions, learns from mistakes and refines future steps. It matters for real tasks where trial and error is unavoidable.
- **ReAct:** combines reasoning and acting by adding language (thoughts) to the action space, in a Thought, Action, Observation format. (Covered in detail in [Week 02](./Week-02.md).)
- **Reflexion:** a heuristic checks whether a run is inefficient (takes too long without success) or hallucinating (repeating the same action with the same observation). The agent then writes a reflection on what went wrong, and up to three reflections are kept in working memory as context for later attempts.
- **Chain of Hindsight:** the model is shown a sequence of its past outputs with feedback, so it learns to produce better ones.

### 1.3 Memory

Human memory types, and what each corresponds to in an agent:

| Human memory | Description | Agent equivalent |
|---|---|---|
| **Sensory** | Earliest stage, impressions from the senses that last only a few seconds | Embeddings of raw inputs (text, images, other types) |
| **Short-term / working** | What we are currently aware of and need for reasoning. Small capacity (about 7 items) and short duration (20-30 seconds) | In-context learning, limited by the model's context window |
| **Long-term** | Lasts from days to decades, with almost unlimited capacity | External vector store with fast retrieval |

Long-term memory has two kinds:
- **Explicit (declarative):** facts and events that can be consciously recalled.
- **Implicit (procedural):** unconscious skills that are performed automatically, like riding a bike.

### 1.4 Maximum Inner Product Search (MIPS)

- External memory helps with the limited context length. Information is converted to embeddings and stored in a vector database that supports fast maximum inner product search.
- Exact search is too slow at scale, so **approximate nearest neighbors (ANN)** is used. It returns approximately the top-k results, trading a little accuracy for a big speed-up. ANN is the general approach, and the following are algorithms for it:

| Algorithm | How it works |
|---|---|
| **LSH** (Locality-Sensitive Hashing) | A hash function puts similar inputs into the same bucket with high probability. There are far fewer buckets than inputs. |
| **ANNOY** (Approximate Nearest Neighbors Oh Yeah) | Builds many independent random binary trees. Each non-leaf node splits the space in half, and each leaf holds one data point. A query goes down each tree toward the half closest to it, and the results from all trees are aggregated. |
| **HNSW** (Hierarchical Navigable Small World) | Based on small-world networks, where any node can be reached in a few steps. It has hierarchical layers: the bottom layer has the actual data points and the layers above give shortcuts. Search starts at a random node in the top layer and moves toward the target. When it cannot get closer, it drops to the next layer. Moves in upper layers cover large distances, and moves in lower layers refine the result. |
| **FAISS** | Assumes data points in high-dimensional space form clusters. It uses vector quantization: first a coarse search to find candidate clusters, then a finer search inside them. |
| **ScaNN** | Uses anisotropic vector quantization, which keeps the inner product with the query as close as possible to the original, instead of just picking the nearest centroid. |

### 1.5 Tool use

Tools extend an LLM beyond what is stored in its weights, which are hard to change after pretraining. Examples are current information, code execution and access to private data sources.

**MRKL**
- A neuro-symbolic architecture. The LLM works as a **router** that sends each request to the most suitable expert module. Modules can be neural models or symbolic tools (calculator, currency converter, weather API).
- In their experiment, an LLM was fine-tuned to call a calculator. The calculator was reliable, but the LLM often failed to extract the right numbers from *verbal* math problems, so these were harder than explicitly stated ones.
- Lesson: external tools work well, but knowing **when and how** to use them is crucial, and this depends on the LLM's ability.

**HuggingGPT**
- ChatGPT acts as the task planner. It selects models from Hugging Face based on their descriptions and summarizes the results.
- Four stages:
  1. **Task planning:** the LLM works as the brain and parses the request into tasks, each with a type, an ID, dependencies and arguments.
  2. **Model selection:** the LLM chooses an expert model for each task, as a multiple-choice question. Candidates are filtered by task type because the context is limited.
  3. **Task execution:** the expert models run the tasks and the results are logged.
  4. **Response generation:** the LLM summarizes the results for the user.
- Challenges: efficiency (many LLM and model calls are slow), the need for a long context window, and stability of the LLM outputs and external services.

**API-Bank**
- A benchmark for tool-augmented LLMs, with 53 tools, 264 annotated dialogues and 568 API calls.
- The LLM makes decisions at each step: whether an API call is needed, which API to call (and adjusting inputs if needed), and how to respond based on the result.
- Three levels:
  - **Level 1: call the API.** Given an API's description, decide whether to call it, call it correctly and respond to the result.
  - **Level 2: retrieve the API.** Search for possible APIs that may solve the request and learn how to use them by reading their documentation.
  - **Level 3: plan beyond retrieve and call.** For unclear, complex requests (for example booking a trip), the model may need to call multiple APIs.

---

## 2. Key Learnings

- An LLM agent is an LLM (the brain) plus planning, memory and tool use.
- Planning means breaking tasks down (CoT and its extensions) and reflecting on past actions to improve.
- Agent memory mirrors human memory: embeddings for sensory, the context window for short-term, and an external vector store for long-term.
- Fast retrieval from a vector store depends on approximate nearest neighbor algorithms, which trade a little accuracy for a lot of speed.
- Tools extend what a model can do, but the model must know when and how to use them.

---

## 3. References

- Weng, L. *LLM Powered Autonomous Agents.* Lil'Log, June 2023. https://lilianweng.github.io/posts/2023-06-23-agent/

---

> **Note:** These notes are based only on my own understanding of the blog. They may have mistakes or miss details, so please refer to the original blog for the complete and accurate version.
