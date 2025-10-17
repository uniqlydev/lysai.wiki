# Stage 0 – Pre-requisites Setup

This page confirms the tools and services required before building the LysAI Agentic AI system and shows exactly how they’re configured.

---

## Installed Toolchain

### 1) UV Environment Manager
UV replaces traditional Python environments (`venv`, `pipenv`) with a faster, isolated dependency manager.

**Installation & setup**
```bash
# Install UV (if not installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install project dependencies from pyproject/requirements
uv sync
```

You’ve installed all required packages via UV; no legacy virtualenv is needed.

---

### 2) Docker — Pagila PostgreSQL Database
Docker runs the Pagila sample PostgreSQL database used for query generation, execution, and reflection.

**Setup**
```bash
# Start services (expects infra/docker-compose.yml)
docker compose up -d

# Verify containers
docker ps

# Open a psql shell in the DB container (replace name if different)
docker exec -it pagila-db psql -U postgres
```

**Purpose**
- Structured sandbox for SQL reasoning and MCP tool calls.
- Ground truth for planner → builder → executor → reflector loop.

---

### 3) Gemini API Token
Gemini provides the LLM used for planning, reasoning, and summarization.

**Configuration**
```bash
# .env
GEMINI_API_KEY=your_gemini_api_token_here
```
Ensure your runner loads `.env` (e.g., `uv run env $(cat .env | xargs) python -m graphs.lysai_graph`
or configure your process manager to read it).

---

### 4) SQLite3 — Local Memory Store
SQLite persists reflection logs, query history, and lightweight state.

**Verify**
```bash
sqlite3 --version
```

**Used files**
- `memory_store/memory.db` – episodic/trace storage
- `memory_store/vector_store.faiss` – embeddings for retrieval

---

## Environment Summary

| Component        | Purpose                                   | Status        |
|------------------|--------------------------------------------|---------------|
| UV               | Dependency and environment management      | Installed     |
| Docker + Pagila  | PostgreSQL sandbox database                | Configured    |
| Gemini API       | LLM access for planning/reasoning          | Available     |
| SQLite3          | Local memory and reflection persistence    | Installed     |

---

## Next Step
Proceed to **Stage 1 – Conceptual Foundations** to cover Reactive vs Agentic AI, the Plan–Act–Reflect loop, and memory types before implementing the graph.

---

## Footer
```
──────────────────────────────────────────────
© 2025 LysAI | Built with LangGraph + MCP
Repository: github.com/uniqlydev/lysai
──────────────────────────────────────────────
```
