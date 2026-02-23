# TradeOps AI — Agent Documentation

> **Version**: 1.0 | **Updated**: 2026-02-21
> Comprehensive reference for all agents in the Trade Operations Automation platform.

---

## Architecture Overview

The system uses an **Agentic AI Orchestrator** that follows a 4-step pipeline:

1. **Classify Intent** — Determine what the user is asking (trade failure, tax review, report, etc.)
2. **Generate Plan** — Select which agents to execute and in what order
3. **Execute Agents** — Run each agent with database context and parameters
4. **Synthesize Response** — Combine findings from all agents into a unified summary

### Agent Registry

All agents are registered in `backend/agents/registry.py`. The orchestrator looks up agents by name via `get_agent(name)`.

### Base Interface

Every agent extends `BaseAgent` and implements:

```python
class BaseAgent:
    name: str           # Unique identifier (e.g., 'trade_failure_agent')
    description: str    # Human-readable purpose
    read_only: bool     # Whether agent only reads data (True for all current agents)

    def execute(self, context: dict, params: dict) -> dict:
        """
        Args:
            context: {'db': DatabaseHelper, 'request_id': str, 'intent': Intent, ...}
            params: Agent-specific parameters from the plan

        Returns:
            AgentResult.to_dict() → {
                'agent_name': str,
                'success': bool,
                'findings': [{'type': str, 'data': any, ...}],
                'error': str | None,
                'metadata': dict
            }
        """
```

---

## Agent 1: Trade Failure Agent

**File**: `backend/agents/trade_failure_agent.py`
**Name**: `trade_failure_agent`
**Purpose**: Investigates why a specific trade failed settlement.

### Parameters

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `trade_id` | str | Yes | Trade ID to investigate (e.g., `T10005`) |

### Findings

| Type | Data Shape | Description |
|------|-----------|-------------|
| `trade_details` | `{trade_id, status, counterparty, instrument, quantity, price, side, ...}` | Full trade record |
| `error_patterns` | `[{error_code, message, timestamp, source}]` | Error log entries for this trade |
| `related_failures` | `[{trade_id, counterparty, error_code, status, created_at}]` | Other trades with same error pattern |
| `root_cause_analysis` | `{root_cause: str, severity: str, recommendations: [str]}` | AI-determined root cause |

### Metadata

- `root_cause`: Short root cause string
- `severity`: `HIGH` / `MEDIUM` / `LOW`
- `related_failures_count`: Number of related failures found

### Intent Trigger

Keywords: `failure`, `error`, `issue`, `failed`, `problem`, `what happened`, `root cause`

---

## Agent 2: 1099-Q Tax Review Agent

**File**: `backend/agents/tax_validator_agent.py`
**Name**: `tax_validator_agent`
**Purpose**: Validates tax withholding on trades and checks 1099-Q compliance. Designed for 529 education savings plan distributions.

### Parameters

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `trade_id` | str | No | Specific trade to validate (omit for portfolio-wide scan) |
| `validate_1099_q` | bool | No | Enable 1099-Q specific compliance checks |

### Findings

| Type | Data Shape | Description |
|------|-----------|-------------|
| `tax_record_summary` | `{trade_id, principal, earnings, tax_rate, tax_amount, withholding_type, record_count}` | Tax record overview |
| `withholding_validation` | `{expected_tax, actual_tax, variance, variance_pct, status}` | Withholding math check |
| `compliance_check` | `{checks: [{name, status, detail}], overall: str}` | 1099-Q compliance checklist |
| `tax_discrepancies` | `[{type, description, severity, ...}]` | Found discrepancies |
| `recommendations` | `[{action, description, priority}]` | Remediation steps |

### Validation Logic

- **Withholding check**: `expected = earnings × tax_rate`, compare with `tax_amount`
- **Variance classification**: `exact_match` (0%), `minor_variance` (<1%), `under_withholding`, `over_withholding`
- **1099-Q compliance**: Record exists, withholding_type present, principal = qty × price, rate in valid range

### Intent Trigger

Keywords: `tax`, `1099`, `withholding`, `wtax`, `compliance`, `529`

---

## Agent 3: Reporting Agent

**File**: `backend/agents/reporting_agent.py`
**Name**: `reporting_agent`
**Purpose**: Generates aggregated operations reports — failure summaries, counterparty risk scores, settlement metrics.

### Parameters

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `report_type` | str | No | `daily_summary`, `counterparty_risk`, or `full` (default: `full`) |
| `days_back` | int | No | Lookback window in days (default: 30) |

### Findings

| Type | Data Shape | Description |
|------|-----------|-------------|
| `daily_failure_summary` | `[{date, total, failed, failure_rate}]` | Day-by-day failure counts |
| `counterparty_risk` | `[{counterparty, total_trades, failed_trades, failure_rate, risk_level}]` | Per-counterparty risk ranking |
| `settlement_metrics` | `{on_time, late, failed, on_time_rate}` | Settlement performance |
| `error_distribution` | `[{error_code, count, percentage}]` | Top error codes |
| `report_summary` | `{total_trades, failed_trades, failure_rate, high_risk_counterparties}` | Executive summary |

### Risk Levels

- **HIGH**: Failure rate ≥ 10%
- **MEDIUM**: Failure rate ≥ 5%
- **LOW**: Failure rate < 5%

### Intent Trigger

Keywords: `report`, `summary`, `metrics`, `dashboard`, `risk`, `daily`, `overview`

---

## Agent 4: NL-to-SQL Agent

**File**: `backend/agents/sql_agent.py`
**Name**: `sql_agent`
**Purpose**: Converts natural language questions into safe, read-only SQL queries against the trade database.

### Parameters

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `query` | str | Yes | Natural language question |

### Findings

| Type | Data Shape | Description |
|------|-----------|-------------|
| `query_analysis` | `{original_query, detected_entities, query_type}` | NL parsing results |
| `generated_sql` | `{sql, tables_used, safety_validated}` | The generated SQL |
| `query_results` | `{columns, rows, row_count}` | Actual query results |
| `result_summary` | `{row_count, column_count, execution_time_ms, summary}` | Results metadata |

### Safety Features

- **Table whitelist**: Only `trades`, `trade_logs`, `tax_records`, `counterparties`, `instruments` are queryable
- **DDL/DML blocking**: Regex-blocks `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `CREATE`, `ATTACH`
- **Row limit**: Maximum 500 rows returned
- **Timeout**: 5-second query execution limit
- **Read-only**: All queries are validated to be SELECT-only

### Pattern-Based SQL Generation

| User Pattern | Generated SQL |
|-------------|---------------|
| "how many trades failed" | `SELECT COUNT(*) FROM trades WHERE status = 'FAILED'` |
| "show trades for CP003" | `SELECT * FROM trades WHERE counterparty = 'CP003'` |
| "total value of settled trades" | `SELECT SUM(quantity * price) FROM trades WHERE status = 'SETTLED'` |
| "list all counterparties" | `SELECT * FROM counterparties` |

### Intent Trigger

Keywords: `query`, `search`, `find`, `list`, `show`, `count`, `how many`, `total`, `average`

---

## Agent 5: Attribute Check Agent (Stub)

**File**: `backend/agents/attribute_check_agent.py`
**Name**: `attribute_check_agent`
**Purpose**: Validates trade attributes against reference data. *(Currently a stub — returns mock data.)*

---

## Agent 6: Log Analyzer Agent (Stub)

**File**: `backend/agents/log_analyzer_agent.py`
**Name**: `log_analyzer_agent`
**Purpose**: Analyzes trade logs for error patterns and anomalies. *(Currently a stub — returns mock data.)*

---

## How to Add a New Agent

1. **Create the agent file** in `backend/agents/`:

```python
from .base_agent import BaseAgent, AgentResult

class MyNewAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name='my_new_agent',
            description='What this agent does',
            read_only=True,
        )

    def execute(self, context, params):
        db = context['db']
        # ... your logic ...
        return AgentResult(
            agent_name=self.name,
            success=True,
            findings=[
                {'type': 'my_finding_type', 'data': {...}},
            ],
            metadata={'key': 'value'},
        ).to_dict()
```

2. **Register it** in `backend/agents/registry.py`:

```python
from .my_new_agent import MyNewAgent

# Add to the agents list in initialize_agents():
agents = [
    ...,
    MyNewAgent(),
]
```

3. **Add intent routing** in `backend/services/llm_service.py`:
   - Add a new entry in `INTENT_PATTERNS`
   - Add a routing case in `generate_plan()`
   - Add synthesis logic in `synthesize_response()`

4. **Add frontend rendering** in `frontend/index.html`:
   - Create a new `MyAgentResults` React component
   - Add a conditional render in `InvestigationResults`

---

## Database Schema

| Table | Key Columns | Purpose |
|-------|------------|---------|
| `trades` | `trade_id`, `status`, `counterparty`, `instrument`, `quantity`, `price`, `error_code` | Core trade records |
| `trade_logs` | `trade_id`, `timestamp`, `level`, `source`, `event_type`, `message` | Structured event logs |
| `tax_records` | `trade_id`, `principal`, `earnings`, `tax_rate`, `tax_amount`, `withholding_type` | Tax withholding records |
| `counterparties` | `counterparty_id`, `name`, `lei`, `country`, `status`, `max_exposure` | Reference data |
| `instruments` | `instrument_id`, `name`, `type`, `exchange`, `currency` | Instrument reference data |
| `audit_trail` | `request_id`, `step`, `agent_name`, `agent_output`, `status` | Investigation audit log |

---

## Security Considerations

- All agents are **read-only** by design — no agent can modify the database
- The SQL agent blocks all DDL/DML operations and uses a table whitelist
- API input is validated (empty text rejected, JSON parsing errors handled)
- The orchestrator wraps all agent execution in try/catch to prevent cascading failures
- Audit trail records every step for compliance and debugging
