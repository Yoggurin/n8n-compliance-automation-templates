# Universal Customs XML Bridge (`universal-customs-xml-bridge.n8n.json`)

**Apify Actor:** [`yoggu/eu-ics2-stopwords-hs6-eori-validator`](https://apify.com/yoggu/eu-ics2-stopwords-hs6-eori-validator)  
**SaaS Bridge:** [https://customs.bigde.live](https://customs.bigde.live)

## Overview (EN / ES)
- **EN:** Two-stage customs preflight pipeline for freight forwarders and ERP systems: first validates EU **ICS2** stop-words, HS6 codes, and EORI numbers via Apify, then bridges the payload to `https://customs.bigde.live/api/validate` for **NCTS P5**, **ASYCUDAWorld**, and **CargoWise** XML compliance.
- **ES:** Pipeline aduanero en dos fases para transitarios y ERPs: valida stop-words **ICS2**, códigos HS6 y EORI vía Apify, y conecta con `https://customs.bigde.live/api/validate` para cumplimiento XML **NCTS**, **ASYCUDA** y **CargoWise**.

## Workflow Flow
```mermaid
flowchart LR
  W["ERP Shipment Webhook"] --> A["Validate ICS2 Stop-Words & EORI<br/>(Apify Run-Sync)"]
  A --> B["Bridge to customs.bigde.live<br/>(/api/validate)"]
```

## Setup
1. Set `APIFY_TOKEN` in n8n.
2. Import `workflows/universal-customs-xml-bridge.n8n.json`.
3. Send shipment manifests to the webhook to validate ICS2 + NCTS/ASYCUDA readiness.
