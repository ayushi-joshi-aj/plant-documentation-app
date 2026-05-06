# Plant Documentation App — Jindal Power Limited

> Chairperson Award — 1st Position · A no-code AppSheet application built on Google Sheets that digitised the entire C&I and Operations document library — SOPs, manuals, Signal Flow Diagrams, hardware schemes — and replaced paper-based maintenance checklists and calibration records with a digital submission and HOD approval workflow, all triggered from a single email notification.

---

## The problem it solved

The Control & Instrumentation and Operations departments at Jindal Power Limited ran entirely on paper and physical documents:

- **SOPs, manuals, Signal Flow Diagrams, and hardware schemes** were stored physically — finding the right document during a breakdown or commissioning activity meant hunting through files, cabinets, and folders. During critical situations this wasted time that wasn't available.
- **Maintenance checklists and calibration records** were paper-based — filled manually, handed over physically, and stored in registers. There was no version control, no audit trail, and no way to track whether a checklist had been completed and reviewed.
- **HOD approval** of calibration records and checklists required physical routing — the document had to physically reach the HOD or Area Incharge for sign-off, causing delays and occasional loss of records.
- **ISO 9001 / ISO 14001 audit readiness** was compromised — paper records were inconsistent, sometimes missing, and difficult to retrieve on demand during audits.

---

## What the app does

### Document library — instant retrieval
- Complete digital library of C&I and Operations documents accessible from any device
- **SOPs** — Standard Operating Procedures for all equipment
- **Manuals** — equipment operation and maintenance manuals
- **Signal Flow Diagrams (SFDs)** — instrument signal path documentation from field to control room
- **Hardware schemes** — wiring and hardware configuration documents
- Searchable by equipment, system, or document type — no more hunting through physical files

### Digital checklists — structured submission
- Maintenance checklists completed digitally through the app
- Structured fields ensure all required points are covered — nothing missed
- Submitted instantly on completion — no paper handover required
- All submissions stored automatically in Google Sheets with timestamp and engineer name

### Calibration records — digital logging
- Calibration records logged directly in the app with structured fields
- Instrument details, calibration values, date, and engineer automatically captured
- Replaces handwritten calibration registers — consistent format every time
- Full historical record maintained in Google Sheets backend

### HOD approval workflow — one-click email
- On submission of any checklist or calibration record, AppSheet automatically sends a notification email to the HOD or Area Incharge
- **The complete record is embedded in the email itself** — HOD sees all details without opening the app or Google Sheet
- HOD approves or rejects with a single click directly from the email
- Approval status automatically updated in Google Sheets — creating a permanent digital audit trail
- Zero extra steps for the approver — entire workflow completed from inbox

---

## Impact

| Metric | Before | After |
|---|---|---|
| Document retrieval | Physical search through files and cabinets | Instant search from any device |
| Checklist format | Paper — inconsistent, handwritten | Structured digital form — consistent every time |
| Calibration records | Paper registers — manual, error-prone | Digital — auto-captured with timestamp |
| HOD approval | Physical routing — delays, occasional loss | One-click email approval — instant |
| Audit trail | Paper records — incomplete, hard to retrieve | Complete digital trail in Google Sheets |
| Paper usage | High — checklists, records, routing sheets | Reduced by 30–40% |
| ISO audit readiness | Inconsistent records, manual retrieval | Structured, instantly retrievable digital records |

- Paper usage reduced by **30–40%** across the department
- ISO 9001 / ISO 14001 audit readiness significantly improved — records structured, complete, and instantly retrievable
- Deployed for Operations and C&I departments at Jindal Power Limited
- Recognised with the **Chairperson Award — 1st Position** at Jindal Power Limited for digitalization excellence
- Part of a three-project digitalization initiative that earned the highest company recognition

---

## Tech stack

| Layer | Technology |
|---|---|
| App platform | AppSheet (no-code / low-code) |
| Backend | Google Sheets |
| Approval workflow | AppSheet automated email with embedded report |
| Document storage | Google Drive |
| Access | Mobile and desktop browser — any device |

---

## Architecture

```
Engineer opens app (mobile / desktop)
           ↓
   ┌─────────────────────────────┐
   │     AppSheet Frontend        │
   │  · Document library search   │
   │  · Checklist submission form │
   │  · Calibration record form   │
   └─────────────────────────────┘
           ↓
   Google Sheets backend
   (all submissions stored with
    timestamp + engineer details)
           ↓
   AppSheet automation triggered
   on every submission
           ↓
   Email sent to HOD / Area Incharge
   (complete record embedded in email)
           ↓
   HOD clicks Approve / Reject
   directly from email
           ↓
   Approval status updated
   in Google Sheets automatically
   (permanent digital audit trail)
```

---

## Key features — technical

- **Unified document library** — SOPs, manuals, SFDs, and hardware schemes in one searchable interface, accessible from any device on the plant network
- **Structured digital forms** — checklists and calibration records with defined fields ensuring completeness and consistency every time
- **Automated approval workflow** — AppSheet triggers email notification to HOD/Area Incharge on every submission with full record embedded — no manual routing
- **One-click HOD approval** — complete approve/reject action from inbox, zero additional steps
- **Google Sheets audit trail** — every submission, timestamp, engineer name, and approval status permanently recorded
- **No installation required** — runs in any mobile or desktop browser

---

## Why this replaced the paper process permanently

The key design decision that made adoption possible was keeping the HOD approval step frictionless. Previous digital attempts in similar environments fail because approvers are asked to log into a new system. This app sends the complete record to the HOD's existing email — the tool they already use — and requires exactly one click. The approver never needs to open the app.

This design principle — **zero friction for the approver** — is what made the workflow sustainable.

---

## Note on source code

This application is built on AppSheet (no-code platform) with Google Sheets as the backend. The app is deployed on the Jindal Power Limited plant environment. App configuration and Google Sheets schema cannot be shared publicly for data security and confidentiality reasons.

This repository documents the problem statement, workflow design, architecture, and impact for portfolio purposes. A walkthrough is available during interviews upon request.

---

## Screenshots

> *(Screenshots of the live application have been withheld for operational confidentiality. Available for review during interviews upon request.)*

---

## Related projects

- [Power Plant Monitoring & Analysis Dashboard](../power-plant-monitoring-analysis-dashboard) — Python + HTML/CSS dashboard for PI/DCS trend analysis, equipment health monitoring, and DSM report automation
- [Safety Incident Reporting App](../safety-incident-reporting-app) — Real-time digital safety incident logging with photo capture and auto-aggregation
- All three projects recognised with the **Chairperson Award — 1st Position**, Jindal Power Limited

---

## About

Built independently by **Ayushi Joshi**, Assistant Manager — Control & Instrumentation, Jindal Power Limited, Tamnar, Raigarh.

- LinkedIn: [linkedin.com/in/ayushi-joshi](https://www.linkedin.com/in/ayushi-joshi-aj/)
- GitHub: [github.com/ayushi-joshi-aj](https://github.com/ayushi-joshi-aj)
- Email: ayushijoshi290799@gmail.com
