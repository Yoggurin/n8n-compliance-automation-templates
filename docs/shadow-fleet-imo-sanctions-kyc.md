# Shadow-Fleet IMO Sanctions & Flag KYC Screener (`shadow-fleet-imo-sanctions-kyc.n8n.json`)

**Apify Actor:** [`yoggu/shadow-fleet-imo-sanctions-screener`](https://apify.com/yoggu/shadow-fleet-imo-sanctions-screener)

## Overview (EN / ES)
- **EN:** Maritime chartering & marine insurance KYC webhook that screens vessel IMO numbers against OFAC, EU, UK OFSI, and UN sanctions lists, flag-of-convenience hops, and dark-fleet indicators, alerting the compliance desk on Slack for critical hits.
- **ES:** Webhook KYC marítimo para fletadores y aseguradoras que analiza buques por número IMO frente a listas de sanciones OFAC/UE/UK/ONU y banderas de riesgo, alertando por Slack ante coincidencias críticas.

## Workflow Flow
```mermaid
flowchart LR
  W["Chartering / KYC Webhook"] --> A["Screen Vessel Sanctions<br/>(Apify Run-Sync)"]
  A --> F{"Is CRITICAL Sanctions Hit?"}
  F -->|True| S["Alert Compliance Desk (Slack)"]
```

## Setup
1. Set `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` in n8n.
2. Import `workflows/shadow-fleet-imo-sanctions-kyc.n8n.json`.
3. Send `{ "imo": "9..." }` payloads from your TMS or underwriting portal.
