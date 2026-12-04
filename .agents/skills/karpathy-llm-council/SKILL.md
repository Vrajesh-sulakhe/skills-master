---
name: karpathy-llm-council
description: Orchestrates Andrej Karpathy's 3-stage LLM Council deliberation workflow (parallel first opinions, anonymized peer review and ranking, and Chairman synthesis) and sets up or extends the karpathy/llm-council OpenRouter FastAPI/React application. Use when comparing multiple LLMs side by side, running anonymized peer-reviewed model consensus, or configuring/running the llm-council app.
---

# Karpathy LLM Council

Implements the 3-stage multi-LLM deliberation architecture from [`karpathy/llm-council`](https://github.com/karpathy/llm-council), where multiple models answer independently, review and rank each other's anonymized outputs, and a Chairman model synthesizes the final response.

---

## When to Use This Skill
- Comparing answers across multiple frontier LLMs or agent personas on a complex question, architecture decision, or reading/research task.
- Running anonymized peer review so evaluators cannot play favorites based on model identity.
- Setting up, configuring, or extending the local `karpathy/llm-council` web application (FastAPI + React/Vite + OpenRouter).

---

## Mode A: 3-Stage Council Deliberation Workflow

Use this checklist when running a council deliberation directly in an agent session (e.g., via parallel subagents or OpenRouter API calls):

- [ ] **Stage 1 — First Opinions (Parallel)**: Send the exact user prompt independently to each council member. Collect every response without cross-contamination.
- [ ] **Stage 2 — Anonymized Peer Review & Ranking**:
  - Strip model/agent identities and label outputs as `Response A`, `Response B`, `Response C`, etc. Store the `label_to_model` mapping privately.
  - Ask each council member to evaluate accuracy and insight for every anonymized response and end with a strict `FINAL RANKING:` numbered list:
    ```text
    FINAL RANKING:
    1. Response C
    2. Response A
    3. Response B
    ```
  - De-anonymize client-side/for display only after rankings are collected, and compute aggregate average rank positions across all evaluators.
- [ ] **Stage 3 — Chairman Final Synthesis**: Provide the designated Chairman with the original query, all Stage 1 responses, and all Stage 2 peer evaluations/aggregate rankings to compile a single authoritative final answer.
- [ ] **Graceful Degradation**: If one model fails or times out, continue deliberation with the remaining successful responses rather than failing the entire council.

---

## Mode B: Local App Setup & Architecture (`karpathy/llm-council`)

### 1. Clone & Install Dependencies
```bash
git clone git@github.com:karpathy/llm-council.git
cd llm-council
uv sync
cd frontend && npm install && cd ..
```

### 2. Configure API Key & Models
Create `.env` in the project root:
```bash
OPENROUTER_API_KEY=sk-or-v1-...
```
Customize `COUNCIL_MODELS` and `CHAIRMAN_MODEL` in `backend/config.py`.

### 3. Run the Application
- **Combined start script**: `./start.sh`
- **Manual**:
  - Backend (port `8001`, run from project root to preserve relative imports):
    ```bash
    uv run python -m backend.main
    ```
  - Frontend (port `5173`):
    ```bash
    cd frontend && npm run dev
    ```

### Key Architecture Notes
- **Backend (`backend/`)**: `openrouter.py` (async `httpx` parallel queries), `council.py` (`stage1_collect_responses`, `stage2_collect_rankings`, `stage3_synthesize_final`, `parse_ranking_from_text`, `calculate_aggregate_rankings`), `storage.py` (JSON conversations in `data/conversations/`), `main.py` (FastAPI on port `8001` with CORS for `localhost:5173` and `localhost:3000`).
- **Frontend (`frontend/src/`)**: Tabbed inspection for Stage 1 responses, Stage 2 raw evaluations + client-side de-anonymization + extracted rankings, and Stage 3 Chairman synthesis.
