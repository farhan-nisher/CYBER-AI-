# NEXORA Cyber AI

**AI-Powered Cybersecurity Analysis & Threat Intelligence Platform**

> *Detect Threats. Understand Risks. Defend Smarter.*

NEXORA Cyber AI is a self-hosted, **defensive** security platform for SOC analysts, blue teams and security-minded engineers. It turns raw logs, packet captures, suspicious emails and files, and vulnerability-scanner reports into evidence-backed alerts, correlated incidents and professional reports. Detection is **deterministic** (rules, Sigma, statistics, correlation); AI is used only to explain findings, summarise incidents and write reports.

[![CI](https://img.shields.io/badge/CI-GitHub_Actions-blue)](.github/workflows/ci.yml) ![License: MIT](https://img.shields.io/badge/license-MIT-green) ![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue) ![Next.js 14](https://img.shields.io/badge/next.js-14-black)

---

## Contents
[Introduction](#introduction) · [Objectives](#objectives) · [Features](#features) · [Screenshots](#screenshots) · [Tech stack](#tech-stack) · [System architecture](#system-architecture) · [Agent architecture](#agent-architecture) · [Installation](#installation) · [Environment configuration](#environment-configuration) · [API documentation](#api-documentation) · [Docker setup](#docker-setup) · [Usage](#usage) · [Security considerations](#security-considerations) · [Roadmap](#roadmap) · [Contributing](#contributing) · [License](#license)

---

## Introduction

Security teams drown in telemetry: authentication logs, web server logs, firewall drops, Windows events, PCAPs, phishing reports, scanner exports. NEXORA Cyber AI brings these into one workspace, normalises them into a common event model, runs transparent detection logic over them, links related alerts into attack chains, enriches indicators with attributed threat intelligence, and guides analysts through incident response with human approval at every step that would change a system.

Everything it reports can be traced back to evidence. It never claims a system is secure, never fabricates intelligence, and always labels demo data.

## Objectives

1. Give small and mid-sized teams SOC-grade triage without a full SIEM deployment.
2. Make every alert explainable: *what fired, on which records, why it matters, what to do next*.
3. Use AI responsibly — for interpretation and communication, never as the sole basis for a security decision.
4. Treat every input as hostile and keep the platform itself secure (RBAC, tenant isolation, encryption, audit, SSRF/XXE/prompt-injection defences).
5. Be easy to run: one `docker compose up`, sensible defaults, optional integrations.

## Features

Legend: ✅ implemented · 🟡 implemented with limits · 🔜 planned (see [roadmap](docs/roadmap.md))

### Security operations dashboard ✅
Total events, alerts by severity (critical/high/medium/low), suspicious activity, open/resolved incidents, threat trend, event volume, severity distribution, MITRE ATT&CK tactics observed, alert history and a real-time WebSocket activity feed. A global **Show demo data** toggle separates real monitored data from clearly labelled demo data.

### Log analysis ✅
* Formats: Linux syslog/auth (RFC 3164/5424/ISO), sudo/su/user & group management, kernel iptables/UFW, Apache/Nginx combined logs, key=value firewall logs, application logs, **Windows Security events exported as XML**, CSV, JSON/NDJSON, gzip.
* Parse → normalise → deduplicate → detect → correlate; unparsed lines are kept for review.
* Event search by type, host, user, IP, time and free text.
* 🔜 Binary `.evtx` (export with `wevtutil qe Security /f:xml` for now).

### Threat detection ✅
* **15 deterministic rules** — brute force, success after failures, password spraying, privileged group changes, account creation, sudo misuse / sensitive file access, log clearing, service installation, suspicious command lines, web attacks, web scanning, firewall-observed port scans, new source IP for a user, unusual login hour, frequency spikes.
* **Sigma** (subset) — 4 bundled rules plus custom rules per organisation.
* **Anomaly detection** — IsolationForest over per-entity behaviour with explained features.
* **Correlation** — alerts sharing entities within 6 h are linked into multi-stage attack chains mapped to ATT&CK.
* Every alert has: ID, timestamp, severity, category, evidence, risk explanation, confidence, risk score, MITRE mapping and recommended defensive actions.

### Network analysis ✅ (offline only)
PCAP (built-in parser), PCAPNG (Scapy), NetFlow CSV, Zeek logs → protocol distribution, traffic volume, top talkers/connections/ports, DNS activity and detectors for port scans, host sweeps, beaconing, DNS tunnelling, NXDOMAIN bursts, TXT volume, risky services and unusual egress. **No live interception, no active probing.**

### Phishing analysis ✅
Sender & header consistency, SPF/DKIM/DMARC results, Received-chain origin, lookalike / homoglyph / punycode domains against built-in brands and your protected domains, URL characteristics, attachment risks (hashes only, never opened) and social-engineering language — each indicator weighted transparently. Links are **never** opened in your browser; optional server-side HEAD-only redirect resolution passes through an SSRF guard.

### Malware analysis assistant ✅ (static only)
MD5/SHA-1/SHA-256, file-type detection, entropy, PE/ELF/PDF/Office (OOXML & OLE) structure, suspicious API imports, embedded IOCs, strings, YARA (if `yara-python` is installed), hash reputation. Samples are stored encrypted and **never executed**.

### Vulnerability assessment ✅
Import Nessus, OpenVAS/Greenbone, OWASP ZAP and Nmap reports **for systems you own or are authorised to assess** (attestation required and audited). Severity, CVE, CVSS, affected service, misconfigurations, remediation and P1–P4 priority using CVSS, CISA KEV and exploit availability.

### Threat intelligence ✅
VirusTotal, AbuseIPDB, URLhaus and AlienVault OTX with **source attribution and lookup timestamps**, caching, local IOC lists and matching against stored events. Providers without keys report *not configured* — results are never guessed.

### Incident response ✅
Create incidents from alerts, merged timelines, affected assets, NIST-style playbook proposals, analyst-proposed actions, **four-eyes approval** (the requester cannot approve their own action), notes and status workflow (new → investigating → contained → eradicated → recovered → closed). NEXORA never modifies external systems.

### Multi-agent investigations 🟡
Nine agents orchestrated with **LangGraph** (bundled fallback runner if LangGraph isn't installed): Log Analyst, Threat Detection, Network Analysis, Phishing Detection, Malware Analysis, Vulnerability Assessment, Threat Intelligence, Incident Response and Security Report Generator — with shared state, retries, fail-soft error handling, evidence tracking and progress over WebSocket. Currently a sequential graph (🔜 conditional routing, checkpoints).

### Security reports ✅
Ten sections — Executive Summary, Security Overview, Detected Events, Threat Analysis, Risk Assessment, Supporting Evidence, Incident Timeline, Vulnerability Findings, Recommended Actions, Conclusion — exported as **PDF, DOCX, CSV or JSON**, for a time window or a single incident.

### Administration ✅
Users & roles (viewer/analyst/admin), ingestion API keys, detection thresholds, rule enable/disable, custom Sigma, per-organisation integration keys (encrypted), activity/audit log, demo data load/remove.

## Screenshots

Screenshots are not committed yet — see [screenshots/README.md](screenshots/README.md) for how to capture them from the demo dataset. (No mock-ups are included, so nothing here misrepresents the real UI.)

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Recharts, lucide-react |
| Backend | Python 3.11+, FastAPI, Pydantic v2, SQLAlchemy 2 (async), Alembic |
| Database | PostgreSQL 16 (production), SQLite (development/tests); optional Redis for rate limiting |
| Detection & analysis | Custom parsers, Sigma evaluator, scikit-learn (IsolationForest), defusedxml, Scapy (pcapng), pefile, yara-python |
| AI | LangGraph agents; LLM via Ollama (local) or any OpenAI-compatible API — optional |
| Reporting | ReportLab (PDF), python-docx (DOCX) |
| Security | bcrypt, PyJWT, cryptography (Fernet), SSRF guard, rate limiting, audit logging |
| Ops | Docker, docker-compose, GitHub Actions (ruff, pytest, eslint, tsc, vitest, next build, pip-audit, npm audit, gitleaks) |

## System architecture

```
Next.js UI ──HTTPS/WS──► FastAPI (/api/v1)
                           ├─ analyzers   (logs · pcap/flows · email · url · static malware · scanner reports)
                           ├─ detection   (rules · Sigma · anomaly · correlation · MITRE)
                           ├─ services    (ingestion · incidents · threat intel · storage · audit · live feed · LLM)
                           ├─ agents      (LangGraph, 9 agents)
                           └─ reporting   (PDF · DOCX · CSV · JSON)
                                │                 │                  │
                        PostgreSQL/SQLite   encrypted storage   optional: Redis · intel APIs · CISA KEV · Ollama/OpenAI
```

Details — folder structure, the 21-table database schema, detection pipeline, page and API structure: **[docs/architecture.md](docs/architecture.md)**.

## Agent architecture

```
Log Analyst → Threat Detection → Network Analysis → Phishing Detection → Malware Analysis
   → Vulnerability Assessment → Threat Intelligence → Incident Response → Security Report Generator
```

Agents read **deterministic results** (stored events, alerts, analyses, findings, attributed intel lookups) and add their outputs to a shared state with evidence. Only the Incident Response and Report Generator agents use an LLM, and both fall back to deterministic text when none is configured. Proposals from agents are never executed.

## Installation

### Prerequisites
* Docker 24+ with Compose **or** Python 3.11+ and Node.js 20+.

### Quick start (Docker)
```bash
git clone https://github.com/<you>/nexora-cyber-ai.git
cd nexora-cyber-ai
cp .env.example .env
# set POSTGRES_PASSWORD, SECRET_KEY and ENCRYPTION_KEY (see below)
docker compose up --build
```
Open http://localhost:3000, create a workspace (you become its admin), then go to **Settings → Demo data → Load demo data** to explore.

### Local development (without Docker)
```bash
scripts/setup.sh     # creates .venv, installs deps, generates secrets in .env, runs migrations
scripts/dev.sh       # backend on :8000 (with /docs), frontend on :3000
scripts/test.sh      # ruff + pytest + eslint + tsc + vitest + next build
```
Manual equivalent:
```bash
python3 -m venv .venv && .venv/bin/pip install -r backend/requirements-dev.txt
cd backend && set -a && . ../.env && set +a && ../.venv/bin/alembic upgrade head && ../.venv/bin/uvicorn app.main:app --reload
cd frontend && cp .env.local.example .env.local && npm install && npm run dev
```

## Environment configuration

All settings live in `.env` (template: [.env.example](.env.example)). Check a file with `python scripts/check_env.py .env`.

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | ✅ | `postgresql+asyncpg://…` (compose sets it) or `sqlite+aiosqlite:///./nexora_cyber.db` |
| `SECRET_KEY` | ✅ | JWT signing key, ≥ 32 random chars |
| `ENCRYPTION_KEY` | ✅ | Encrypts stored files and integration keys, ≥ 32 random chars, **different** from `SECRET_KEY` |
| `POSTGRES_PASSWORD` | ✅ (compose) | Database password |
| `CORS_ORIGINS` | | Allowed frontend origins (default `http://localhost:3000`) |
| `REGISTRATION_OPEN` | | Set `false` after creating your organisation |
| `OLLAMA_BASE_URL` / `OPENAI_API_KEY` | | Optional LLM for explanations and reports |
| `VIRUSTOTAL_API_KEY`, `ABUSEIPDB_API_KEY`, `OTX_API_KEY`, `URLHAUS_AUTH_KEY` | | Optional server-wide threat-intel keys (orgs can add their own in Settings) |
| `ALLOW_URL_RESOLUTION` | | Server-side redirect resolution for phishing URLs (SSRF-guarded) |
| `ALLOW_SELF_APPROVAL` | | `false` keeps the four-eyes rule for response actions |
| `DEMO_DATA_ENABLED` | | Allow admins to load labelled demo data |
| `MAX_UPLOAD_MB`, `MAX_SAMPLE_MB` | | Upload limits |
| `NEXT_PUBLIC_API_URL` | | Public backend URL for the frontend (**never put secrets in `NEXT_PUBLIC_*`**) |

Generate secrets: `python -c "import secrets; print(secrets.token_urlsafe(48))"`.

Missing integrations are not errors: features that need them show *not configured* and everything else keeps working.

## API documentation

* Interactive: http://localhost:8000/docs (when `ENVIRONMENT` is not `production`).
* Reference: **[docs/api-documentation.md](docs/api-documentation.md)** — authentication, roles, every endpoint, ingestion examples, WebSocket protocol.

Shipping logs from a collector:
```bash
curl -X POST http://localhost:8000/api/v1/ingest/events \
  -H "X-API-Key: $NEXORA_INGEST_KEY" -H "Content-Type: application/json" \
  -d '[{"timestamp":"2026-03-10T09:00:00Z","host":"web01","event_type":"auth_failure","user":"root","src_ip":"203.0.113.66"}]'
```

## Docker setup

| Service | Image | Notes |
|---|---|---|
| `postgres` | postgres:16-alpine | persistent volume `pgdata` |
| `redis` | redis:7-alpine | rate limiting (no persistence) |
| `backend` | built from `Dockerfile` | runs `alembic upgrade head` then uvicorn; non-root, read-only FS, dropped capabilities; volume `storage` |
| `frontend` | built from `frontend/Dockerfile` | Next.js standalone server on :3000 |

```bash
docker compose up --build -d
docker compose logs -f backend
docker compose down            # keep data
docker compose down -v         # remove volumes (deletes all data)
```
Compose defaults to `ENVIRONMENT=production` (API docs off). Put a TLS-terminating reverse proxy in front for anything beyond localhost.

## Usage

1. **Create a workspace** at `/register`; invite analysts/viewers in *Settings → Users & roles*.
2. **Bring data**: upload logs in *Log Analyzer*, or create an ingestion key in *Settings → API keys* and point your collector at `/ingest/events`.
3. **Triage** in *Threat Detection*: read the evidence, MITRE mapping and recommendations, set status, optionally ask for an AI explanation.
4. **Investigate** network captures, suspicious emails/URLs and files in their analyzers; look up indicators in *Threat Intelligence*.
5. **Respond** in *Incident Management*: group alerts into an incident, follow the timeline, propose actions and have a colleague approve them.
6. **Assess exposure**: import authorised scanner reports in *Vulnerability Assessment* and work the P1 list.
7. **Report**: generate PDF/DOCX/CSV/JSON in *Security Reports*, or run an *AI investigation* to have the agents assemble a report.
8. **Review** everything in *Activity Logs*.

## Security considerations

* Defensive scope only: no exploitation, credential theft, persistence, stealth or offensive automation.
* Uploaded binaries are never executed; XML is parsed with `defusedxml`; uploads are size-limited; gzip decompression is bounded.
* URLs are not auto-visited; optional resolution is server-side, HEAD-only and SSRF-guarded.
* Organisation-level data isolation, RBAC, bcrypt, revocable sessions, lockout, rate limiting, encrypted storage, redacted audit logging, CSV-injection protection, prompt-injection-aware LLM usage.
* Threat intel is attributed and timestamped; nothing is fabricated; “no findings” is never presented as “secure”.
* Full model, residual risks and operator duties: **[docs/security-model.md](docs/security-model.md)** · Vulnerability disclosure: **[SECURITY.md](SECURITY.md)**.

### Verification status of this release
| Check | Status |
|---|---|
| Backend unit tests — parsers, detection, correlation, Sigma, network, phishing/URL, malware hashing, vuln import, PDF/DOCX rendering | pass locally |
| Backend tests that need the full dependency set — API end-to-end (auth, RBAC, tenant isolation, ingestion keys, incidents & approvals, reports, demo data), threat-intel provider parsing (mocked HTTP), report builder | written; run in CI (`pip install -r backend/requirements-dev.txt && pytest`) |
| Frontend lint / typecheck / vitest / production build | configured in CI; not yet executed in a full Node environment |
| Live calls to VirusTotal, AbuseIPDB, URLhaus, OTX, CISA KEV, Ollama/OpenAI | not exercised by tests (HTTP is mocked) — verify with your own keys |
| Docker images | Dockerfiles and compose provided; build verified in CI only |

## Roadmap

Implemented vs planned work, phase by phase: **[docs/roadmap.md](docs/roadmap.md)**. Highlights of what is *not* there yet: binary EVTX parsing, Sigma aggregations, SSO/MFA, external task queue, automated retention purge, MISP/STIX feeds, SIEM/EDR connectors, external sandbox integration, Playwright E2E tests.

## Contributing

Contributions that improve detection, parsing, analysis and defensive workflows are welcome. Please read **[CONTRIBUTING.md](CONTRIBUTING.md)** and the **[Code of Conduct](CODE_OF_CONDUCT.md)**. Never commit `.env` files, real logs/captures from your organisation, or malware samples.

## License

[MIT](LICENSE) © NEXORA Cyber AI contributors.
