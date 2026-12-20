### Hi, I'm Thinh

**AI Automation & Agent Engineer** in Ho Chi Minh City, Vietnam.
I build production LLM agents, deterministic automation, and retail data pipelines where **code owns facts and safety gates, models handle language reasoning, and humans approve risky writes**.

#### Featured Public Projects

| Project | What it solves | Live / Proof |
|---|---|---|
| **[fashion-cs-chatbot](https://github.com/trngthnh369/fashion-cs-chatbot)** | Vietnamese Messenger CS agent that never lets the LLM state a price, stock level, or policy; LangGraph runs 15 typed tools (`PostgreSQL/pgvector` + FTS), code renders facts via a Postgres durable queue/outbox with safe staff takeover and Redis budget caps. | **[Live Replay](https://trngthnh369.github.io/fashion-cs-chatbot/)** · `1,988/1,988` tests passing (Docker Postgres + Redis) · `25/25` Tier-1 (scripted model, 0 fact leaks) · Recall@5 `0.92` accented / `0.88` teencode |
| **[proposal-agent-demo](https://github.com/trngthnh369/proposal-agent-demo)** | E-commerce proposal & quote drafting agent (FastAPI + LangGraph + PostgreSQL/`pgvector` + React/TS) with code quality gates, crash-safe HITL review, idempotent Jira/CRM delivery, and one-command keyless mock mode (`docker compose up --wait`). | `10/10` frozen eval (`1.000` outcome & retrieval hit) · `324` backend + `32` UI tests · Playwright E2E + kill-matrix hardening + multi-arch GHCR CI green |
| **[issue-to-pr-agent-demo](https://github.com/trngthnh369/issue-to-pr-agent-demo)** | Closed-loop coding agent turning seeded issues into reviewed PRs (humans merge): 3 stdio MCP servers, no-network read-only Docker sandbox (`512 MB`), role-scoped secret/write guards, and pre-call budget ledger. | 20 frozen seeds (13 eval, 4 dev, 3 prompt-injection guardrails) verified in scripted mode |
| **[n8n-retail-templates](https://github.com/trngthnh369/n8n-retail-templates)** | Three zero-credential retail workflows (POS data-quality alerts, hero-size stockout transfer proposals with human approval, facts-only daily sales brief) keeping math in deterministic JS nodes. | Validated offline & executed E2E on clean `n8n 2.48.4` |
| **[n8nctl](https://github.com/trngthnh369/n8nctl)** & **[n8nkit](https://github.com/trngthnh369/n8nkit)** | `kubectl`-style TypeScript CLI (`@trngthnh369/n8nctl` v1.9.0, MIT) with a 7-layer offline workflow validator + Claude Code lifecycle plugin (21 skills, 4 fail-closed production/secret guards). | Published on npm · CI green |
| **[haravan-cli](https://github.com/trngthnh369/haravan-cli)** | Agent-first TypeScript CLI for the Haravan e-commerce API (JSON/NDJSON output, semantic exit codes, schema introspection). | `44/44` + `38/38` unit tests passing |

#### Production Systems at Work (Private Enterprise Repos)

Running across **5 markets, 60+ stores, and ~200 staff**:

- **Executive briefing & ops alert bots (4 markets):** Automated morning briefs on Zalo, LINE, WhatsApp, and Telegram with a 4-stage code verification check against SQL sources (`43/43` measured days).
- **POS incomplete-order alerts & LLM routing (60+ stores):** Real-time alerts (`99.9%` successful runs across `~12,000` runs/market) and 1 centralized config for `42` LLM jobs (failover, PII redaction, tool access controls); shift lag `30d -> 1-2d` and `-78%` model cost on that job.
- **Stock allocation & retail data warehouse (5 markets):** Pull-only idempotent ETL syncing 7+ POS/ecom/ad sources into SQL Server Unified Views, powering `63`-location allocation (human approval) and a `22`-point SQLite state machine.
- **Store payroll checker & eContract onboarding (in pilot, ~200 staff):** Python timesheet-vs-payroll engine (`106` test files) and BKAV eContract API onboarding pilot.
- **Multi-market AI SEO & n8n fleet (VN, CA, TH):** Generate, 7-criteria score, and fail-closed rewrite loop with quota auto-pause alongside `21` active n8n workflows (`~310` runs/day, `99.8%` success).

#### Engineering Principles & Stack

- **Principles:** Code verifies numbers; LLM interprets language; humans approve external writes; test scripted before spending API credit.
- **Stack:** Python 3.12 · TypeScript / Node.js · FastAPI · LangGraph · SQL Server · PostgreSQL / `pgvector` · Redis · SQLite · Docker · n8n · Claude Code / Codex / MCP · Linux `cron/systemd` · GitHub Actions CI.
- **Contact:** [LinkedIn](https://linkedin.com/in/trngthnh369) · `truongthinhnguyen30303@gmail.com`
