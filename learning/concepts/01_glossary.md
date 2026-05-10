# Deep Agents Glossary

Quick reference. Keep this open while working through notebooks.

---

**Agent harness** — A framework around the basic LLM-tool-calling loop that provides additional structure (planning, filesystem, subagents, prompts). Deep Agents is a harness; `create_agent` is a thinner harness; raw `while` loop is no harness.

**Backend** — The storage implementation behind the virtual filesystem. Four built-in: `StateBackend` (in agent state, default), `FilesystemBackend` (real disk), `StoreBackend` (LangGraph Store, for persistent/long-term memory), `CompositeBackend` (route by path prefix).

**`CompiledSubAgent`** — A subagent passed as an already-compiled LangGraph graph (anything `create_agent` or a custom `StateGraph.compile()` returns). Use when you need full LangGraph control over the subagent's flow.

**`CompiledStateGraph`** — The return type of `create_deep_agent` (and `create_agent`). The actual runnable LangGraph object. Has `.invoke`, `.stream`, `.astream`, etc.

**Context compression** — Automatic techniques (offloading, truncation, summarization) that prevent the context window from filling. On by default in Deep Agents.

**`create_deep_agent`** — The library's main entrypoint. Returns a `CompiledStateGraph`.

**Filesystem (virtual)** — The set of `ls`, `read_file`, `write_file`, `edit_file` tools the harness exposes to the model. Backed by whichever backend you configure.

**Harness** — See *agent harness*.

**HITL (Human-in-the-Loop)** — Pausing the agent for human approval/edit/rejection on specific tool calls. Configured via `interrupt_on={"tool_name": True}`. Requires a `checkpointer`.

**`init_chat_model`** — LangChain's provider-agnostic model loader. `init_chat_model("anthropic:claude-sonnet-4-6")` returns a `BaseChatModel`. Used in all our notebooks so providers can be swapped in one place.

**Long-term memory** — Persistence across threads/sessions/users. In Deep Agents, this is filesystem operations against a `StoreBackend` with namespace tuples.

**Middleware** — Hooks that run `before_model`, `after_model`, or `modify_model_request`. Used internally for context compression; user-extensible for guardrails, logging, prompt rewriting.

**Namespace (Store)** — Tuple key used to organize data in a LangGraph `Store`. e.g. `("memories", "user_123")`. Enables agent-scoped vs user-scoped vs org-scoped data.

**Permissions** — Declarative file-access rules (`FilesystemPermission`). Limit what the agent can read/write/edit on a real filesystem.

**Planning tool** — The built-in `write_todos` tool. Lets the model draft, update, and check off a multi-step plan visible in agent state.

**Primitive** — One of the foundational capabilities Deep Agents provides: planning, filesystem, subagents, skills, middleware, backends, memory.

**Progressive disclosure** — Skills design pattern: the model sees only skill metadata (titles + descriptions) by default, loads full content via the filesystem when relevant. Cheaper than stuffing everything in the system prompt.

**`SKILL.md`** — A Markdown file describing one capability. Has YAML frontmatter (name, description, etc.) and a body with instructions/examples. Lives in a directory the agent has access to.

**`SkillsMiddleware`** — Middleware that injects skill metadata into the system prompt and gives the model tools to load full skill content. Auto-included when you pass `skills=[...]` to `create_deep_agent`.

**Subagent** — A delegated agent the supervisor can spawn via the `task` tool. Three flavors:
- **Built-in general-purpose** — included by default; same model as supervisor; used for "go research this" delegation
- **Custom dict** (`SubAgent`) — `{"name", "description", "system_prompt", "tools", "model"}`. Most common.
- **`CompiledSubAgent`** — a pre-compiled LangGraph graph passed in directly.

**Supervisor** — The top-level agent in a multi-agent setup. The thing `create_deep_agent` returns when you give it `subagents=[...]`.

**`task` tool** — The built-in tool the supervisor uses to call a subagent. Sync (blocks until subagent finishes).

**v0.5 async subagent tools** — `start_task`, `check_task`, `update_task`, `cancel_task`, `list_tasks`. Non-blocking versions of `task`. Built on Agent Protocol.

**Virtual filesystem** — See *filesystem (virtual)*.

**`write_todos`** — The built-in planning tool. Reads/writes the `todos` field in agent state.

---

## Things this glossary deliberately *doesn't* define

These are upstream LangChain/LangGraph terms you already know:

- `BaseChatModel`, `@tool`, `ToolRuntime`, `MessagesState`
- `StateGraph`, nodes, edges, reducers, `START`, `END`
- `Checkpointer`, `InMemorySaver`, `MemorySaver`
- `BaseStore`, `InMemoryStore`
- `RunnableConfig`, `thread_id`
- `init_chat_model` provider strings (`anthropic:`, `openai:`, etc.)

If any of these are fuzzy, refresh from the LangChain/LangGraph docs before starting.
