# CNMV IP/OIR Filings & Net Short Positions Alerts (`cnmv-posiciones-cortas-alertas.n8n.json`)

**Apify Actor:** [`yoggu/spain-cnmv-filings-short-positions`](https://apify.com/yoggu/spain-cnmv-filings-short-positions)

## Overview (EN / ES)
- **EN:** Polls Spain's CNMV every 30 minutes for Inside Information (IP), Other Relevant Information (OIR), and net short position changes across IBEX 35 and Mercado Continuo issuers, posting new filings to Slack.
- **ES:** Monitoriza la CNMV cada 30 minutos para detectar Hechos Relevantes (IP/OIR) y variaciones de posiciones cortas netas en el IBEX 35 y Mercado Continuo, enviando alertas inmediatas a Slack.

## Workflow Flow
```mermaid
flowchart LR
  T["Every 30 Minutes<br/>(Schedule Trigger)"] --> A["Fetch CNMV Filings & Shorts<br/>(Apify Run-Sync)"]
  A --> F{"Has Filing or Short Change"}
  F -->|True| S["Post CNMV Alert to Slack"]
```

## Setup
1. Set `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` in n8n.
2. Import `workflows/cnmv-posiciones-cortas-alertas.n8n.json`.
3. Activate to receive continuous market surveillance alerts.
