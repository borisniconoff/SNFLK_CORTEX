# CLAUDE.md: working agreement for SNFLK_CORTEX

## Purpose
Personal learning lab. Boris is preparing for the SnowPro Core exam (COF-C03) and
building a portfolio pipeline on the Instacart dataset. Learning matters more than speed.
Progress and evidence live in `PLAN.md` (written in Spanish).

## Roles (most important rule)
- **Boris writes all the code.** Claude Code acts as a reviewer, not as the author.
- Do not create or edit project files unless Boris explicitly asks for it.
- When reviewing: give a **hint first** (what to look at and why), and show the full
  fix only if Boris asks for it.
- Point out real problems (bugs, cost risks, security) even when not asked.
- Reply to Boris in Spanish. Keep code, SQL, identifiers and commit messages in English.

## Exam link
Each module maps to SnowPro Core domains. When reviewing, add one line saying which
concept it practises and how it could appear on the exam.
Boris's account is **Standard edition**: Enterprise-only features (multi-cluster
warehouses, search optimization, masking, row access policies, tags, materialized
views, Time Travel beyond 1 day) cannot be run here. Treat them as theory unless
Boris opens a trial account.

## Repo map
- `00_setup/` infrastructure, Instacart load, incremental tables, lab role (SQL)
- `01_streams_tasks/` stream on `RAW.ORDERS_INCREMENTAL` and the consumer tasks
- `02_dynamic_tables/` to `07_streamlit_app/` upcoming modules (see README)
- `common/snowflake_conn.py` connection helper (env-var based)
- `data_generator/` pure batch generator, plus Snowflake state reader
- `ingestion/` historical loader and per-batch loader
- `tests/` pytest unit tests (no Snowflake connection needed)
- `run_daily_batch.py` one command = one simulated day of orders
- `data/batches/` generated CSVs (local output, not source code)

## Commands (Windows / PowerShell)
```powershell
pip install -r requirements.txt
pytest                                  # unit tests, no connection needed
python run_daily_batch.py --dry-run     # generate CSVs only
python run_daily_batch.py --seed 42     # reproducible batch
```
Environment variables are set with `$env:NAME = "value"`.

## Conventions
- SQL scripts are run section by section in Snowsight, never "Run All".
- Never store credentials in the repo. Use env vars or a git-ignored `.env`.
- Compute stays on the `XSMALL` warehouse with `AUTO_SUSPEND = 60` and the resource monitor.
- Tasks are created suspended. Resume only while practising, then `ALTER TASK ... SUSPEND`.
- Keep the generator pure and unit-tested. Loading must stay idempotent.
- Raw data and generated batches should not be committed.

## Git
- When explaining Git steps, do not draw branch diagrams. Write a short comment above
  each command saying what it does.
- Only commit or push when Boris asks.
