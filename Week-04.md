# Week 04 – Writing Effective Tools for Agents

## Learning Resources

- **Title:** Writing effective tools for agents — with agents
- **Author / Organization:** Anthropic (Engineering team)
- **Published:** September 11, 2025
- **Source:** https://www.anthropic.com/research/writing-tools-for-agents

---

## 1. Concepts

### 1.1 What is a tool?

- Normal software is a contract between **deterministic** systems: the same input always gives the same output (a weather function called with the same city behaves the same way every time).
- An agent is **non-deterministic**: given the same situation, it may call a tool, answer from its own knowledge, or ask a question first. It can also misunderstand a tool or hallucinate.
- So a tool is a new kind of software: a contract between deterministic systems and non-deterministic agents.
- This means tools and MCP servers should be designed **for agents**, not written like functions or APIs for other developers. Tools that suit agents also tend to be easy for humans to understand.

### 1.2 How to write tools: the process

The process is a loop: **build a prototype, run an evaluation, improve with the help of agents, and repeat.**

**Building a prototype**
- Build a quick version first, because it is hard to guess which tools agents will find easy to use.
- If Claude Code is used to write the tools, give it the documentation of the libraries and APIs involved (LLM-friendly docs are often available as `llms.txt` files).
- Wrap the tools in a local MCP server or a desktop extension to test them in Claude Code or the Claude Desktop app, or pass them directly into API calls for programmatic testing.
- Test them yourself, find the rough edges, and collect feedback from users.

**Running an evaluation**
- *Generating tasks:* create many tasks based on real-world use, with realistic data sources and services. Avoid over-simple "sandbox" tasks. Strong tasks may need several or even dozens of tool calls.
  - Strong example: schedule a meeting with a person, attach the notes from the last planning meeting, and reserve a room.
  - Weak example: schedule a meeting with one email address next week.
- *Verifying:* each task should have a checkable outcome. The checker can be an exact string comparison or Claude acting as a judge. It should not reject correct answers because of small differences such as formatting or wording. Expected tool calls can optionally be listed, but avoid overfitting to one strategy since there may be several valid ways.
- *Running:* run it in code with direct LLM API calls and a simple agent loop (a `while` loop alternating LLM calls and tool calls), one loop per task. Each evaluation agent gets one task and the tools.
- Ask the agent to output reasoning and feedback *before* its tool calls and answers. This can trigger chain-of-thought behavior and improve results. Interleaved thinking gives a similar effect.
- Metrics to collect besides accuracy: runtime of tool calls and tasks, total number of tool calls, token consumption, and tool errors.

**Analyzing results**
- Agents can point out problems such as contradictory descriptions, inefficient tools and confusing schemas. But what they leave out can matter more than what they say, because LLMs do not always say what they mean.
- Read the agents' reasoning and also the raw transcripts, including tool calls and responses.
- Use the metrics: many redundant calls suggest adjusting pagination or token limits, and many parameter errors suggest clearer descriptions or examples.
- Example from the blog: during the web search tool launch, Claude was adding the year to its queries, which hurt the results. Improving the tool description fixed it.

**Collaborating with agents**
- Put the combined evaluation transcripts into Claude Code. It can analyze them and refactor many tools at once while keeping descriptions and implementations consistent.
- Most of the blog's advice came from repeatedly improving Anthropic's internal tools this way.
- Held-out test sets were used to avoid overfitting. The Claude-optimized versions of internal Slack and Asana tools did better than the versions written by humans.

### 1.3 Principles for writing effective tools

**1. Choose the right tools**
- More tools do not always mean better results. A common mistake is wrapping every API endpoint as a tool.
- Agents have limited context, while computer memory is cheap. Example: a tool that returns *all* contacts forces the agent to read all of them. A `search_contacts` tool is better than `list_contacts`.
- Build a few thoughtful tools for high-impact workflows, and let a tool do several steps inside:
  - one `schedule_event` tool instead of separate list-users, list-events and create-event tools
  - `search_logs` (relevant lines with some context) instead of `read_logs`
  - `get_customer_context` instead of separate customer, transactions and notes tools
- Every tool needs a clear, distinct purpose. Too many or overlapping tools distract agents.

**2. Namespace your tools**
- Agents may have access to dozens of MCP servers and hundreds of tools. Overlapping or vague tools confuse them.
- Group related tools under common prefixes, by service (for example `asana_search`, `jira_search`) and by resource.
- Prefix vs suffix naming can change results, and the effect depends on the LLM, so decide using your own evaluation.
- Good names reduce the number of tools in context and move some of the work from the agent into the tool.

**3. Return meaningful context**
- Return only high-signal information. Prefer fields like name, image URL and file type over low-level technical identifiers like UUIDs and MIME types.
- Agents handle natural-language names better than cryptic IDs. Replacing UUIDs with meaningful names (or even simple 0-indexed IDs) improved retrieval precision and reduced hallucination.
- Sometimes the agent still needs technical IDs for the next tool call. A `response_format` parameter with values like concise and detailed lets the agent choose. In the blog's example, the detailed response used 206 tokens and the concise one 72 (about one-third).
- The response structure (XML, JSON, Markdown) also affects results. There is no single best choice, so test it, since models do better on formats similar to their training data.

**4. Make responses token-efficient**
- Use pagination, range selection, filtering and truncation, with sensible default values.
- Claude Code limits tool responses to 25,000 tokens by default.
- When truncating, tell the agent what to do next, for example to make several small, targeted searches instead of one broad one.
- Write error messages that clearly say what to fix, instead of opaque error codes or stack traces.

**5. Prompt-engineer tool descriptions**
- Descriptions and specs are loaded into the agent's context, so they strongly steer its behavior.
- Write them as if explaining the tool to a new team member: make implicit knowledge explicit (query formats, terminology, relationships between resources).
- Use clear parameter names (`user_id`, not `user`) and enforce inputs and outputs with strict data models.
- Small changes to descriptions can give big gains. Precise refinements to tool descriptions helped Claude Sonnet 3.5 reach state-of-the-art results on SWE-bench Verified.
- For MCP servers, tool annotations show which tools need open-world access or make destructive changes.

### 1.4 Looking ahead

Building tools for agents means moving from predictable, deterministic software habits to non-deterministic ones. Successful tools are clearly defined, use the agent's context carefully, can be combined in different workflows, and let agents solve real tasks naturally. The way agents interact with the world will keep changing (MCP updates, better LLMs), so an evaluation-driven approach keeps tools improving along with the models.

---

## 2. Key Learnings

- A tool is a contract between deterministic code and a non-deterministic agent, so design it for the agent.
- Build a prototype, evaluate it on realistic multi-step tasks, analyze transcripts, and repeat.
- Fewer, well-designed tools that handle whole workflows beat many thin API wrappers.
- Clear names, namespacing and meaningful, concise responses help agents choose and use tools correctly.
- Context is limited, so use pagination, filtering and truncation, and write helpful errors.
- Tool descriptions work like prompts, and small improvements can have a big effect.
- This is the same idea as the Agent-Computer Interface from Week 01: tools need the same design care as a user interface.

---

## 3. References

- Anthropic. *Writing effective tools for agents — with agents.* September 2025. https://www.anthropic.com/research/writing-tools-for-agents

---

> **Note:** These notes are based only on my own understanding of the blog. They may have mistakes or miss details, so please refer to the original blog for the complete and accurate version.
