# EU EPR LUCID + SYDEREP Merchant Onboarding (`eu-epr-lucid-syderep-onboarding.n8n.json`)

**Apify Actor:** [`yoggu/eu-epr-lucid-syderep-verifier`](https://apify.com/yoggu/eu-epr-lucid-syderep-verifier)

## Overview (EN / ES)
- **EN:** Real-time webhook gate for EU marketplaces (Amazon, Etsy, Mirakl, custom B2B portals) to verify German VerpackG **LUCID** and French AGEC **SYDEREP** Extended Producer Responsibility (EPR) registration IDs before approving seller onboarding.
- **ES:** Webhook de verificación en tiempo real para marketplaces UE que valida registros EPR **LUCID** (Alemania) y **SYDEREP** (Francia) antes de aprobar el alta de vendedores.

## Workflow Flow
```mermaid
flowchart LR
  W["Marketplace Seller Webhook"] --> A["Verify LUCID & SYDEREP<br/>(Apify Run-Sync)"]
  A --> F{"Is EPR Compliant?"}
  F -->|Yes| OK["Approve Seller Onboarding"]
  F -->|No| HOLD["Hold Seller for EPR Fix"]
```

## Setup
1. Set `APIFY_TOKEN` in n8n.
2. Import `workflows/eu-epr-lucid-syderep-onboarding.n8n.json`.
3. Point your marketplace seller onboarding webhook to the n8n Webhook URL.
