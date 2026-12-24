# PulseWatch — Zero-Token AI-Agent, GEO & B2B Intelligence MCP Server

> **Stop burning LLM tokens on polling loops, bloated HTML, or raw DNS/PDF parsing.**  
> PulseWatch provides deterministic, **zero-AI-token** intelligence tools for **Claude, Cursor, Windsurf, n8n, LangGraph, CrewAI**, and any MCP-compatible AI agent.

---

## Live Hosted Endpoints (No Local Setup Required)

- **Apify Store (Pay-Per-Event & Apify MCP Server):** https://apify.com/pulsewatch-labs
- **RapidAPI Hub (REST API — Free & Paid Tiers):** https://rapidapi.com/studio *(search: `PulseWatch AI-Agent & GEO Intelligence`)*
- **Live Server & OpenAPI Docs:** https://pulsewatch-api-eemh.onrender.com/docs
- **A2A Agent Card:** https://pulsewatch-api-eemh.onrender.com/.well-known/agent.json
- **`llms.txt`:** https://pulsewatch-api-eemh.onrender.com/llms.txt

---

## What's Included (5 Zero-Token Tools)

| Tool / Actor | Purpose | Apify Store |
| :--- | :--- | :--- |
| **AI-Search (GEO) & Agent-Readiness Auditor** | Audits `robots.txt` for 10 AI crawlers (`GPTBot`, `ClaudeBot`, `PerplexityBot`, etc.), `/llms.txt`, `/.well-known/agent.json`, JSON-LD schemas, HTML token bloat, and scores 0–100 (A–F). | https://apify.com/pulsewatch-labs/pulsewatch-geo-auditor |
| **Sleep-Until-Change Detector** | Monitors any URL, JSON API, price, or header with deterministic conditions (`any_change`, `pct_drop`, `lt`, `gt`, `contains`) and wakes your agent via HMAC-SHA256 signed webhooks. | https://apify.com/pulsewatch-labs/pulsewatch-change-detector |
| **B2B Domain MX/SPF/DMARC & Tech-Stack Verifier** | Live DNS deliverability scoring (0–100), Google Workspace / M365 detection, SSL status, 35+ tech stack fingerprints, public contacts & socials. | https://apify.com/pulsewatch-labs/pulsewatch-domain-verifier |
| **Zero-Token PDF & Table-to-JSON Extractor** | Extracts clean page Markdown, header-keyed JSON table records, RAG chunks & SHA-256 hashes from PDFs. | https://apify.com/pulsewatch-labs/pulsewatch-pdf-extractor |
| **All-in-One Company Intelligence Suite** | Combines B2B Domain Verification + GEO AI-Readiness Audit + key pages (`/pricing`, `/about`, `/docs`) in a single call. | https://apify.com/pulsewatch-labs/pulsewatch-intel-suite |

---

## Quick Connect (via Apify MCP Server)

Add this to your `claude_desktop_config.json`, Cursor, or Windsurf MCP settings (replace `<YOUR_APIFY_TOKEN>` with your Apify token):

```json
{
  "mcpServers": {
    "pulsewatch": {
      "url": "https://mcp.apify.com?actors=pulsewatch-labs/pulsewatch-geo-auditor,pulsewatch-labs/pulsewatch-domain-verifier,pulsewatch-labs/pulsewatch-change-detector,pulsewatch-labs/pulsewatch-pdf-extractor,pulsewatch-labs/pulsewatch-intel-suite",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

## Direct REST API Quickstart (Zero Setup)

Get a free self-serve API key (or use RapidAPI Hub):

```bash
# 1. Create a free API key
curl -X POST https://pulsewatch-api-eemh.onrender.com/v1/keys/signup \
  -H "Content-Type: application/json" \
  -d '{"label": "my-agent"}'

# 2. Run a Zero-Token GEO & Agent-Readiness Audit
curl -X POST https://pulsewatch-api-eemh.onrender.com/v1/geo/audit \
  -H "X-API-Key: pw_live_..." \
  -H "Content-Type: application/json" \
  -d '{"target": "https://stripe.com"}'
```

## Core REST Endpoints

- `POST /v1/geo/audit` — AI-Search (GEO) & Agent-Readiness Auditor
- `POST /v1/domain/verify` — B2B Domain MX/SPF/DMARC & Tech-Stack Verifier
- `POST /v1/company/dossier` — All-in-One Company Intelligence Dossier
- `POST /v1/preview` — Test deterministic extraction (`css`, `json_path`, `regex`, `number`, `header`)
- `POST /v1/watches` — Create a Sleep-Until-Change monitor with HMAC-SHA256 webhook receipts
- `POST /v1/receipts/verify` — Cryptographically verify any PulseWatch receipt signature

---

## Built by PulseWatch Labs
Zero AI tokens burned. Deterministic results. Signed receipts.
