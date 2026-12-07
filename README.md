# n8n Compliance & Regulatory Automation Templates (EN / ES)

Production-ready **n8n** workflow templates powered by **[Apify Actors (`yoggu/*`)](https://apify.com/yoggu)** and the **[BIGDE Compliance Suite](https://bigde.live)** for EU Customs (ICS2 / NCTS / ASYCUDA), e-Invoicing (Peppol BIS 3.0, UAE PINT-AE, Poland KSeF), EU EPR (LUCID & SYDEREP), Maritime Sanctions KYC, Spain BOE Auctions + Catastro, and Spain CNMV IP/OIR & Short Positions.

> **Español:** Plantillas de automatización en **n8n** listas para producción conectadas a **[Actors de Apify (`yoggu/*`)](https://apify.com/yoggu)** y la **[Suite BIGDE](https://bigde.live)** para Aduanas UE (ICS2 / NCTS), Facturación Electrónica (Peppol, PINT-AE, KSeF), EPR (LUCID / SYDEREP), Sanciones Marítimas KYC, Subastas BOE + Catastro y alertas CNMV.

---

## Live SaaS & Regulatory Ecosystem

- **Universal Customs XML Bridge:** [https://customs.bigde.live](https://customs.bigde.live)
- **European Accessibility Act (EAA 2025) Auditor:** [https://eaa.bigde.live](https://eaa.bigde.live)
- **AUSTRAC AML/CTF Tranche 2 Compliance:** [https://austrac.bigde.live](https://austrac.bigde.live)
- **EU GPSR & Digital Product Passport Suite:** [https://bigde.live](https://bigde.live)
- **Apify Compliance Actors Hub:** [https://apify.com/yoggu](https://apify.com/yoggu)

---

## Included n8n Workflows (`workflows/`)

| # | Workflow Template | Trigger | Apify Actor / Endpoint | Setup Guide |
|---|---|---|---|---|
| 1 | `workflows/boe-subastas-catastro-radar.n8n.json` | Schedule (6h) | [`yoggu/spain-boe-auctions-cadastre-enricher`](https://apify.com/yoggu/spain-boe-auctions-cadastre-enricher) | [Guide](docs/boe-subastas-catastro-radar.md) |
| 2 | `workflows/cnmv-posiciones-cortas-alertas.n8n.json` | Schedule (30m) | [`yoggu/spain-cnmv-filings-short-positions`](https://apify.com/yoggu/spain-cnmv-filings-short-positions) | [Guide](docs/cnmv-posiciones-cortas-alertas.md) |
| 3 | `workflows/eu-epr-lucid-syderep-onboarding.n8n.json` | Webhook | [`yoggu/eu-epr-lucid-syderep-verifier`](https://apify.com/yoggu/eu-epr-lucid-syderep-verifier) | [Guide](docs/eu-epr-lucid-syderep-onboarding.md) |
| 4 | `workflows/peppol-pintae-ksef-preflight.n8n.json` | Webhook | [`yoggu/einvoice-peppol-pintae-ksef-validator`](https://apify.com/yoggu/einvoice-peppol-pintae-ksef-validator) | [Guide](docs/peppol-pintae-ksef-preflight.md) |
| 5 | `workflows/shadow-fleet-imo-sanctions-kyc.n8n.json` | Webhook | [`yoggu/shadow-fleet-imo-sanctions-screener`](https://apify.com/yoggu/shadow-fleet-imo-sanctions-screener) | [Guide](docs/shadow-fleet-imo-sanctions-kyc.md) |
| 6 | `workflows/universal-customs-xml-bridge.n8n.json` | Webhook | [`yoggu/eu-ics2-stopwords-hs6-eori-validator`](https://apify.com/yoggu/eu-ics2-stopwords-hs6-eori-validator) + [`customs.bigde.live/api/validate`](https://customs.bigde.live) | [Guide](docs/universal-customs-xml-bridge.md) |

---

## Architecture & Workflow Diagrams (Mermaid)

### 1. Scheduled Intelligence Radars (BOE Auctions & CNMV Filings)

```mermaid
flowchart LR
  A["Schedule Trigger<br/>(6h BOE / 30m CNMV)"] --> B["HTTP Request<br/>Apify Run-Sync Actor"]
  B --> C{"Condition Check<br/>Discount >= 35% / New Filing"}
  C -->|Yes| D["Slack / Discord Webhook<br/>Real-Time Alert"]
  C -->|No| E["End / No Alert"]
```

### 2. Marketplace & ERP Compliance Webhooks (EPR, e-Invoice, Customs, Maritime KYC)

```mermaid
flowchart LR
  W["ERP / Marketplace<br/>Webhook"] --> A["Apify Actor<br/>Run-Sync Validation"]
  A --> G{"Compliance Gate<br/>Pass / Critical Hit?"}
  G -->|Pass| OK["Respond 200 OK<br/>Approved / Valid XML"]
  G -->|Fail / Critical| ERR["Respond 422 or<br/>Slack Compliance Desk Alert"]
  A -.->|Customs Bridge| CB["https://customs.bigde.live/api/validate<br/>ICS2 / NCTS / ASYCUDA XML"]
```

---

## Quick Start (EN / ES)

### English
1. **Configure Environment Variables in n8n:**
   - `APIFY_TOKEN`: Your Apify API token with access to `yoggu/*` Actors.
   - `SLACK_WEBHOOK_URL`: Incoming Slack or Discord webhook URL for real-time alerts.
2. **Import Workflow:**
   - In n8n, open **Workflows → Import from File** and select any `.n8n.json` file from `workflows/`.
3. **Test & Activate:**
   - Run a test execution with sample payload (or wait for the schedule trigger) and toggle the workflow **Active**.

### Español
1. **Configura las Variables de Entorno en n8n:**
   - `APIFY_TOKEN`: Tu token de API de Apify con acceso a los Actors `yoggu/*`.
   - `SLACK_WEBHOOK_URL`: URL de webhook entrante de Slack o Discord para alertas en tiempo real.
2. **Importa el Workflow:**
   - En n8n, ve a **Workflows → Import from File** y selecciona cualquiera de los archivos `.n8n.json` de `workflows/`.
3. **Prueba y Activa:**
   - Ejecuta una prueba con el payload de ejemplo de cada guía en `docs/` y activa el workflow.

---

## License

MIT License — see [LICENSE](LICENSE).
