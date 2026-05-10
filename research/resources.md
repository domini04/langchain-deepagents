# Deep Agents Learning Resources

> Compiled May 2026. All resources verified to resolve. Deep Agents launched July 2025; anything before that date does not exist for this library specifically.

---

## TL;DR — Top 5 Must-Read/Watch Resources

1. **`deep-agents-from-scratch` repo** (langchain-ai) — 5 progressive notebooks that rebuild the library bottom-up. The fastest path to understanding *why* each primitive exists.
2. **LangChain Blog: "Deep Agents"** (Harrison Chase, July 2025) — The canonical motivation post. Read this first to understand the design philosophy.
3. **LangChain Academy Course: Deep Agents** (free, 2 hrs, 7 modules) — Structured walkthrough from `create_deep_agent` through subagents with video.
4. **`deepagents/examples/` in the main repo** — 14 runnable projects spanning research, content, SQL, MCP, GTM orchestration, and async subagents. The best hands-on reference.
5. **LangChain Blog: "Deep Agents v0.5"** (April 2026) — Covers async subagents and multimodal filesystem; the most architecturally significant release to date.

---

## Resources by Category

### 1. Official Docs

| Resource | Notes | Verdict |
|---|---|---|
| [Overview](https://docs.langchain.com/oss/python/deepagents/overview) | Covers all 5 core primitives with concise explanations. Start here before code. | ⭐ Essential |
| [Quickstart](https://docs.langchain.com/oss/python/deepagents/quickstart) | Builds a full research agent in ~50 lines. Covers planning, FS, subagents, streaming. Runnable code, multi-provider. | ⭐ Essential |
| [Build a Deep Research Agent](https://docs.langchain.com/oss/python/deepagents/deep-research) | Complete research agent with custom Tavily search, subagent delegation, citation format. Production-quality starting point. | ⭐ Essential |
| [Subagents](https://docs.langchain.com/oss/python/deepagents/subagents) | Covers both `SubAgent` dict-style and `CompiledSubAgent` for LangGraph graphs. Structured output, runtime context propagation, `lc_agent_name` metadata. Sync only; links to async doc. | ⭐ Essential |
| [Backends](https://docs.langchain.com/oss/python/deepagents/backends) | All 6 backends: State, Filesystem, LocalShell, Store, Composite, Custom. API examples for CompositeBackend path routing. | ⭐ Essential |
| [Long-Term Memory](https://docs.langchain.com/oss/python/deepagents/long-term-memory) | Agent-scoped vs user-scoped via namespace tuples. CompositeBackend + StoreBackend pattern. Episodic memory, cron consolidation, org-level memory, read-only permissions. | ⭐ Essential |
| [Human-in-the-Loop](https://docs.langchain.com/oss/python/deepagents/human-in-the-loop) | `interrupt_on` parameter per tool, `MemorySaver` checkpointer, approve/edit/reject decisions. | ✓ Useful |
| [Skills](https://docs.langchain.com/oss/python/langchain/multi-agent/skills) | Official skills doc. Progressive disclosure: agent sees metadata first, loads full content on demand. `SkillsMiddleware` API. | ✓ Useful |
| [API Reference](https://reference.langchain.com/python/deepagents) | Full class/function index: `create_deep_agent`, all middleware classes (`SkillsMiddleware`, `SummarizationToolMiddleware`, `MemoryMiddleware`), backends, subagent types. | ✓ Useful |
| [Sandboxes](https://docs.langchain.com/oss/python/deepagents/backends) | Runloop, Daytona, Modal, LangSmith Sandboxes. Remote code execution while agent runs locally. | ✓ Useful |
| [Permissions](https://docs.langchain.com/oss/python/deepagents/overview) | Declarative file access controls. Referenced in overview; separate doc page. | ~ Skim |

---

### 2. Official Repos & Examples

| Resource | Notes | Verdict |
|---|---|---|
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) — `examples/` | 14 runnable examples: `deep_research`, `content-builder-agent`, `text-to-sql-agent`, `deploy-mcp-docs-agent`, `deploy-gtm-agent`, `async-subagent-server`, `nvidia_deep_agent`, `ralph_mode` (looping), `repl_swarm` (TypeScript skills + parallel), `better-harness` (eval-driven). Each has its own README. | ⭐ Essential |
| [langchain-ai/deep-agents-from-scratch](https://github.com/langchain-ai/deep-agents-from-scratch) | 670 stars. 5 progressive notebooks: ReAct loop → TODOs → virtual FS → subagents → full research agent. Rebuilds the library from primitives. Best conceptual grounding available. | ⭐ Essential |
| [langchain-ai/langchain-skills](https://github.com/langchain-ai/langchain-skills) | 649 stars. 11 skills across Deep Agents, LangChain, LangGraph categories. Install via `npx skills`. Reference for how SKILL.md files are structured. Improved Claude Code performance on LangChain tasks from 25% → 95% in internal evals. | ✓ Useful |
| [langchain-ai/deep-agents-ui](https://github.com/langchain-ai/deep-agents-ui) | Custom UI for Deep Agents. Relevant if you're building a user-facing interface on top of the harness. | ~ Skim |
| [langchain-ai/deepagentsjs](https://github.com/langchain-ai/deepagentsjs) | TypeScript port. Parallel API to the Python library (`createDeepAgent`). JS docs at `docs.langchain.com/oss/javascript/deepagents/overview`. | ✓ Useful (if JS) |
| [langchain-ai/deepagents-quickstarts](https://github.com/langchain-ai/deepagents-quickstarts) | **ARCHIVED Feb 2026.** Examples moved to `langchain-ai/deepagents/examples/`. Do not use; link only for historical reference. | ✗ Skip |

---

### 3. Official Blog Posts (blog.langchain.com / www.langchain.com/blog)

All redirect to `www.langchain.com/blog/*`.

| Resource | Author | Date | Notes | Verdict |
|---|---|---|---|---|
| [Deep Agents](https://www.langchain.com/blog/deep-agents) | Harrison Chase | Jul 30, 2025 | Founding post. Explains the 4 pillars (planning, subagents, filesystem, detailed prompts) by analyzing Claude Code, Manus, Deep Research. Introduces the `deepagents` package. | ⭐ Essential |
| [Doubling Down on Deep Agents (v0.2)](https://www.langchain.com/blog/doubling-down-on-deepagents) | LangChain Team | Oct 28, 2025 | Introduces pluggable backends, CompositeBackend, large tool result eviction, conversation summarization, dangling tool call repair. Clarifies relationship to LangChain/LangGraph. | ⭐ Essential |
| [Context Management for Deep Agents](https://www.langchain.com/blog/context-management-for-deepagents) | Chester Curme, Mason Daugherty | Jan 28, 2026 | Deep dive on the 3 auto-compression techniques: large tool result offloading (>20k tokens), large input truncation (at 85% capacity), summarization fallback. Understanding this is critical for long-horizon agents. | ⭐ Essential |
| [Deep Agents v0.5](https://www.langchain.com/blog/deep-agents-v0-5) | LangChain Team | Apr 7, 2026 | Async subagents via Agent Protocol (5 new tools: start/check/update/cancel/list). Expanded multimodal FS (PDFs, audio, video). Why Agent Protocol over A2A/ACP. | ⭐ Essential |
| [Agent Middleware](https://www.langchain.com/blog/agent-middleware) | LangChain Team | Sep 8, 2025 | Introduces the middleware concept: `before_model`, `after_model`, `modify_model_request` hooks. Foundation for understanding SkillsMiddleware, SummarizationMiddleware. | ✓ Useful |
| [Execute Code with Sandboxes for Deep Agents](https://www.langchain.com/blog/execute-code-with-sandboxes-for-deepagents) | Vivek Trivedy | Nov 13, 2025 | Runloop, Daytona, Modal integration. 3-step pattern: setup sandbox → agent requests execution → remote runs, returns results. | ✓ Useful |
| [Evaluating Deep Agents: Our Learnings](https://www.langchain.com/blog/evaluating-deep-agents-our-learnings) | LangChain Team | Dec 3, 2025 | 5 eval patterns: bespoke assertions, single-step evals, full turns, multi-turn, fresh environments. ~50% of their tests are single-step. VCR mocking. | ✓ Useful |
| [How We Build Evals for Deep Agents](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents) | Vivek Trivedy, Mason Daugherty, Eugene Yurtsev, Harrison Chase | Mar 26, 2026 | Eval *design*: data curation from dogfooding + Terminal Bench 2.0 + BFCL, categorical tagging, step/tool/latency ratios, ideal trajectory baseline. Pairs well with the Dec 2025 post. | ✓ Useful |
| [Debugging Deep Agents with LangSmith](https://www.langchain.com/blog/debugging-deep-agents-with-langsmith) | LangChain Team | Dec 10, 2025 | Polly (AI trace analyzer) + LangSmith Fetch CLI for connecting coding agents to traces. Useful once you're building something real. | ✓ Useful |
| [LangChain Skills](https://www.langchain.com/blog/langchain-skills) | LangChain Team | Mar 4, 2026 | Announces `langchain-skills` repo. Skills as portable Markdown/scripts. 25% → 95% eval improvement. How to install via `npx skills`. | ✓ Useful |
| [Deep Agents Deploy: Open Alternative to Claude Managed Agents](https://www.langchain.com/blog/deep-agents-deploy-an-open-alternative-to-claude-managed-agents) | Sydney Runkle | Apr 9, 2026 | `deepagents deploy` command. 30+ endpoints (MCP, A2A, Agent Protocol, HITL, memory). Runloop/Daytona/Modal/LangSmith sandboxes. Self-hosted memory (Postgres). Open alternative to vendor lock-in. Beta. | ✓ Useful |
| [How We Built LangChain's GTM Agent](https://www.langchain.com/blog/how-we-built-langchains-gtm-agent) | Vishnu Suresh, Jess Ou | Mar 9, 2026 | End-to-end real-world case study. Salesforce → Gong → LinkedIn → Slack pipeline. Parallel subagents, memory for stylistic learning, LangSmith eval. 250% lead-to-opp increase, 1,320 hrs/month recovered. | ✓ Useful |
| [How We Built Agent Builder's Memory System](https://www.langchain.com/blog/how-we-built-agent-builders-memory-system) | LangChain Team | 2026 | Agent Builder (no-code) memory internals. Skills as a memory type. Less relevant for SDK users but illuminates the design thinking. | ~ Skim |
| [The Runtime Behind Production Deep Agents](https://www.langchain.com/conceptual-guides/runtime-behind-production-deep-agents) | Sydney Runkle, Vivek Trivedy | Apr 20, 2026 | Comprehensive production guide: durable execution, short vs long-term memory, multi-tenancy, HITL interrupts, streaming, observability, sandboxes, cron jobs. LangGraph features used (checkpoints, super-steps, Commands). | ✓ Useful |

---

### 4. Videos & Courses

| Resource | Channel/Author | Date | Notes | Verdict |
|---|---|---|---|---|
| [LangChain Academy: Deep Agents with LangGraph](https://academy.langchain.com/courses/deep-agents-with-langgraph) | LangChain Academy | Sep 2025 | **Free.** 2 hrs, 7 modules, 30 lessons: Create Agent → Todo Lists → Files → Subagents → Conclusion. Structured for intermediate developers. Best for a guided walkthrough of the core SDK. | ⭐ Essential |
| [Implementing deepagents: a technical walkthrough](https://www.youtube.com/watch?v=TTMYJAw5tiA) | LangChain (YouTube) | Aug 1, 2025 | Official release walkthrough. Covers the package architecture, built-in subagent support, planning tools. The "why we built it this way" perspective from the team. | ⭐ Essential |
| [Observing & Evaluating Deep Agents Webinar](https://www.youtube.com/watch?v=6mJkn3u1bas) | LangChain (YouTube) | Dec 12, 2025 | Official webinar on tracing, LangSmith integration, evaluation patterns for Deep Agents. Companion to the Dec 2025 blog posts. | ✓ Useful |
| [Context Engineering for Long-Horizon Agents — Harrison Chase](https://www.youtube.com/watch?v=vtugjs2chdA) | Harrison Chase / conference | 2025 | Harrison Chase on context engineering as the core challenge for deep agents. Conceptual depth, not code. | ✓ Useful |
| [How to Build LangChain Deep Agents with Python (2026)](https://www.youtube.com/watch?v=Su1bwIzjTxY) | YouTube | Jan 29, 2026 | Community tutorial, full code walkthrough, Python-focused. No strong signal on author credibility but content appears solid. | ~ Skim |
| [Building Deep Agents Tutorial — Part 1](https://www.youtube.com/watch?v=qCyMMGKctuI) | YouTube | Jan 9, 2026 | Community tutorial, Part 1 only. Unknown whether Part 2 was published. | ~ Skim |
| [LangChain Academy New Course: Deep Agents (announcement)](https://www.youtube.com/watch?v=EAwAJc0bD7o) | LangChain YouTube | Sep 18, 2025 | Short announcement video for the Academy course. Watch the actual course instead. | ✗ Skip |
| [DeepAgents — Autonomous AI Revolution Explained (Shorts)](https://www.youtube.com/shorts/RhZ4qWXGx4c) | YouTube Shorts | Nov 29, 2025 | Harrison Chase at ODSC AI West 2025, very short clip. No depth. | ✗ Skip |

---

### 5. Blog Posts (Non-LangChain)

| Resource | Author | Date | Notes | Verdict |
|---|---|---|---|---|
| [How to Build Deep Agents for Enterprise Search with NVIDIA AI-Q and LangChain](https://developer.nvidia.com/blog/how-to-build-deep-agents-for-enterprise-search-with-nvidia-ai-q-and-langchain/) | Sean Lopp, Sam Pastoriza, et al. (NVIDIA + LangChain) | Mar 18, 2026 | Dual-agent architecture (shallow + deep research agents), on-prem deployment, data privacy, Nemotron models, LangSmith tracing, Deep Research Bench benchmarks. Credible co-authorship. | ✓ Useful |
| [LangChain's Deep Agents: A Guide With Demo Project](https://www.datacamp.com/tutorial/deep-agents) | Aashi Dutt (Google ML Developer Expert) | Aug 5, 2025 | Job application assistant demo. Covers subagents, filesystem, skills. No MCP. Clean code. | ✓ Useful |
| [Building Deep Agents + SKILL.md with LangChain](https://abvijaykumar.medium.com/building-deep-agents-skill-md-with-langchain-074176c66dec) | A B Vijay Kumar (IBM Fellow) | Mar 27, 2026 | Best standalone article on SKILL.md internals: YAML frontmatter, progressive disclosure routing, ~100-line implementation. No router — LLM decides. | ✓ Useful |
| [Building Production-Ready Deep Agents: Middleware Architecture](https://medium.com/data-science-collective/building-deep-agents-with-langchain-1-0s-middleware-architecture-7fdbb3e47123) | Debal B | Sep 30, 2025 | Middleware deep dive: before/after/modify hooks, summarization, HITL, prompt caching, rate limiting, PII guardrails, middleware composition order. LangGraph + MCP integration. | ✓ Useful |
| [How to Build a Research Assistant using Deep Agents](https://dev.to/copilotkit/how-to-build-a-research-assistant-using-deep-agents-2bpg) | Anmol Baranwal (CopilotKit) | Feb 20, 2025 | Full-stack build: FastAPI backend + Next.js frontend + AG-UI streaming. Subagent thread isolation pattern. **Note:** posted Feb 2025; may precede or be early access to the library — verify whether examples still match current API. | ~ Skim |
| [Deep Agents in LangChain: Building the Next Generation](https://michielh.medium.com/deep-agents-in-langchain-building-the-next-generation-of-autonomous-ai-systems-with-langgraph-3787b67e1805) | Michiel Horstman | 2025 | Overview-level Medium post. Good introduction but thinner than the official blog. No novel content for experienced users. | ~ Skim |
| [Deep Agents Tutorial: Create Advanced AI Agents with LangGraph](https://www.analyticsvidhya.com/blog/2025/11/langchains-deep-agent-guide/) | Mounish V (VIT student) | Nov 30, 2025 | Colab-based, GPT-4o-mini. Basic subagents + filesystem. Low author signal; acceptable introduction but nothing an intermediate dev won't already know from official docs. | ~ Skim |
| [Building Deep Agents with LangChain: A Complete Hands-On Tutorial](https://krishcnaik.substack.com/p/building-deep-agents-with-langchain) | Krish Naik | Mar 5, 2026 | Covers architecture, env setup, web search tool, model swapping, system prompts. Krish Naik is a large AI/ML educator (YouTube, bootcamps). Tutorial is solid but doesn't go beyond basics a LangGraph-experienced developer would already infer. | ~ Skim |

---

### 6. Community & Discussion

| Resource | Notes | Verdict |
|---|---|---|
| [Hacker News: Deep Agents (Aug 2, 2025)](https://news.ycombinator.com/item?id=44761299) | 40 comments. Main critiques: "nothing new, just rebranding of standard agent patterns." Useful for calibrating what the HN crowd thinks but not technically substantive. Good reality-check read. | ~ Skim |
| [Hacker News: Context Management for Deep Agents](https://news.ycombinator.com/item?id=46800391) | Discussion of the Jan 2026 context management post. Thread flagged as removed — do not expect to load. | ✗ Skip |
| [MarkTechPost: LangChain Releases Deep Agents](https://www.marktechpost.com/2026/03/15/langchain-releases-deep-agents-a-structured-runtime-for-planning-memory-and-context-isolation-in-multi-step-ai-agents/) | Press coverage. No depth beyond the official announcements. | ✗ Skip |
| [vstorm-co/pydantic-deepagents](https://github.com/vstorm-co/pydantic-deepagents) | 760 stars. A Pydantic-AI port of the deep agent pattern (not the official library). Interesting for comparing design decisions; not a learning resource for `deepagents` specifically. | ~ Skim |

---

## Notable Gaps

Topics with little to no good coverage as of May 2026:

- **Async subagents end-to-end tutorial** — v0.5 (Apr 2026) is very new. The `async-subagent-server` example in the repo and the v0.5 blog post are the only hands-on references. No independent tutorials exist yet.
- **`deepagents deploy` in production** — The Apr 2026 beta launch post explains features but there's no walkthrough of a real deployment, secrets management, multi-tenant setup, or scaling under load.
- **Skills authoring best practices** — The SKILL.md format is explained but there's no guide on *designing* skills well (granularity, when to split vs combine, versioning, testing skills).
- **MCP integration hands-on** — The `deploy-mcp-docs-agent` example exists but there's no standalone tutorial on connecting arbitrary MCP servers to a deep agent, tool filtering, or context overflow management.
- **Benchmarking and model selection** — The "How We Build Evals" post (Mar 2026) references Terminal Bench 2.0 and BFCL but there's no public breakdown of which models perform best on specific deep agent task types.
- **TypeScript (`deepagentsjs`) tutorials** — Near-zero community content despite the official JS SDK existing.
- **Subagent failure handling** — How to design resilient multi-agent systems when a subagent times out, errors, or returns unexpected output.

---

## Suggested Learning Order

1. **Read:** [Deep Agents blog post](https://www.langchain.com/blog/deep-agents) (Harrison Chase, Jul 2025) — understand *why* the library was built.
2. **Work through:** [deep-agents-from-scratch notebooks](https://github.com/langchain-ai/deep-agents-from-scratch) — build each primitive from scratch to internalize the design.
3. **Follow:** [Official Quickstart](https://docs.langchain.com/oss/python/deepagents/quickstart) and [Deep Research guide](https://docs.langchain.com/oss/python/deepagents/deep-research) — get a real agent running.
4. **Take:** [LangChain Academy: Deep Agents course](https://academy.langchain.com/courses/deep-agents-with-langgraph) — structured 2-hr video walkthrough to catch anything you missed.
5. **Read:** [Doubling Down on Deep Agents (v0.2)](https://www.langchain.com/blog/doubling-down-on-deepagents) then [Context Management](https://www.langchain.com/blog/context-management-for-deepagents) — backend architecture and automatic context compression.
6. **Study:** [Subagents doc](https://docs.langchain.com/oss/python/deepagents/subagents) + [Long-Term Memory doc](https://docs.langchain.com/oss/python/deepagents/long-term-memory) — the two hardest primitives to get right.
7. **Explore:** [Skills article (A B Vijay Kumar)](https://abvijaykumar.medium.com/building-deep-agents-skill-md-with-langchain-074176c66dec) + [langchain-skills repo](https://github.com/langchain-ai/langchain-skills) — dynamic skill loading pattern.
8. **Explore:** [`examples/` directory](https://github.com/langchain-ai/deepagents/tree/main/examples) — pick 2-3 examples closest to your use case and read them end-to-end.
9. **Read:** [v0.5 release (async subagents)](https://www.langchain.com/blog/deep-agents-v0-5) — covers the async delegation pattern needed for long-running parallel work.
10. **When shipping:** [Evaluating Deep Agents](https://www.langchain.com/blog/evaluating-deep-agents-our-learnings) + [How We Build Evals](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents) + [Debugging with LangSmith](https://www.langchain.com/blog/debugging-deep-agents-with-langsmith).

---

*Sources verified May 2026. The `deepagents-quickstarts` repo is archived — use `langchain-ai/deepagents/examples/` instead.*
