# OpsVerse — Startup Guide

## Prerequisites

- **Python 3.8+** (pre-installed on macOS)
- A modern web browser (Chrome recommended)
- No additional packages or `pip install` required — runs entirely on Python standard library

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/ajyysingh/opsverse.git
cd opsverse

# 2. Seed the database (creates trade_ops.db with sample data)
python3 data/seed_database.py

# 3. Start the server
python3 backend/server_stdlib.py

# 4. Open in browser
open http://localhost:5000
```

The health indicator in the top-right corner should turn green once the API connects.

## Port Conflict

macOS AirPlay Receiver sometimes occupies port 5000. If you see `Address already in use`, either disable AirPlay Receiver in **System Settings > General > AirDrop & Handoff**, or run on a different port:

```bash
python3 backend/server_stdlib.py 8080
# Then open http://localhost:8080
```

## Sample Database

The seed script creates:

| Table          | Records | Description                        |
|----------------|---------|------------------------------------|
| trades         | 52      | Mix of SETTLED, FAILED, PENDING    |
| trade_logs     | ~120    | Event logs with error codes        |
| tax_records    | 36      | 1099-Q withholding data            |
| counterparties | 6       | Goldman, JP Morgan, Barclays, etc. |
| instruments    | 8       | AAPL, MSFT, TSLA, bonds, FX       |

Intentional discrepancies are seeded for demo purposes (over-withholding on T10005, missing withholding type on T10092, wrong tax rates on T10010/T10015).

## Demo Walkthrough

Once the UI loads, use the **Quick Actions** in the sidebar or type your own queries:

### 1. Trade Failure Investigation
> Trade T10005 failed settlement. Investigate root cause.

Shows trade details, error patterns, 3 related failures with counterparty CP003, root cause analysis with HIGH severity, and 5 actionable recommendations.

### 2. 1099-Q Tax Review
> Validate tax withholding compliance for trade T10005.

Displays compliance status, principal/earnings/tax breakdown, and withholding validation with variance analysis (+$15.50 over-withheld).

### 3. Operations Report
> Generate operations report with metrics overview.

Returns total trades, failure rate, counterparty risk scores (CP003 and CP001 flagged HIGH at 44%), and daily failure breakdown.

### 4. Natural Language SQL
> How many trades failed this month?

Translates to SQL, validates for safety, executes, and returns results. Also try:
- *Show all trades for counterparty CP003*
- *List failed trades with error code ERR-SETTLE-001*

### 5. SQL Safety Demo
> DROP TABLE trades; SELECT * FROM trades

Demonstrates that destructive queries are blocked — the dangerous keyword is detected and the query is rejected while the database remains intact.

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌────────────────┐
│  React SPA  │────▶│  HTTP Server │────▶│  Orchestrator  │
│  (Browser)  │◀────│  (stdlib)    │◀────│  (4-step AI)   │
└─────────────┘     └──────────────┘     └────────┬───────┘
                                                   │
                    ┌──────────────────────────────┤
                    ▼              ▼                ▼
            ┌──────────┐  ┌────────────┐  ┌──────────────┐
            │  Trade    │  │  Tax 1099  │  │  Reporting   │
            │  Failure  │  │  Validator │  │  Agent       │
            └──────────┘  └────────────┘  └──────────────┘
                    ▼              ▼                ▼
            ┌──────────┐  ┌────────────┐  ┌──────────────┐
            │  NL-SQL   │  │  Log       │  │  Attribute   │
            │  Agent    │  │  Analyzer  │  │  Check       │
            └──────────┘  └────────────┘  └──────────────┘
```

**Pipeline:** Classify Intent → Generate Plan → Execute Agents → Synthesize Response

## Running Tests

```bash
python3 test_all_agents.py
```

Runs 73 end-to-end tests covering all agents, safety checks, edge cases, and frontend serving. The server must be running on port 5000 before executing tests.

## Project Structure

```
opsverse/
├── backend/
│   ├── agents/
│   │   ├── base_agent.py          # BaseAgent + AgentResult
│   │   ├── registry.py            # Agent registry (6 agents)
│   │   ├── trade_failure_agent.py # Root cause analysis
│   │   ├── tax_validator_agent.py # 1099-Q compliance
│   │   ├── reporting_agent.py     # Ops metrics & risk
│   │   ├── sql_agent.py           # NL-to-SQL (581 lines)
│   │   ├── log_analyzer_agent.py  # Stub
│   │   └── attribute_check_agent.py # Stub
│   ├── models/
│   │   └── database.py            # SQLite helper
│   ├── services/
│   │   ├── llm_service.py         # Intent classification + synthesis
│   │   └── orchestrator.py        # 4-step pipeline + audit trail
│   └── server_stdlib.py           # HTTP server (no Flask needed)
├── frontend/
│   └── index.html                 # React 18 SPA (dark theme)
├── data/
│   └── seed_database.py           # Sample data generator
├── test_all_agents.py             # 73 E2E tests
├── AGENTS.md                      # Agent developer documentation
└── STARTUP.md                     # This file
```
