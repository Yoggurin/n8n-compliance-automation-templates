# Peppol BIS 3.0, UAE PINT-AE & Poland KSeF Preflight (`peppol-pintae-ksef-preflight.n8n.json`)

**Apify Actor:** [`yoggu/einvoice-peppol-pintae-ksef-validator`](https://apify.com/yoggu/einvoice-peppol-pintae-ksef-validator)

## Overview (EN / ES)
- **EN:** Webhook preflight validator for Stripe, Odoo, and ERP billing pipelines. Converts and audits e-invoice payloads against **Peppol BIS 3.0**, **UAE PINT-AE**, and **Poland KSeF FA(2)/FA(3)** schema/Schematron rules, returning compliant XML or blocking validation errors.
- **ES:** Validador preflight por webhook para Stripe y ERPs que convierte y audita facturas electrónicas frente a **Peppol BIS 3.0**, **UAE PINT-AE** y **Polonia KSeF**, devolviendo el XML validado o los errores bloqueantes.

## Workflow Flow
```mermaid
flowchart LR
  W["Stripe / ERP Invoice Webhook"] --> A["Convert & Audit e-Invoice XML<br/>(Apify Run-Sync)"]
  A --> F{"XML Valid?"}
  F -->|Yes| OK["Return Compliant XML"]
  F -->|No| ERR["Return Blocking Errors"]
```

## Setup
1. Set `APIFY_TOKEN` in n8n.
2. Import `workflows/peppol-pintae-ksef-preflight.n8n.json`.
3. POST invoice JSON/XML to the webhook endpoint before dispatching to Peppol Access Points or KSeF.
