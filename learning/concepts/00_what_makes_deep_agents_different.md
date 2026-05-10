# What Makes Deep Agents Different

> Read this *before* opening notebook `00`. ~15-minute read. No code.
> Synthesized from Harrison Chase's founding post (Jul 2025), "Doubling Down on Deep Agents" (Oct 2025), and the v0.5 release post (Apr 2026).

---

## The "shallow agent" problem

The simplest possible agent is an LLM in a `while` loop calling tools. You already know this — it's `create_agent` in LangChain, or any ReAct implementation. It works fine for single-tool tasks ("look up the weather", "search the docs") but it falls apart when the task requires:

- **Many steps** (10+, sometimes 100+)
- **Long-running coherent work** (a research report, a code change spanning files, a multi-system orchestration)
- **A lot of intermediate state** that doesn't all fit in the message history without bloating the context window
- **Specialized sub-tasks** that benefit from their own focused prompt and tool set

Harrison Chase observed that the agents people *actually find impressive* — Claude Code, Manus, Cursor, OpenAI's Deep Research — all share the same handful of patterns on top of the basic loop:

1. **A planning tool** the model can call to draft and revise a plan
2. **A filesystem** (real or virtual) the model uses as scratch space
3. **Subagents** for delegated, scoped sub-tasks
4. **Detailed system prompts** that teach the model how to use all of the above

These four patterns turn a shallow tool-caller into something that can stay coherent over long tasks. They're not new ideas — but they're all reimplemented from scratch in every project. **Deep Agents bundles them as a reusable harness.**

## What Deep Agents *is*

> "An agent harness."

Not a new agent framework competing with LangChain. Not a layer on top of an existing agent. It's a peer to `create_agent` — a different harness around the same underlying tool-calling loop, with the four patterns built in.

The output is a `CompiledStateGraph` — exactly the same object type LangChain's `create_agent` returns. The runtime is LangGraph. The tool definitions are LangChain `@tool`s. Everything you know about checkpointers, streaming, human-in-the-loop, state, and persistence still applies.

What's new is what comes pre-wired:

| Primitive | What you get out of the box |
|---|---|
| **Planning** | A built-in `write_todos` tool. The model uses it to plan multi-step work. |
| **Virtual filesystem** | `ls`, `read_file`, `write_file`, `edit_file` tools backed by agent state (or a real backend, see below). The model dumps intermediate work to "files" instead of message history. |
| **Subagents** | A built-in general-purpose subagent + a `task` tool to delegate. Custom subagents (focused tools/prompts) are dicts. Whole LangGraph subgraphs can be passed as compiled subagents. |
| **Skills** | Markdown files (`SKILL.md`) loaded via `SkillsMiddleware`. The agent sees skill *metadata* upfront and loads full content only when needed (progressive disclosure). |
| **Middleware** | `before_model` / `after_model` / `modify_model_request` hooks. Used internally for context management; you can add your own. |
| **Detailed system prompts** | The harness comes with a battle-tested base prompt teaching the model to use all the above. You append your domain prompt; you don't replace it. |

## v0.2 — Pluggable backends (Oct 2025)

Originally the virtual filesystem only lived in agent state — fast, ephemeral, scoped to one run. v0.2 made it pluggable:

- **`StateBackend`** (default) — files live in agent state. Ephemeral, fast, no I/O.
- **`FilesystemBackend`** — files persist on real disk under a root directory. Survives restarts. Use for skills, drafts, anything you want to keep.
- **`StoreBackend`** — files live in a LangGraph `Store` (e.g. `InMemoryStore`, `PostgresStore`). Persistent, shareable across threads/users via namespaces. The vehicle for **long-term memory**.
- **`CompositeBackend`** — route different path prefixes to different backends. e.g. `/skills/` → store, `/scratch/` → state, `/output/` → real disk.

This is the part that links Deep Agents' filesystem to LangGraph's persistence story. Long-term memory in Deep Agents *is* a filesystem operation against a `StoreBackend`.

The same release added automatic context compression (more on this below) and clarified the relationship to LangChain/LangGraph: Deep Agents is on top of LangGraph, peer to LangChain agents, and uses the LangChain `@tool` ecosystem.

## Context management (Jan 2026)

Long agents fill the context window. Deep Agents handles this with three layered techniques, all automatic:

1. **Large tool-result offloading** — if a tool returns more than ~20k tokens, the result is written to the virtual filesystem and replaced in the message history with a short pointer. The model can `read_file` if it actually needs the content later.
2. **Large input truncation** — when total context approaches ~85% of the model's window, older content gets truncated.
3. **Summarization fallback** — as a last resort, conversation history is summarized via `SummarizationToolMiddleware`.

You don't need to wire any of this. It's on by default. **But you should know it exists**, because if you see "the agent forgot something" or "the agent suddenly read a file it had already seen," that's why.

## v0.5 — Async subagents + multimodal FS (Apr 2026)

This is the version we're pinning. Two big changes:

**Async subagents.** Previously `task` (the delegation tool) blocked until the subagent finished. v0.5 adds five new tools (`start_task`, `check_task`, `update_task`, `cancel_task`, `list_tasks`) that allow the supervisor to launch subagents in parallel, keep talking to the user, and collect results when ready. Built on the **Agent Protocol** (an open standard), so subagents can run on a separate server and use different models. Relevant only if your project benefits from parallelism — we'll defer this until we know.

**Multimodal filesystem.** The virtual FS now handles PDFs, audio, video, and image files automatically. The agent detects the type by extension and passes the content to the model with the right MIME type (assuming the model supports multimodal input).

## Mental model: how the pieces fit

Picture a chef in a kitchen:

- The **agent** is the chef.
- **Tools** are the chef's knives, pans, ingredients.
- The **filesystem** is the prep counter — anything that doesn't fit in the chef's hands goes there.
- **Subagents** are sous-chefs. Each one has their own station and toolkit.
- **Skills** are recipe cards. The chef knows they exist (sees titles), reads one when they need it.
- **Middleware** are kitchen rules — what gets cleaned up, what gets logged, what gets put away when the counter is full.
- The **planning tool** is the order ticket — the chef writes down what's coming and crosses items off as they cook.

Vanilla `create_agent` is a chef with hands and a stove. Deep Agents is the same chef with a counter, sous-chefs, recipe cards, and a discipline for cleaning the counter automatically.

## Where this *won't* help you

- **One-shot tasks** ("classify this email"). The harness's overhead is dead weight.
- **Latency-sensitive paths.** Planning + filesystem operations add tokens and time. A simple `create_agent` call is faster.
- **Tasks where you've already engineered a tight workflow.** If you already have a working LangGraph state machine with custom routing, Deep Agents doesn't replace it — but you can plug your graph in as a `CompiledSubAgent`.

## What to take into the notebooks

By the end of this primer, you should be able to answer:

1. *Why does the harness include a virtual filesystem?* (Context offloading; long tasks need scratch space.)
2. *What's the difference between a tool and a subagent?* (A tool returns a value; a subagent runs its own tool-calling loop with its own prompt and toolset.)
3. *What's a backend?* (The storage implementation behind the virtual filesystem — state, real FS, or LangGraph Store.)
4. *What's a skill?* (A `SKILL.md` file the agent can discover and read on demand. Cheaper than putting everything in the system prompt.)
5. *What does middleware do?* (Hooks before/after each model call. The harness uses it for context compression; you can use it for guardrails, logging, prompt mods.)

If those are clear, open `00_setup_and_orientation.ipynb`.

---

## Reference

- [Deep Agents — Harrison Chase, Jul 2025](https://www.langchain.com/blog/deep-agents)
- [Doubling Down on Deep Agents (v0.2) — Oct 2025](https://www.langchain.com/blog/doubling-down-on-deepagents)
- [Context Management for Deep Agents — Jan 2026](https://www.langchain.com/blog/context-management-for-deepagents)
- [Deep Agents v0.5 — Apr 2026](https://www.langchain.com/blog/deep-agents-v0-5)
- [Official Overview](https://docs.langchain.com/oss/python/deepagents/overview)
