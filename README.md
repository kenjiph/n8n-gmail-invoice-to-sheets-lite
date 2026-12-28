# Free n8n Template: Gmail PDF Invoice to Google Sheets (Lite)

Automatically read incoming PDF invoices from Gmail, extract 5 core fields with AI (`gpt-4o-mini`), and append them to Google Sheets in under 5 minutes.

## What's Included (Free Lite Version)
- `free-gmail-invoice-to-sheets.json` — Ready-to-import n8n workflow
- `Lite-Ledger-Template.csv` — 5-column starter sheet (`Invoice_Date`, `Vendor_Name`, `Invoice_Number`, `Currency`, `Total_Amount`)

## Quick Setup
1. Import `Lite-Ledger-Template.csv` into Google Sheets and copy the Spreadsheet ID.
2. Import `free-gmail-invoice-to-sheets.json` into n8n (Cloud or Self-Hosted).
3. Connect your **Gmail**, **OpenAI**, and **Google Sheets** credentials.
4. Paste your Spreadsheet ID into the **CONFIG - Sheet ID** node and toggle **Active**.

---

## Upgrade to the Full Pro Kit ($49 One-Time)
Need production-grade Accounts Payable automation? The **AI Invoice & Receipt Autopilot Pro Kit** adds:
- **Duplicate Invoice Blocker** (SHA-256 fingerprinting)
- **Standardized Google Drive Archiving** (`YYYY-MM-DD_Vendor_Amount.pdf`)
- **Drive Batch Receipt Vision OCR** (drop phone photos of paper receipts into a folder)
- **High-Value One-Click Approval Router** (email & optional Slack sign-off for bills above your threshold)
- **Monday 8 AM Weekly Cash-Outflow Digest** (overdue + next 7 days + pending approvals)
- **Global Error Guard** (`Error_Log` tab + ops failure alerts)
- **4-Tab Master Ledger Dashboard** + **OpenAI & Gemini Flash Prompt Library**

Get the Pro Kit here: https://backofficeflows.com/#pricing
