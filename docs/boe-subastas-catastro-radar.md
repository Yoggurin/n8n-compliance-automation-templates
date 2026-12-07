# Spain BOE Auctions & Catastro Distressed Radar (`boe-subastas-catastro-radar.n8n.json`)

**Apify Actor:** [`yoggu/spain-boe-auctions-cadastre-enricher`](https://apify.com/yoggu/spain-boe-auctions-cadastre-enricher)

## Overview (EN / ES)
- **EN:** Polls Spanish BOE judicial & administrative real-estate auctions every 6 hours, enriches each lot with Spanish Catastro (cadastre) surface/year/use metadata, filters opportunities with `discount >= 35%`, and pushes structured deal alerts to Slack.
- **ES:** Consulta cada 6 horas las subastas inmobiliarias del BOE, enriquece cada lote con datos oficiales del Catastro (superficie, año, uso), filtra oportunidades con descuento `>= 35%` y envía alertas a Slack.

## Workflow Flow
```mermaid
flowchart LR
  T["Every 6 Hours<br/>(Schedule Trigger)"] --> A["Run BOE + Catastro Radar<br/>(Apify Run-Sync)"]
  A --> F{"Filter Discount >= 35%"}
  F -->|True| S["Send Deal Alert (Slack)"]
```

## Setup
1. Set `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` in your n8n environment variables.
2. Import `workflows/boe-subastas-catastro-radar.n8n.json` into n8n.
3. Adjust the province/asset filters in the Apify HTTP Request JSON body if needed and activate the workflow.
