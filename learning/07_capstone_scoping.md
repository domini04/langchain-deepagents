# 07 — Capstone Scoping

> Read this **after** working through notebooks 00–06. We'll fill this file in together once you've decided what to build.

---

## The decision in front of you

Pick one concrete project. The choice determines:

1. Which 1–2 [`langchain-ai/deepagents/examples/`](https://github.com/langchain-ai/deepagents/tree/main/examples) projects we anchor on as reference implementations.
2. Which primitives are central vs incidental (e.g. SQL agent → tools heavy, light on subagents; research agent → subagents heavy, skills useful).
3. Which deferred topics we pull in (async subagents? sandboxes? evals? HITL?).

## Candidate project shapes (pick or propose your own)

| Shape | What you'd build | Best example to anchor on |
|---|---|---|
| **Research agent** | Multi-step web research → structured report with citations | `deep_research` |
| **Content / writing agent** | Drafts long-form content with researcher + editor subagents | `content-builder-agent` |
| **Database analyst** | Natural-language → SQL → results → narrative answer | `text-to-sql-agent` |
| **MCP-powered tool agent** | Pulls tools from one or more MCP servers (e.g. internal docs, GitHub) | `deploy-mcp-docs-agent` |
| **Multi-source orchestrator** | Coordinates many tools (CRM + chat + email-style) into one workflow | `deploy-gtm-agent` |
| **Looping / self-correcting agent** | Iterates with verification step until a goal is met | `ralph_mode` |
| **Parallel-work agent** | Many parallel sub-investigations (uses v0.5 async subagents) | `async-subagent-server` |
| **Skill-driven agent** | A small core agent that gains capabilities from a growing skill library | `repl_swarm` |

If none of these fit, describe the workflow you actually want to automate and we'll map it.

## Once you pick

Fill in the sections below and we'll proceed.

### 1. Project goal

> One paragraph. What does the agent do, who's the user, what's the input and output?

### 2. Inputs / outputs / tools

- **Input shape:** (free-text? structured? a URL?)
- **Output shape:** (markdown report? JSON? side-effect like an email/PR?)
- **External APIs / data sources:** (Tavily? a vector DB? your own service?)

### 3. Primitives we expect to use

Tick each that's load-bearing for this project:

- [ ] Planning (`write_todos`)
- [ ] Virtual filesystem (which backend?)
- [ ] Subagents (which kind — dict / compiled / async?)
- [ ] Skills
- [ ] Long-term memory
- [ ] Custom middleware (for what?)
- [ ] HITL interrupts (which tools require approval?)
- [ ] Sandbox execution (Runloop / Daytona / Modal / LangSmith Sandboxes?)

### 4. Anchored reference example(s)

Pick 1–2 from the table above. We'll read them end-to-end before writing our own code.

### 5. Milestones

Suggested capstone phases (we'll adjust):

1. **Skeleton** — `create_deep_agent` with the core tool(s) and a thin system prompt; runs end-to-end on one happy-path input.
2. **Subagents** — split into supervisor + 1–2 focused subagents; verify context isolation.
3. **Persistence / memory** — choose backend, wire long-term memory if applicable.
4. **Skills / middleware** — add what's needed; resist adding what isn't.
5. **Polish** — system prompt tightening, structured output if needed, basic eval loop (per the [Evaluating Deep Agents](https://www.langchain.com/blog/evaluating-deep-agents-our-learnings) post).

### 6. Out of scope (for the capstone)

> Be explicit. Anything you list here, we won't accidentally build.

---

## Reference

- [`examples/` directory (14 projects)](https://github.com/langchain-ai/deepagents/tree/main/examples)
- [Build a Deep Research Agent (official)](https://docs.langchain.com/oss/python/deepagents/deep-research)
- [Evaluating Deep Agents (Dec 2025)](https://www.langchain.com/blog/evaluating-deep-agents-our-learnings)
- [Debugging Deep Agents with LangSmith (Dec 2025)](https://www.langchain.com/blog/debugging-deep-agents-with-langsmith)
