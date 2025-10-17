# 🧩 LangChain, LangGraph, and LangSmith

## ⚡ Quick Info

| Component | Role | Best For |
|------------|------|----------|
| **LangChain** | The **builder** — creates modular LLM workflows using APIs like **LCEL**. | Rapid prototyping and linear pipelines. |
| **LangGraph** | The **orchestrator** — manages complex, stateful, and branching workflows with retries, loops, and persistence. | Production-grade, multi-agent systems. |
| **LangSmith** | The **observer** — provides tracing, evaluation, and debugging across frameworks. | Monitoring, regression testing, and quality assurance. |

---

## 🧠 Introduction to LangChain and LangGraph

Large Language Models (**LLMs**) excel at answering **single prompts**, but real-world apps demand more:  
fetching data, calling tools, asking follow-ups, retrying failures, or even pausing for human input.  
To handle these, we need **structured workflows** — that’s where **LangChain** and **LangGraph** come in.

- **LangChain** helps you *build* the steps.  
- **LangGraph** helps you *orchestrate* them when logic becomes complex.

### 🧩 Comparison: LangChain vs LangGraph

#### **LangChain**
A modular framework for building LLM-powered applications.  
It provides the essential building blocks — **prompts**, **models**, **memory**, **tools**, **retrievers** — and connects them via the **LangChain Expression Language (LCEL)**.

Think of it as:  
> “Compose your logic as a linear pipeline.”

Example use:
```
Load PDF → Chunk → Embed → Retrieve → Answer
```

#### **LangGraph**
A graph-based orchestration layer built on top of LangChain.  
It introduces the idea of a **state** flowing through **nodes and edges**, where each node represents a distinct task.

Think of it as:  
> “Model your workflow as a dynamic graph with loops, conditions, and persistence.”

Example use:
```
If confidence < 0.7 → ask clarifying question  
If payment fails → retry with backoff  
If request is risky → pause for human
```

---

## 🔧 What is LangChain?

LangChain focuses on **composition** — connecting models, prompts, and tools into structured pipelines.

### ⚙️ LCEL — LangChain Expression Language

**LCEL** is the syntax for connecting modular blocks like prompts, models, retrievers, and parsers.  
You “pipe” each block together to form a complete reasoning chain.

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

llm    = ChatOpenAI(model="gpt-4o-mini")
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are concise."),
    ("human", "{question}")
])
chain = prompt | llm | StrOutputParser()

print(chain.invoke({"question": "Give me 3 focus tips."}))  # Single call
```

---

### 🚀 Invoke vs Batch vs Stream

#### `invoke()` — Runs once  
#### `batch()` — Runs on many inputs efficiently  
#### `stream()` — Streams output in real-time

```python
stream_chain = (ChatPromptTemplate.from_template("{topic}") | ChatOpenAI(model="gpt-4o-mini") | StrOutputParser())

for chunk in stream_chain.stream({"topic": "Explain PID in 2 lines"}):
    print(chunk, end="")
```

---

### 🧾 Structured Outputs with Pydantic

Structured outputs make responses machine-readable (JSON, tables, lists).

```python
from pydantic import BaseModel, Field
from typing import List
from langchain_openai import ChatOpenAI

class TaskPlan(BaseModel):
    title: str
    steps: List[str] = Field(..., min_items=3, description="actionable steps")

structured = ChatOpenAI(model="gpt-4o-mini").with_structured_output(TaskPlan)
plan = structured.invoke("Plan a 20-minute deep-work session for AI Agent notes.")
print(plan.model_dump())
```

---

### 🧰 Tool Calling in LangChain

Tools let LLMs execute actions beyond text generation — calculations, lookups, etc.

```python
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI

@tool
def multiply(a: int, b: int) -> int:
    "This tool multiplies two numbers."
    return a * b

llm = ChatOpenAI(model="gpt-4o-mini")
llm_tools = llm.bind_tools([multiply])

resp = llm_tools.invoke("What is 9*5? If needed, use a tool.")
print(resp.tool_calls or resp.content)
```

---

### 🧠 Conversational Memory

Memory enables context retention across turns or sessions.

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.runnables.history import RunnableWithMessageHistory
from langchain_core.chat_history import InMemoryChatMessageHistory

prompt = ChatPromptTemplate.from_messages([
    ("system", "Be brief"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])
chain = prompt | ChatOpenAI(model="gpt-4o")

store = {}
def get_history(session_id: str):
    if session_id not in store:
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]

with_history = RunnableWithMessageHistory(
    chain,
    lambda cfg: get_history(cfg["configurable"]["session_id"]),
    input_messages_key="input",
    history_messages_key="history",
)
```

---

## 🕸 What is LangGraph?

**LangGraph** models your workflow as a **flowchart** where each node is a function and edges define execution paths.

```bash
pip install langgraph langchain-openai
```

```python
from typing import TypedDict, Annotated, List
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage

class State(TypedDict):
    messages: Annotated[List, add_messages]

llm = ChatOpenAI(model="gpt-4o")

def model_node(state: State):
    reply = llm.invoke(state["messages"])
    return {"messages": [reply]}

graph = StateGraph(State)
graph.add_node("model", model_node)
graph.add_edge(START, "model")
graph.add_edge("model", END)

app = graph.compile()
result = app.invoke({"messages": [HumanMessage(content="Explain LangGraph in one sentence.")]})

print(result["messages"][-1].content)
```

---

### 🔀 Branching Graphs

Branching adds **conditional logic**, allowing adaptive behavior.

```python
def route(state: State):
    last_human = next((m for m in reversed(state["messages"]) if m.type == "human"), None)
    if not last_human:
        return "clarify"
    words = len(str(last_human.content).split())
    return "answer" if words >= 3 else "clarify"
```

Conditional edges let your system decide which node to visit next — essential for **agentic decision-making**.

---

## ✅ Summary

| Concept | LangChain | LangGraph |
|----------|------------|-----------|
| Model | Linear pipeline | Graph of nodes & states |
| Focus | Composition | Orchestration |
| Ideal For | Prototyping | Production systems |
| Handles | Prompts, tools, memory | Loops, retries, conditionals |
| Execution Model | Sequential | Stateful & event-driven |

> **LangChain** builds the logic.  
> **LangGraph** brings it to life.
