# Deep Agents — Learning Curriculum

A notebook-based path for learning [`deepagents`](https://github.com/langchain-ai/deepagents) (v0.5.6) from a starting point of solid LangChain + LangGraph experience. Skips beginner content; focuses on what's *different* about the Deep Agents harness.

## Prerequisites

- Python ≥3.11
- Familiarity with LangChain `create_agent`, LangGraph `StateGraph`, tool calling
- An Anthropic API key (Claude is the default model in all examples)

## Setup

```bash
# from the repo root
uv sync                                    # or: pip install -e .
cp .env.example .env                       # then fill in ANTHROPIC_API_KEY

jupyter lab learning/                      # or: jupyter notebook
```

## How to use this curriculum

**Read first (no code):**
1. `concepts/00_what_makes_deep_agents_different.md` — the conceptual primer. Spend ~20 minutes here before opening any notebook.
2. `concepts/01_glossary.md` — keep open as a reference while working through notebooks.

**Then work through notebooks in order:**

| # | Notebook | What you'll be able to do after |
|---|---|---|
| 00 | `00_setup_and_orientation.ipynb` | Verify install; contrast `create_agent` vs `create_deep_agent`; identify the built-in tools the harness adds |
| 01 | `01_planning_tool.ipynb` | Use `write_todos`; observe how planning shapes agent behavior on multi-step tasks |
| 02 | `02_virtual_filesystem.ipynb` | Use the state-backed filesystem (`ls`, `read_file`, `write_file`, `edit_file`) to offload context |
| 03 | `03_subagents.ipynb` | Spawn the built-in general-purpose subagent; define a custom `SubAgent`; pass a `CompiledSubAgent` (LangGraph graph) |
| 04 | `04_backends_and_long_term_memory.ipynb` | Switch backend (state → filesystem → store); persist memory across threads via `Store` namespaces |
| 05 | `05_skills.ipynb` | Author a `SKILL.md`; load skills via `SkillsMiddleware`; understand progressive disclosure |
| 06 | `06_middleware_and_context_management.ipynb` | Write a custom middleware hook; understand auto-summarization and large tool-result eviction |

Each notebook is self-contained and runs top-to-bottom in ~5–15 minutes (depending on model latency). The estimated total time for Phase 1 is **6–10 hours** including reading, running, and tinkering.

**After Phase 1:** see `07_capstone_scoping.md` to define your project. We'll then anchor on 1–2 reference projects from [`langchain-ai/deepagents/examples/`](https://github.com/langchain-ai/deepagents/tree/main/examples) and build.

## What's deliberately *not* covered (yet)

- **Async subagents (v0.5)** — covered if/when the capstone needs parallel delegation
- **Sandboxes, deploy, evals, LangSmith debugging** — production concerns; pulled in during capstone
- **TypeScript SDK (`deepagentsjs`)** — out of scope

Fallback resource if a primitive feels shaky after its notebook: the official [`langchain-ai/deep-agents-from-scratch`](https://github.com/langchain-ai/deep-agents-from-scratch) notebooks rebuild each primitive by hand from raw LangGraph.

## Reference

- Source-of-truth research notes: `../research/resources.md`, `../research/review.md`, `../research/learning-path.md`
- Official docs: <https://docs.langchain.com/oss/python/deepagents/overview>
- API reference: <https://reference.langchain.com/python/deepagents>
