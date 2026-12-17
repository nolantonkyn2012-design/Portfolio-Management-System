# PE / Private Credit Portfolio Monitor

Learning project: ingest inconsistent financials from portfolio companies, normalize them to a standard schema, and show insights to portfolio managers.

## Stack
Python 3.11+, FastAPI backend, pandas for data work, SQLite storage, simple web dashboard (FastAPI + Jinja/HTMX or a small React app), pytest.

## Layout
- `src/generator/`  fake company data and ground truth
- `src/backend/`    ingestion, schema mapping, analytics, API
- `src/frontend/`   dashboard
- `tests/`          pytest suites
- `data/raw/`       generated messy files (inputs)
- `data/truth/`     ground-truth standardized values (used by QA only)
- `docs/schema.md`  the standard schema (source of truth, owned by the orchestrator)

## Rules
- All data is fake. Never add real company data.
- The standard schema in `docs/schema.md` is the contract. Change it only through the orchestrator.
- Anything the mapper is unsure about goes to a review queue; never guess silently.
- Every insight must link back to its source figure (file, sheet/page, cell/line).
- Keep commits small, with clear messages.

## Team
Subagents live in `.claude/agents/`: orchestrator, data-generator, backend-dev, frontend-dev, qa.
