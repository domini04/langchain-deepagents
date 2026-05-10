# Deep Agents Learning Path

> Decisions:
> - **Pinned version:** `deepagents==0.5.6` (latest as of May 2026, requires Python ≥3.11)
> - **Academy course dropped** — redundant with from-scratch notebooks
> - **Approach:** light concept pass → straight to implementation

---

## Phase 1 — Concepts (read-only, no code)

Goal: understand *what makes Deep Agents different* and the v0.5 architecture before writing anything.

| Order | Resource | Why |
|---|---|---|
| 1 | [Harrison Chase — "Deep Agents"](https://www.langchain.com/blog/deep-agents) (Jul 2025) | Founding motivation. The 4 pillars: planning, subagents, filesystem, detailed prompts. |
| 2 | [Official Overview](https://docs.langchain.com/oss/python/deepagents/overview) | Current primitives at a glance. |
| 3 | [Doubling Down on Deep Agents (v0.2)](https://www.langchain.com/blog/doubling-down-on-deepagents) (Oct 2025) | Pluggable backends — the model that v0.5 still uses. |
| 4 | [Context Management for Deep Agents](https://www.langchain.com/blog/context-management-for-deepagents) (Jan 2026) | Auto-compression behavior we'd otherwise hit by surprise. |
| 5 | [Deep Agents v0.5](https://www.langchain.com/blog/deep-agents-v0-5) (Apr 2026) | Async subagents + multimodal FS — what's in our pinned version. |

**Estimated time:** ~1.5 hrs reading.

**Deliverable:** none — when you finish, you should be able to answer:
- What does `create_deep_agent` give you that `create_agent` doesn't?
- What is the virtual filesystem and why does it exist?
- What's a subagent vs a tool?
- When does the harness auto-compress context?

---

## Phase 2 — Implementation

Skip the from-scratch notebooks unless conceptual understanding feels shaky after Phase 1. Go straight to building.

### 2a. Project setup

- `uv init` (or `python -m venv`), pin `deepagents==0.5.6`, set `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`.
- Reference docs we'll keep open while building:
  - [Quickstart](https://docs.langchain.com/oss/python/deepagents/quickstart)
  - [Subagents](https://docs.langchain.com/oss/python/deepagents/subagents)
  - [Backends](https://docs.langchain.com/oss/python/deepagents/backends)
  - [Long-Term Memory](https://docs.langchain.com/oss/python/deepagents/long-term-memory)
  - [API Reference](https://reference.langchain.com/python/deepagents)

### 2b. Build target — to be defined

Decide the actual project we want to build. Once chosen, hand-pick 1–2 closest examples from [`langchain-ai/deepagents/examples/`](https://github.com/langchain-ai/deepagents/tree/main/examples) and read them end-to-end before starting:

| If our goal is… | Read this example |
|---|---|
| Research / investigation agent | `deep_research` |
| Writing / content generation | `content-builder-agent` |
| Database querying | `text-to-sql-agent` |
| MCP server integration | `deploy-mcp-docs-agent` |
| Multi-tool orchestration | `deploy-gtm-agent` |
| Parallel work / async patterns | `async-subagent-server` |
| Looping / self-correcting | `ralph_mode` |
| Skills + parallel | `repl_swarm` |

### 2c. Topic deep-dives (read on-demand, not upfront)

Pull these only when you hit the topic in implementation:

- **Skills** → [official Skills doc](https://docs.langchain.com/oss/python/langchain/multi-agent/skills) + [A B Vijay Kumar SKILL.md article](https://abvijaykumar.medium.com/building-deep-agents-skill-md-with-langchain-074176c66dec)
- **Middleware** → [Agent Middleware blog (Sep 2025)](https://www.langchain.com/blog/agent-middleware) → [Debal B middleware article](https://medium.com/data-science-collective/building-deep-agents-with-langchain-1-0s-middleware-architecture-7fdbb3e47123) (cross-check against current API)
- **HITL** → [Human-in-the-Loop doc](https://docs.langchain.com/oss/python/deepagents/human-in-the-loop)
- **Sandboxes** → [Execute Code with Sandboxes](https://www.langchain.com/blog/execute-code-with-sandboxes-for-deepagents)
- **Evals/debugging** → [Evaluating Deep Agents](https://www.langchain.com/blog/evaluating-deep-agents-our-learnings) + [Debugging with LangSmith](https://www.langchain.com/blog/debugging-deep-agents-with-langsmith)

---

## Discarded from the path

- LangChain Academy course — redundant with notebooks/docs
- `deep-agents-from-scratch` notebooks — keep as **fallback** if Phase 1 leaves us shaky; otherwise skip
- All ~Skim community tutorials — covered by official docs
- v0.5 async subagents deep-dive — only if our project needs parallel delegation

---

## Next decision required from user

**What are we building?** Pick a concrete project goal so we can:
1. Select the right `examples/` reference
2. Scope which primitives we need (subagents? skills? memory? MCP?)
3. Move into Phase 2.
