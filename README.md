## Overview
This CLI triages a bug report + logs (and optionally a mini repo), reproduces the failure with a runnable script, and proposes a root-cause hypothesis with a patch plan. It outputs `output/report.yaml`, `output/repro_test.py`, and `output/trace.log`.

## Input Mode
Option A (Mini-Repo): this repo includes `inputs/bug_report.md`, `inputs/app.log`, and `inputs/mini_repo/`.

## Prerequisites
- Python 3.11+
- `pip install -r requirements.txt`
- Optional: `rg` (ripgrep) for faster log search (a fallback is included)
- LLM API key in `.env`: set `LLM_PROVIDER=groq` + `GROQ_API_KEY` (model `llama-3.3-70b-versatile`)

## Setup
```bash
git clone <repo-url>
cd <repo-folder>
pip install -r requirements.txt
cp .env.example .env
# Edit .env and add your API key (for Groq: GROQ_API_KEY=... and keep MODEL_NAME=llama-3.3-70b-versatile)
```

## Run
```bash
python main.py --bug inputs/bug_report.md --logs inputs/app.log --repo inputs/mini_repo/
```

## Output Files
- `output/report.yaml` — final structured report
- `output/repro_test.py` — generated reproduction script
- `output/trace.log` — full execution trace (all tool + LLM calls)

Note: `output/` is generated on each run and is gitignored by default.

## Reading the Trace
- `[Orchestrator]` (INFO): pipeline transitions
- `[<AgentName>][TOOL]` (DEBUG): tool calls + arguments
- `[<AgentName>][LLM]` (DEBUG): LLM calls (prompt hash + response preview)
- `[<AgentName>][OUTPUT]` (INFO): one-line agent output summary
- `[<AgentName>][ERROR]` (ERROR): caught exceptions inside agents
- `=== ... ===` (INFO): pipeline start/end markers

## Agent Architecture
The pipeline is implemented as a LangGraph `StateGraph`: `triage_node` → `log_analyst_node` → `reproduction_node` → `fix_planner_node` → `reviewer_node` → `report_node`. Nodes never call each other directly; they communicate only by reading/writing a shared `AgentState`.
