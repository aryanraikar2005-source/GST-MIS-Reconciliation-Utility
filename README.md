# 🧾 GST MIS Reconciliation & Intelligence Engine

> End-to-end GST reconciliation system with Power Automate bots, algorithmic 
> matching, and executive MIS dashboards. Built for firm-wide Hackathon — 2nd Place.

## Overview
Designed to eliminate the manual effort of monthly GST reconciliation — 
typically 1–2 days of work per client cycle.

## Architecture

### Phase 1 — Automated Data Extraction
- Power Automate bots log into the GST portal and extract **GSTR-1** and **GSTR-2B** (Still in Progress)
- Internal purchase/sales registers exported from books and consolidated

### Phase 2 — Algorithmic Matching Engine
Multi-criteria reconciliation across three levels:
| Level | Criteria |
|-------|----------|
| Supplier | GSTIN |
| Document | Invoice Number |
| Value | GST Amount / Tax Values |

Each line item is auto-tagged: **Matched / Only in 2B / Only in Books**

### Phase 3 — Tax Computation
- Computes net cash/credit tax payable
- Identifies fully eligible, risk-free ITC
- YTD consolidated master sheet (auto-updated monthly)

### Phase 4 — MIS Dashboard
- Net tax liability summary
- Credit aging analysis (last date to claim each credit)
- Supplier compliance tracker
- Cash-flow leakage alerts

## Tech Stack
- Microsoft Excel (Advanced) + VBA
- Power Automate (bot configuration)
- Power Query

## Result
- Estimated saving: **1–2 days per monthly reconciliation cycle**
- **2nd Place** — Firm-wide Hackathon (led team of 10)
