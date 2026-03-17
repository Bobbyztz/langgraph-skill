# LangGraph Skill Router

> **For AI Assistants (Claude Code / Cursor / GitHub Copilot):**
> This is your navigation guide. **Read this file FIRST**, then follow the decision tree to load ONLY relevant files.

---

## START HERE: What Should I Read?

### Step 1: Determine Your Starting Point

#### Never used LangGraph before?

```
1. Read 00_Get_started/00_Overview.md          (3 min)
2. Read 00_Get_started/01_Install.md           (1 min)
3. Read 00_Get_started/02_Quickstart.md        (10 min)
4. Read 00_Get_started/04_Thinking_in_LangGraph.md  (15 min)
```

#### Already understand the basics?

Go to Step 2.

---

### Step 2: Identify Your Task Type

#### Type A: "I need to build an agent / workflow"

**Choose your API first:**

| Question | Answer | Read this |
|----------|--------|-----------|
| Not sure which API to use | — | `04_LangGraph_APIs/00_Choosing_between_Graph_and_Functional_APIs.md` |
| Want declarative nodes + edges | Graph API | `04_LangGraph_APIs/01_Graph_API_overview.md` then `02_Use_the_graph_API.md` |
| Want minimal boilerplate | Functional API | `04_LangGraph_APIs/03_Functional_API_overview.md` then `04_Use_the_functional_API.md` |
| Want to understand the runtime | — | `04_LangGraph_APIs/05_LangGraph_runtime.md` |

**Then read the workflow/agent patterns:**

```
00_Get_started/05_Workflows_and_agents.md
```

---

#### Type B: "I need to add a specific capability"

| I want to add... | Read this | Prerequisites |
|-------------------|-----------|---------------|
| **State persistence** | `01_Capabilities/00_Persistence.md` | None |
| **Fault tolerance / resumable execution** | `01_Capabilities/01_Durable_execution.md` | `00_Persistence.md` |
| **Real-time streaming** | `01_Capabilities/02_Streaming.md` | None |
| **Human-in-the-loop / pausing** | `01_Capabilities/03_Interrupts.md` | `00_Persistence.md` |
| **Replay / fork execution** | `01_Capabilities/04_Use_time-travel.md` | `00_Persistence.md` |
| **Short-term or long-term memory** | `01_Capabilities/05_Memory.md` | `00_Persistence.md` |
| **Nested / composed graphs** | `01_Capabilities/06_Subgraphs.md` | Basic Graph API |

---

#### Type C: "I need to deploy to production"

| I want to... | Read this |
|--------------|-----------|
| Structure my project | `03_Production/00_Application_structure.md` |
| Test my agent | `03_Production/01_Test.md` |
| Prototype in Studio | `03_Production/02_LangSmith_Studio.md` |
| Build a chat UI | `03_Production/03_Agent_Chat_UI.md` |
| Deploy to LangSmith | `03_Production/04_LangSmith_Deployment.md` |
| Monitor and trace | `03_Production/05_LangSmith_Observability.md` |

---

#### Type D: "I need a deep reference on a specific API"

| Topic | Read this | Lines |
|-------|-----------|-------|
| Graph vs Functional decision | `04_LangGraph_APIs/00_Choosing_between_Graph_and_Functional_APIs.md` | 345 |
| Graph API concepts | `04_LangGraph_APIs/01_Graph_API_overview.md` | 676 |
| Graph API full how-to | `04_LangGraph_APIs/02_Use_the_graph_API.md` | 2141 |
| Functional API concepts | `04_LangGraph_APIs/03_Functional_API_overview.md` | 662 |
| Functional API how-to | `04_LangGraph_APIs/04_Use_the_functional_API.md` | 819 |
| Runtime & streaming modes | `04_LangGraph_APIs/05_LangGraph_runtime.md` | 330 |

---

## Quick FAQ Router

**Q: Graph API or Functional API?**
A: `04_LangGraph_APIs/00_Choosing_between_Graph_and_Functional_APIs.md`

**Q: How do I persist state across conversations?**
A: `01_Capabilities/00_Persistence.md` then `01_Capabilities/05_Memory.md`

**Q: How do I stream LLM output in real time?**
A: `01_Capabilities/02_Streaming.md`

**Q: How do I pause for human approval?**
A: `01_Capabilities/03_Interrupts.md`

**Q: How do I compose multiple graphs together?**
A: `01_Capabilities/06_Subgraphs.md`

**Q: How do I structure my project for deployment?**
A: `03_Production/00_Application_structure.md`

**Q: How do I test my agent?**
A: `03_Production/01_Test.md`

**Q: How do I replay or fork a past execution?**
A: `01_Capabilities/04_Use_time-travel.md`

---

## Key API Quick Reference

```python
# === Graph API ===
from langgraph.graph import StateGraph, MessagesState, START, END

builder = StateGraph(MessagesState)
builder.add_node("name", node_func)
builder.add_edge(START, "name")
builder.add_conditional_edges("name", route_func)
graph = builder.compile(checkpointer=checkpointer)

# === Functional API ===
from langgraph.func import entrypoint, task

@entrypoint(checkpointer=checkpointer)
def workflow(inputs):
    result = my_task(inputs).result()
    return result

@task
def my_task(data):
    return process(data)

# === Persistence ===
from langgraph.checkpoint.memory import InMemorySaver
checkpointer = InMemorySaver()
graph = builder.compile(checkpointer=checkpointer)
graph.invoke(inputs, {"configurable": {"thread_id": "1"}})

# === Interrupts (human-in-the-loop) ===
from langgraph.types import interrupt, Command
value = interrupt({"question": "Approve?"})
graph.invoke(Command(resume=True), config)

# === Streaming ===
for chunk in graph.stream(inputs, stream_mode="updates"): ...
for chunk in graph.stream(inputs, stream_mode="messages"): ...
```

---

## Directory Structure

```
langgraph-skill/
├── ROUTER.md                          # <- YOU ARE HERE
│
├── 00_Get_started/                    # Fundamentals
│   ├── 00_Overview.md                 # What is LangGraph
│   ├── 01_Install.md                  # Installation
│   ├── 02_Quickstart.md              # Calculator agent example
│   ├── 03_Local_server.md            # Local dev server setup
│   ├── 04_Thinking_in_LangGraph.md   # Mental model walkthrough
│   └── 05_Workflows_and_agents.md    # Patterns for workflows vs agents
│
├── 01_Capabilities/                   # Core features
│   ├── 00_Persistence.md             # Checkpointers, threads, state
│   ├── 01_Durable_execution.md       # Fault tolerance, resumable
│   ├── 02_Streaming.md               # Real-time output
│   ├── 03_Interrupts.md              # Human-in-the-loop
│   ├── 04_Use_time-travel.md         # Replay and fork execution
│   ├── 05_Memory.md                  # Short-term and long-term memory
│   └── 06_Subgraphs.md              # Nested graph composition
│
├── 03_Production/                     # Deployment & monitoring
│   ├── 00_Application_structure.md   # Project layout
│   ├── 01_Test.md                    # Testing agents
│   ├── 02_LangSmith_Studio.md       # Visual prototyping
│   ├── 03_Agent_Chat_UI.md          # Chat interface
│   ├── 04_LangSmith_Deployment.md   # Deploy to LangSmith
│   └── 05_LangSmith_Observability.md # Monitoring and tracing
│
└── 04_LangGraph_APIs/                 # API reference
    ├── 00_Choosing_between_Graph_and_Functional_APIs.md
    ├── 01_Graph_API_overview.md
    ├── 02_Use_the_graph_API.md       # Largest file (2141 lines)
    ├── 03_Functional_API_overview.md
    ├── 04_Use_the_functional_API.md
    └── 05_LangGraph_runtime.md
```

---

## Recommended Learning Paths

### Path 1: Quick Start (30 min)

```
00_Get_started/00_Overview.md
-> 00_Get_started/01_Install.md
-> 00_Get_started/02_Quickstart.md
```

### Path 2: Build Your First Agent (1-2 hours)

```
00_Get_started/00_Overview.md
-> 00_Get_started/02_Quickstart.md
-> 00_Get_started/04_Thinking_in_LangGraph.md
-> 04_LangGraph_APIs/00_Choosing_between_Graph_and_Functional_APIs.md
-> (Graph API or Functional API guide based on choice)
```

### Path 3: Add Production Capabilities (2-3 hours)

```
01_Capabilities/00_Persistence.md
-> 01_Capabilities/05_Memory.md
-> 01_Capabilities/02_Streaming.md
-> 01_Capabilities/03_Interrupts.md
-> 03_Production/00_Application_structure.md
```

### Path 4: Full Deep Dive (4-5 hours)

```
All files in 00_Get_started/ (in order)
-> All files in 01_Capabilities/ (in order)
-> 04_LangGraph_APIs/ (selective based on chosen API)
-> 03_Production/ (when ready to deploy)
```
