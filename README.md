# RegionGuard

**Geo-Isolated Source-Code Compliance Audit Agent**

> Audit repositories against **India's DPDP Act (2023)**, **GDPR**, **SOC2**, and **HIPAA** — powered by a locally hosted LLM, deterministic scoring, and crash-safe Temporal workflows.

[![CI](https://github.com/LevelVoid/compliance-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/LevelVoid/compliance-agent/actions)

![RegionGuard Audit Results](docs/screenshots/audit-results.png)

---

## Overview

**RegionGuard** scans source-code repositories for privacy, security, and data-governance defects and maps every verified finding to the exact statutory obligation — the framework, clause, penalty exposure, and concrete remediation.

Instead of flooding developers with generic linter warnings or sending proprietary code to external SaaS APIs, RegionGuard runs adjudication against a **regionally hosted, OpenAI-compatible LLM** and verifies every finding through a mechanical hallucination guard before computing a deterministic compliance score.

```text
Score: 0/100   Verdict: CRITICAL EXPOSURE
6 defects · 12 obligations

  src/auth.py:9   HIGH
    Reasonable security safeguards — personal data must not be exposed in logs
      DPDP S.8(5)   Up to INR 250 crore
      GDPR Art. 32  Up to EUR 20M or 4% of global annual turnover
    > logger.info(f"issued session token={token} for user {user['id']}")
```

---

## Screenshots

### 1. Configure Frameworks & Launch an Audit
Select target regulatory frameworks (`DPDP`, `SOC2`, `GDPR`, `HIPAA`), paste a GitHub repository URL, and inspect the active regional compliance policy.

![RegionGuard Dashboard](docs/screenshots/dashboard.png)

### 2. Real-Time File-by-File Scanning
Track live repository cloning and per-file progress as RegionGuard chunks, detects, adjudicates, and validates findings.

![RegionGuard Live Scanning](docs/screenshots/scanning.png)

### 3. Compliance Score & Actionable Findings
Review the deterministic `0–100` score ring, verdict badge, model metadata, and expandable defect cards with verbatim evidence and statutory mapping.

![RegionGuard Audit Results](docs/screenshots/audit-results.png)

---

## Key Capabilities

- **Multi-Framework Statutory Catalog (`controls.yaml`)**: Ships with 10 controls across 4 frameworks — **DPDP** (`S.6`, `S.8(5)`), **GDPR** (`Art. 6`, `Art. 32`), **SOC2** (`CC6.1`, `CC6.6`), and **HIPAA** (`164.312(a)(2)(iv)`). Adding a new framework is a YAML edit.
- **Two-Stage Detection Pipeline**: Fast regex-based candidate detection (`detect.py`) followed by targeted LLM adjudication (`adjudicate.py`). Token spend scales with **suspects found**, not repository size — clean files cost zero tokens.
- **4-Check Hallucination Guard (`validate.py`)**: Every LLM finding must pass four mechanical gates before entering the report:
  1. `confidence >= 0.5`
  2. Quoted evidence appears **verbatim** in the inspected source code
  3. Reported line number falls within the adjudicated chunk
  4. Content-hashed finding ID is deduplicated
- **Deterministic, Audit-Ready Scoring (`score.py`)**: Model-free scoring (`HIGH: -25`, `MEDIUM: -12`, `LOW: -5`, floored at `0`) so the same commit always produces the same verdict (`90–100 COMPLIANT`, `70–89 AT RISK`, `40–69 NOT COMPLIANT`, `0–39 CRITICAL EXPOSURE`).
- **Crash-Safe Durable Execution (`workflows/`)**: Optional Temporal workflow layer with heartbeats, content-keyed write-once artifacts, and `continue_as_new` cursoring for large repositories.
- **Pluggable Alerting (`notify/`)**: Deduplicated notifications via local JSONL outbox (default), Slack webhooks, or NudgeBee CloudOps gateway.

---

## Architecture

RegionGuard is structured as a strict layered system. The pure analysis core (`pipeline/`) has zero dependencies on Temporal or notification transports.

```text
┌───────────────────────────────────────────────────────────────────────┐
│  Web UI  (Next.js 16 · client/)                                       │
│  Framework picker · Live progress bar · Score ring · Defect cards     │
└───────────────────────────┬───────────────────────────────────────────┘
                            │ REST API
┌───────────────────────────▼───────────────────────────────────────────┐
│  FastAPI Server  (api.py)                                             │
│  POST /api/audit · GET /api/audit/{id} · GET /api/audits · /health    │
└──────┬──────────────────────────────────────────────────────┬─────────┘
       │ direct (dev / CLI)                                   │ durable (prod)
┌──────▼──────────┐                               ┌───────────▼──────────────┐
│  audit.py (CLI) │                               │  Temporal Workflow       │
│  audit_repo()   │                               │  ComplianceAuditWorkflow │
└──────┬──────────┘                               └───────────┬──────────────┘
       │                                                      │
┌──────▼──────────────────────────────────────────────────────▼───────────────┐
│                         pipeline/  (pure functions)                         │
│                                                                             │
│  snapshot.py  →  chunk.py  →  detect.py  →  adjudicate.py  →  validate.py  │
│  (clone/scan)    (split)      (regex)       (LLM call)        (4-check gate)│
│                                                                             │
│                        score.py  (deterministic report)                     │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │
            ┌──────────────────────┼─────────────────────────┐
            ▼                      ▼                         ▼
    notify/outbox.py       notify/slack.py         notify/nudgebee.py
    (JSONL · default)      (Webhook)               (CloudOps gateway)
```

---

## Quickstart

### 1. Install Dependencies

```bash
# Python backend
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

# Next.js frontend
npm --prefix client install
```

### 2. Configure Environment

```bash
cp .env.example .env
# Edit .env with your OpenAI-compatible LLM endpoint and key
```

| Variable | Required | Default | Description |
|---|---|---|---|
| `LLM_BASE_URL` | Yes | — | OpenAI-compatible base URL ending in `/v1` |
| `LLM_API_KEY` | If auth required | — | API key for the model endpoint |
| `LLM_MODEL` | Yes | — | Model ID exposed by the endpoint |
| `MOCK_LLM` | No | `0` | Set `1` for deterministic offline mock mode |
| `NUDGEBEE_MODE` | No | `outbox` | Alert transport: `outbox` \| `slack` \| `webhook` |
| `SLACK_WEBHOOK_URL` | If `slack` | — | Slack incoming webhook URL |
| `NUDGEBEE_WEBHOOK_URL` | If `webhook` | — | NudgeBee POST endpoint |
| `MAX_FILES` | No | `12` | Maximum files audited per run |
| `CORS_ORIGIN` | No | `http://localhost:3000` | Allowed frontend origin for FastAPI |

### 3. Run the Application

**Web UI + API (synchronized dev runner):**
```bash
./start.sh        # or: npm run dev / make dev
# Dashboard: http://localhost:3000
# API:       http://localhost:8000
```

**CLI (offline demo using bundled fixtures — no LLM required):**
```bash
MOCK_LLM=1 python audit.py run --path fixtures/bad --frameworks DPDP,SOC2
# → 0/100  CRITICAL EXPOSURE  (6 defects · 12 obligations)

MOCK_LLM=1 python audit.py run --path fixtures/fixed --frameworks DPDP,SOC2
# → 100/100  COMPLIANT
```

**CLI (live repository audit):**
```bash
python audit.py probe
python audit.py run --clone OWASP/NodeGoat --frameworks DPDP,SOC2 --max-files 8
```

**Durable Temporal Workflow:**
```bash
./bin/temporal server start-dev                                     # terminal 1
python -m workflows.worker                                          # terminal 2
python -m workflows.start --path fixtures/bad --frameworks DPDP,SOC2
```

**Run Smoke Tests (no GPU, no network):**
```bash
python -m unittest tests/smoke.py
```

---

## Project Structure

```text
├── api.py                  FastAPI HTTP bridge for the web dashboard
├── audit.py                Standalone CLI entrypoint
├── settings.py             Environment configuration
├── controls.yaml           Compliance catalog (4 frameworks, 10 controls)
├── start.sh                Synchronized backend (:8000) + frontend (:3000) runner
├── pipeline/               Pure analysis engine
│   ├── snapshot.py         Shallow git clone & source discovery
│   ├── chunk.py            Function-level file chunking
│   ├── detect.py           Regex suspect detectors (5 detectors)
│   ├── adjudicate.py       Structured LLM adjudication
│   ├── validate.py         4-check validation gate & deduplication
│   ├── score.py            Deterministic scoring & report rendering
│   ├── catalog.py          In-memory loader for controls.yaml
│   └── engine.py           Per-file audit orchestrator
├── workflows/              Temporal durable execution layer
│   ├── audit_workflow.py   ComplianceAuditWorkflow & activities
│   ├── worker.py           Temporal worker entrypoint
│   └── start.py            Durable workflow CLI runner
├── notify/                 Alerting adapters (outbox, Slack, NudgeBee)
├── client/                 Next.js 16 web dashboard (RegionGuard UI)
├── fixtures/               Bundled bad/ and fixed/ demo repositories
├── tests/smoke.py          Offline smoke test suite
└── docs/                   Architecture specs & UI screenshots
```

---

## Roadmap

| Status | Milestone |
|---|---|
| ✅ Shipped | Two-stage detect → adjudicate pipeline, 4-check validation gate, 10 controls across DPDP/GDPR/SOC2/HIPAA |
| ✅ Shipped | Deterministic scoring, FastAPI backend, Next.js 16 RegionGuard dashboard |
| ✅ Shipped | Temporal durable workflow (`continue_as_new`, crash recovery) & Slack/NudgeBee/outbox notifiers |
| 🔲 Planned | **Supermemory** cross-run deduplication, compliance score trends, and RAG over historical audits |
| 🔲 Planned | **GitHub App & SARIF** code scanning integration, PR annotations, and Ed25519-signed attestations |
| 🔲 Planned | **Geo-Cell Deployment** with regional Temporal, object store, and local vLLM inference per jurisdiction |

---

*Indicative compliance guidance for engineering review only. Not legal advice.*
