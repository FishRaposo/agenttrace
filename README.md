# AgentTrace

[![CI](https://github.com/FishRaposo/agenttrace/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/FishRaposo/agenttrace/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**When an AI agent fails, logs tell you *that* it failed. AgentTrace tells you which step broke — even across twenty overlapping requests.**

Agent failures hide in the gaps between steps: a retrieval call returns nothing, a retry masks a timeout, a parallel branch silently dies. AgentTrace records every step of every run, reconstructs what actually happened, and names the failing span with the repair beside it.

[**Open the dashboard**](https://fishraposo.github.io/trace-demo/) — no install, no keys · [Three recorded captures](https://fishraposo.github.io/agenttrace/) · [Case study](docs/portfolio-case-study.md)

![A failed retrieval stage and its recorded error](docs/screenshots/sample-failure-1440.png)

## See it in three minutes

```bash
python -m pip install -r server/requirements-lock.txt
python -m pip install --no-deps -e sdk -e server
(cd dashboard && npm ci)
python examples/run_demo.py          # a run with a failure in the middle
python scripts/portfolio_demo.py     # deterministic evidence bundle
```

Python and Node only — the default path uses SQLite and in-memory realtime. No Docker, no Postgres, no Redis, no credentials.

## What you get

- **Tracing SDK** — dependency-free Python, decorators and context managers, JSONL or HTTP exporters, provider wrappers, replay payloads, deterministic cost tracking. Installs without the server.
- **Collector** — FastAPI + SQLite by default, optional PostgreSQL. Span and cost ingestion, run listing, run diffing, replay, cost summaries, OTLP HTTP/JSON subset.
- **Dashboard** — overlapping request lanes, the failing span with its readable error, the repair beside it, cost view, deterministic playback.
- **Control** — head and tail sampling with stable SHA-256 decisions, persisted alert rules with acknowledge/resolve states, `admin`/`ingestor`/`viewer` roles, redacted audit records.
- **A boundaried workflow** — issue-to-draft-PR with sandboxed edits, protected-branch guards, bounded tests, ordered audit events and an explicit pause before any PR intent. Offline mode never calls GitHub.

## Proof

- **357 tests green**: 174 SDK, 142 server, 41 dashboard unit — plus a Chromium Playwright smoke suite in CI.
- **Reproducible evidence bundle**: `python scripts/portfolio_demo.py` writes `manifest.json` (result + reproducibility hash), canonical `report.json`/`report.md` and `checksums.sha256`; `scripts/verify_portfolio_evidence.py` fails on tampering or golden drift.
- Evidence covers ingestion, OTLP metadata, sampling, cost attribution, alerts, RBAC, redaction, replay and the issue-to-PR refusal paths.

```text
agent code -> SDK -> JSONL or HTTP exporter -> FastAPI collector -> SQLite/PostgreSQL
                                                      |                 |
                                                      +--> realtime ----+--> dashboard
                                                      +--> replay / diff / cost / alerts
                                                      +--> OTLP JSON export
```

## Scope

The dashboard's bundled provider answers and token prices are synthetic, and the UI labels them as such — the concurrency, HTTP export, persistence, sampling and cost math are real. Deferred by design: hosted multi-tenant scheduling, webhook delivery, OTLP protobuf/gRPC, and live GitHub/LLM providers in the issue-to-PR path. The collector ships with local JWT auth; set `AUTH_REQUIRED=true` for anything deployed.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_URL` | `sqlite+aiosqlite:///./data/agenttrace.db` | Local persistence |
| `AUTH_REQUIRED` | `false` | Require JWT on protected routes |
| `REALTIME_BACKEND` | `memory` | `memory` or optional `redis` |
| `TRACE_SAMPLING_MODE` | `off` | `off`, `head` or `tail` |
| `AGENTTRACE_LLM_MODE` | `sim` | Simulation, or opt-in real providers |

Full surface: [deployment](docs/DEPLOYMENT.md), [security](docs/SECURITY.md), [SDK](docs/SDK.md), [compatibility](docs/COMPATIBILITY.md).

## Stack

Python 3.11 · FastAPI · SQLAlchemy · SQLite/PostgreSQL · TypeScript · Next.js dashboard · pytest · ruff · pyright · Playwright

## Part of the stack

[evalforge](https://github.com/FishRaposo/evalforge) — regression testing for RAG and agents · [llm-gateway](https://github.com/FishRaposo/llm-gateway) — routing, guardrails, budgets · [aria-agent](https://github.com/FishRaposo/aria-agent) — approval-gated harness · [WCP-Compliance-Agent-V5](https://github.com/FishRaposo/WCP-Compliance-Agent-V5) — compliance decisions

## License

MIT © Vinícius Raposo · [More work](https://fishraposo.github.io)
