# 🧠 LysAI Wiki

Welcome to the **LysAI Wiki** — the central hub documenting my journey in building an **Agentic AI System** from scratch.  
This wiki serves as a living roadmap — from conceptual foundations to implementation, experiments, and reflections.

---

## 🚀 Project Overview

> *"An AI agent that plans, acts, reflects, and learns from its experiences — built step-by-step with LangGraph, MCP, and PostgreSQL (Pagila)."*

The purpose of **LysAI** is to develop a deeper understanding of **agentic systems** — systems that can think, reason, and act autonomously.  
This journey started as a hackathon project and evolved into a structured learning initiative.

---

## 🗂️ Wiki Navigation

| Section | Description |
|----------|--------------|
| **Home** | Overview and introduction to the LysAI project |
| **Reactive and Agentic AI System** | Comparison of AI paradigms and their evolution |
| **Welcome to LysAI!** | The official project welcome page |
| **Stage 0 – Pre-requisites** | Environment setup and repository structure |
| **Stage 1 – Conceptual Foundations** | Core ideas: plan-act-reflect, LangGraph, agentic behavior |
| **Stage 2 – Tooling & Setup** | Setting up LangGraph, MCP SDK, and Pagila |
| **Stage 3 – Agentic Loop** | Building the Planner → Executor → Reflector workflow |
| **Stage 4 – Memory & Reflection** | Implementing episodic memory and adaptive reasoning |
| **Stage 5 – Evaluation & Visualization** | Measuring agent performance and visualizing insights |

---

## 🧩 System Blueprint

```mermaid
flowchart TD
    subgraph AGENTIC_AI["Agentic AI System"]
    U[User Query] --> P[Planner Node]
    P --> Q[QueryBuilder Node]
    Q --> E[Executor Node]
    E -->|Results| S[Summarizer Node]
    E -->|Error| R[Reflector Node]
    R --> Q
    S --> O[Output Narrative + PDF Report]
    end

    subgraph MEMORY["Memory & Reflection"]
    R --> M1[Short-Term Memory]
    R --> M2[Episodic Memory]
    R --> M3[Semantic Memory]
    end

    style AGENTIC_AI fill:#0f172a,stroke:#2563eb,stroke-width:1px,color:#f8fafc
    style MEMORY fill:#1e293b,stroke:#38bdf8,stroke-width:1px,color:#f1f5f9