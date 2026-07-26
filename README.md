# LangGraph Tutorial — Hands-On Learning Repository

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1.0.8-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Anthropic-Claude-412991?style=for-the-badge&logo=anthropic&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white"/>
</p>

> A structured, notebook-driven guide to **LangGraph** — the graph-based agent orchestration framework built on top of LangChain. Each notebook isolates a core concept so you can learn incrementally, from a single node to a full multi-agent orchestrator.

---

## What Is LangGraph?

LangGraph extends LangChain with a `StateGraph` abstraction that lets you model agent workflows as **directed graphs**. Instead of rigid chains, you define:

- **Nodes** — computation steps (LLM calls, tool invocations, custom logic)
- **Edges** — deterministic or conditional transitions between nodes
- **State** — a typed, shared dict that flows through the graph

This enables loops, branching, parallelism, and human-in-the-loop patterns that plain chains can't express.

---

## Notebooks

| Notebook | Concept | What You'll Build |
|---|---|---|
| `first_node.ipynb` | Nodes & State | Your first LangGraph node — add a node, compile, invoke |
| `prompt_and_chain.ipynb` | Prompt Templates & Chains | Chain a prompt template into a node with an LLM |
| `pydantic.ipynb` | Typed State with Pydantic | Replace raw dicts with Pydantic models for validated state |
| `tools_and_binding.ipynb` | Tool Binding | Bind tools to an LLM node; route based on tool calls |
| `parallel_condition.ipynb` | Parallelism & Conditional Edges | Fan-out to parallel nodes; merge results conditionally |
| `orchesterator_send.ipynb` | Orchestrator + Send API | Build a supervisor that dispatches sub-agents via `Send` |
| `addmassage.ipynb` | Message Handling | Manage `HumanMessage` / `AIMessage` lists in graph state |

---

## Key Concepts Covered

### State
```python
from langgraph.graph import StateGraph
from typing import TypedDict

class MyState(TypedDict):
    messages: list
    result: str
```

### Nodes
```python
def my_node(state: MyState) -> MyState:
    # process state, return updated dict
    return {"result": "done"}
```

### Edges & Conditional Routing
```python
graph.add_conditional_edges(
    "router",
    lambda state: "agent_a" if state["flag"] else "agent_b"
)
```

### Parallel Fan-Out
```python
graph.add_edge("split", ["worker_1", "worker_2"])
graph.add_edge(["worker_1", "worker_2"], "merge")
```

### Orchestrator → Sub-Agent with `Send`
```python
from langgraph.types import Send

def orchestrate(state):
    return [Send("sub_agent", {"task": t}) for t in state["tasks"]]
```

---

## Tech Stack

| Package | Version | Role |
|---|---|---|
| `langgraph` | 1.0.8 | Graph orchestration |
| `langchain` | 1.2.10 | LLM abstractions & tools |
| `langchain-anthropic` | 1.3.3 | Claude model integration |
| `langchain-openai` | 1.1.9 | OpenAI model integration |
| `pydantic` | 2.12.5 | State validation |
| `anthropic` | 0.79.0 | Direct Anthropic SDK |

---

## Getting Started

### Prerequisites

- Python 3.11+
- `uv` (recommended) or `pip`
- At least one API key: Anthropic or OpenAI

### Install

```bash
git clone https://github.com/Behroozfili/langgraph_tutorial.git
cd langgraph_tutorial

# With uv (recommended)
uv sync

# Or with pip
pip install -r requirements.txt
```

### Configure API Keys

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."      # optional
```

### Launch Notebooks

```bash
jupyter notebook
```

Open any notebook from the `notebooks/` directory and run cells top to bottom.

---

## Recommended Learning Path

```
first_node  →  prompt_and_chain  →  pydantic
     ↓
tools_and_binding  →  parallel_condition
     ↓
orchesterator_send  →  addmassage
```

---

## Resources

- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [LangGraph GitHub](https://github.com/langchain-ai/langgraph)
- [LangChain Docs](https://docs.langchain.com)
- [Anthropic Claude API](https://docs.anthropic.com)

---

## License

MIT
