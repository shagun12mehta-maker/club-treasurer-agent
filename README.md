<div align="center">

<img src="public/assets/logo.svg" alt="VaultPal Club Treasurer Agent Logo" width="110" />

# VaultPal — Club Treasurer Agent

> **"AI Proposes, Humans Approve"** — A safety-first financial co-pilot for student clubs and non-profits, powered by AI Tool-Calling, Vision Receipt Scanning, Dual-Signature Governance, and the PayPal Sandbox API.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-16a34a?style=flat-square)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5.x-0f172a?style=flat-square)](https://expressjs.com)
[![PayPal](https://img.shields.io/badge/PayPal-Invoicing%20%7C%20Payouts%20%7C%20Webhooks-0070ba?style=flat-square)](https://developer.paypal.com)
[![Tests](https://img.shields.io/badge/Tests-6%2F6%20Passing-10b981?style=flat-square)](#running-tests)

</div>

---

## Dashboard & Governance Preview

<div align="center">
  <img src="public/assets/preview.svg" alt="VaultPal Club Treasurer Agent Dashboard Preview" width="820" />
</div>

---

## Problem Statement

Student clubs and non-profit organizations often struggle with slow reimbursements, manual spreadsheet tracking, and opaque ledgers. However, giving an autonomous AI agent direct access to bank or PayPal disbursement APIs introduces critical risks such as **prompt injection, duplicate claims, and unauthorized payouts**.

**VaultPal (Club Treasurer Agent)** solves this with strict **Human-in-the-Loop** governance:
* The AI Agent acts as a financial analyst — scanning receipts, detecting adversarial payloads, drafting invoices, and evaluating spending rules.
* **The AI NEVER disburses funds autonomously.** Every payout enters a gated approval queue requiring 1 or 2 digital officer signatures before **PayPal Payouts** is triggered, with `409 Conflict` protection against double-spending.

---

## System Architecture

```mermaid
flowchart TB
    Member["Club Member / Officer<br/>(Receipt Upload or Copilot Chat)"] --> Agent["AI Treasurer Agent<br/>(Claude Tool-Calling + Vision Scanner)"]
    Agent --> Guard["Safety & Policy Engine (rules.js)<br/>• Hard Spending Cap & Solvency Check<br/>• Prompt-Injection Quarantine<br/>• Duplicate Receipt & New Payee Flags<br/>• Idempotent SHA-256 Batch Keys"]
    Guard --> Ledger["Ledger & SHA-256 Audit Trail<br/>(db.js + Public Transparency Portal)"]
    Ledger -->|"Status: PENDING"| Gate["Two-Person Governance Gate<br/>• Approver 1 (President)<br/>• Approver 2 (Vice President)"]
    Gate -->|"Signatures Complete + 409 Double-Spend Guard"| PayPal["PayPal Sandbox API<br/>• Payouts (Disburse)<br/>• Invoicing (Club Dues)<br/>• Webhooks (Sync)"]
```

---

## Safety & Financial Governance Matrix

| Safety Guardrail | Implementation | Purpose |
| :--- | :--- | :--- |
| **Human-in-the-Loop** | Proposal State Machine (`PENDING` → `DISPATCHED` / `REJECTED`) | AI cannot disburse funds without authorized officer sign-off. |
| **Dual-Officer Gate** | High-value payouts (`>= ₹1,000` in UI / `>= $75` in `rules.js`) require 2 signatures | Prevents single-officer errors or unauthorized disbursements. |
| **Double-Spend Protection** | `409 Conflict` guard on finalized payouts & idempotent invoice capture | Prevents duplicate deductions on repeated clicks or retries. |
| **Hard Spending Cap** | Auto-rejects single claims exceeding `MAX_SINGLE_PAYOUT_LIMIT` | Limits maximum financial exposure per claim. |
| **Prompt-Injection Defense** | Regex + semantic quarantine in `/api/agent/upload-receipt` & `/api/agent/chat` | Blocks malicious instructions hidden in receipts or chat prompts. |
| **Duplicate Claim Defense** | Matches receipt merchant, date, and amount across proposals | Prevents double-claiming the same receipt. |
| **Idempotency Guarantee** | Deterministic SHA-256 `sender_batch_id` | Prevents double charges during PayPal network retries. |
| **Public Transparency Portal** | Live `/api/public/transparency` with inflows, outflows & audit hashes | Every member can audit where club funds were allocated. |

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Service health & PayPal sandbox configuration status |
| `GET` | `/api/treasury/status` | Live balance, collected dues, unpaid invoices & pending payouts |
| `GET` | `/api/invoices` | List club membership dues invoices |
| `POST` | `/api/invoices/simulate-payment/:id` | Idempotent invoice payment simulation |
| `POST` | `/api/paypal/capture` | PayPal Smart Buttons order capture |
| `GET` | `/api/payouts` | List payout proposals & signature status |
| `POST` | `/api/payouts/:id/approve` | Apply officer signature (`409` if already finalized) |
| `POST` | `/api/payouts/:id/reject` | Reject a pending payout proposal |
| `POST` | `/api/agent/scan-receipt` | Analyze sample receipts with prompt-injection detection |
| `POST` | `/api/agent/upload-receipt` | Upload custom receipt image (`base64`) for Vision extraction & safety scan |
| `POST` | `/api/agent/chat` | AI Copilot chat with prompt-injection guard & dynamic payout proposals |
| `GET` / `POST` | `/api/settings/keys` | Check masked Vision API key status & configure runtime key |
| `GET` | `/api/audit-log` | Retrieve SHA-256 hashed audit trail |
| `GET` | `/api/public/transparency` | Public ledger summary (`total_inflows`, `total_outflows`, recent logs) |
| `POST` | `/api/state/reset` | Reset demo state to clean baseline |

---

## Project Structure

```text
club-treasurer-agent/
├── public/
│   ├── assets/
│   │   ├── logo.svg          # VaultPal SVG logo
│   │   └── preview.svg       # Dashboard & governance preview graphic
│   ├── index.html            # Enterprise Treasurer & Governance UI
│   ├── app.js                # Frontend logic, Vision upload, 4-step tour & API integration
│   └── style.css             # Custom dark-mode styling
├── tests/
│   └── app.test.js           # Node test suite (rules, endpoints, prompt-injection & double-spend)
├── server.js                 # Express 5 API server & governance gate
├── agent.js                  # Anthropic Claude tool-calling loop & mock fallback
├── tools.js                  # Tool definitions (balance, propose_payout, create_dues_invoice)
├── receipt.js                # Claude Vision receipt parser & mock scanner
├── rules.js                  # Spending cap, dual-approval, duplicate & idempotency engine
├── paypal.js                 # PayPal Sandbox OAuth, Invoicing & Payouts client
├── db.js                     # JSON ledger & audit log store
└── package.json
```

---

## Quickstart & Local Setup

### 1. Clone & Install
```bash
git clone https://github.com/shagun12mehta-maker/club-treasurer-agent.git
cd club-treasurer-agent
npm install
```

### 2. Configure Environment Variables
```bash
cp .env.example .env
```
Fill in optional keys in `.env` (without keys, the app runs in full simulated sandbox mode):
```env
PORT=3000
PAYPAL_MODE=sandbox
PAYPAL_CLIENT_ID=your_paypal_sandbox_client_id
PAYPAL_CLIENT_SECRET=your_paypal_sandbox_client_secret
ANTHROPIC_API_KEY=your_anthropic_api_key
MAX_SINGLE_PAYOUT_LIMIT=250.00
DUAL_APPROVAL_THRESHOLD=75.00
```

### 3. Run the Server
```bash
npm start
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

---

## Running Tests

```bash
npm test
```
Runs `node --test tests/app.test.js` covering policy rules, `/api/agent/upload-receipt`, `/api/settings/keys`, prompt-injection blocking, dual-signature approval, `409` double-spend protection, and transparency outflows.

---

## Deployment on Render

1. Create a **Web Service** on [render.com](https://render.com) linked to `club-treasurer-agent`.
2. **Build Command:** `npm install`
3. **Start Command:** `npm start`
4. Add environment variables (`PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, `ANTHROPIC_API_KEY`) and deploy.

---

## License
Licensed under the **MIT License** — see [LICENSE](LICENSE) for details.
