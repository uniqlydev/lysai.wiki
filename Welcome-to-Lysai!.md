# Home

> **TL;DR**  
> This project is a hands-on journey to learn and build an **Agentic AI System** — from theory to a working LangGraph + MCP + PostgreSQL (Pagila) loop with planning, execution, reflection, memory, and reporting.

> [!NOTE]  
> **Repository:** https://github.com/uniqlydev/lysai/tree/main

---

## Welcome

Welcome! This wiki marks the start of my journey in building an **Agentic AI System**.  
It began as a hackathon experiment — now, it’s a structured learning project exploring autonomous reasoning loops, reflection, and tool-use.

---

## 📚 Table of Contents

- Home  
- Stage 0 – Pre-requisites Setup  
- Stage 1 – Conceptual Foundations  
- Stage 2 – Tooling & Environment Setup  
- Stage 3 – Build Agentic Loop  
- Stage 4 – Memory & Reflection  
- Stage 5 – Evaluation & Visualization  
- Architecture & Graph Design  
- MCP SQL – Tools & Contracts  
- Project Structure & Conventions  
- Troubleshooting & FAQs  

---

## 🧭 Roadmap

### **Stage 0 – Pre-requisites Setup (0 Week)**
- [ ] Create GitHub repository  
- [ ] Add baseline README and `docs/` skeleton  
- [ ] Confirm local setup: Python + `uv` (virtualenv replacement)

---

### **Stage 1 – Conceptual Foundations (1 Week)**

**Focus Topics**
- Reactive vs Agentic Paradigms → [[Reactive and Agentic AI]]  
- LangChain, LangGraph, LangSmith → [[LangChain, LangGraph, LangSmith]]  
- Plan – Act – Reflect Loop  
- Memory types: short-term / episodic / semantic  
- Tool-use reasoning and grounding (function-calling)

**Exercises**
- Diagram AutoAnalyst’s loop  
- Write pseudo-code for reflection  
- Explain **LLM = Tool** vs **LLM = Agent**

---

### **Stage 2 – Tooling & Environment Setup (1 Week)**

**Tasks**
1. Install **LangGraph**, **MCP SDK**, **Postgres Docker**  
2. Spin up **Pagila** with `docker compose up`  
3. Test simple SQL queries via `psql`  
4. Build `mcp_sql` server with endpoints:  
   - `run_sql`  
   - `get_schema`  
   - `sample_values`

---

### **Stage 3 – Build Agentic Loop (2 Weeks)**

**Milestones**
1. **Planner Node** — parse natural-language question into SQL goal sketch  
2. **QueryBuilder Node** — generate SQL using GPT templates  
3. **Executor Node** — call `MCP_SQL`; handle empty/invalid results  
4. **Reflector Node** — detect failure patterns and refine queries  
5. **Summarizer Node** — convert results into narrative insights  

---

### **Stage 4 – Memory & Reflection (1 Week)**

**Topics**
- Store episodic memories (SQLite / JSON / FAISS)  
- Summarize past reflections  
- Reuse query patterns for new questions  

---

### **Stage 5 – Evaluation & Visualization**

**Tasks**
- Record metrics: success rate %, avg retries, avg latency (s)  
- Build `mcp_visualizer` for charts (bar, time-series)  
- Generate report: `docs/05_eval_report.md`

---

## 🧩 Overview

**Goal**  
Create an agentic system using **LangGraph + MCP + PostgreSQL (Pagila Docker)** that performs end-to-end reasoning:

1. Understand the user’s question  
2. Plan which queries to run  
3. Execute those queries  
4. Reflect and self-correct on errors  
5. Summarize findings in natural language and charts  

**Tech Stack**
- LangGraph  
- Qwen2.5-7B-Instruct  
- PostgreSQL (Pagila)  
- MCP_SQL  
- MCP_Visualizer  
- Docker Compose  

---

## 🧱 Project Structure
autoanalyst/
├─ agents/
│  ├─ planner.py
│  ├─ query_builder.py
│  ├─ pdf_generator.py
│  ├─ executor.py
│  ├─ reflector.py
│  ├─ summarizer.py
│  └─ memory.py
│
├─ graphs/
│  └─ lysai_graph.py
│
├─ tools/
│  ├─ tools/
│  │  ├─ pdf_tools.py
│  │  ├─ sql_tools.py
│  ├─ mcp/
│  └─ init.py
│
├─ datasets/
│  ├─ pagila/
│  ├─ seed_data.sql
│  └─ sample_queries.sql
│
├─ core/
│  ├─ schema_loader.py
│  ├─ state.py
│  ├─ eval_metrics.py
│  └─ utils.py
│
├─ infra/
│  ├─ docker-compose.yml
│  ├─ Dockerfile.api
│  ├─ Dockerfile.mcp
│  └─ devcontainer.json
│
├─ memory_store/
│  ├─ memory.db
│  └─ vector_store.faiss
│
├─ docs/
│  ├─ 01_overview.md
│  ├─ 02_architecture.md
│  ├─ 03_graph_design.md
│  ├─ 04_mcp_docs.md
│  └─ demo_script.md
│
├─ tests/
│  ├─ test_graph_execution.py
│  ├─ test_mcp_sql.py
│  └─ test_reflection_logic.py
│
├─ .env.example
├─ requirements.txt
├─ README.md
└─ pyproject.toml

---

## 🧠 Agents

The `agents/` directory contains all the **nodes** used in the LangGraph.

| File | Role |
|------|------|
| `planner.py` | Builds the plan for the next move |
| `query_builder.py` | Creates executable SQL queries for the Pagila mock DB |
| `executor.py` | Executes SQL statements via MCP_SQL |
| `pdf_generator.py` | Generates PDF summaries from data insights |
| `reflector.py` | Detects weak SQL statements and refines queries |
| `tool_inspector.py` | Lists all MCP tools in the MCP server |

---

## ⚙️ Graphs

The `graphs/` directory holds the **LangGraphs** or **workflows** that can be compiled and executed — essentially the backbone of the agentic flow.

---

## 🧠 Concept

An AI agent that autonomously explores the Pagila database, plans SQL queries, reflects on results, and explains insights — powered by **LangGraph**, **MCP**, and **PostgreSQL**.

```mermaid
flowchart LR
    U[User Question] --> P[Planner Node<br/>SQL goal sketch]
    P --> Q[QueryBuilder Node<br/>SQL generation]
    Q --> E[Executor Node<br/>MCP_SQL.run_sql]
    E -->|empty/invalid| R[Reflector Node<br/>pattern detect + refine]
    R --> Q
    E -->|valid rows| S[Summarizer Node<br/>insights + charts + PDF]
    S --> O[Output<br/>Narrative + Report]

