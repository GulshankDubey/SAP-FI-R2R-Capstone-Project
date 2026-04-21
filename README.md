# 📊 SAP FI Capstone Project — Record-to-Report (R2R)
### Financial Closing Process in SAP Financial Accounting (FI)

> A fully simulated, end-to-end SAP FI month-end and year-end close cycle — configured from scratch and enhanced with a custom ABAP dashboard for real-time close status monitoring.

---

## 🗂️ Project Overview

| Field | Details |
|---|---|
| **Student** | Gulshan Kumar Dubey |
| **Roll No.** | 23052158 |
| **Programme** | SAP ABAP Development |
| **Institute** | Kalinga Institute of Industrial Technology (KIIT), Bhubaneswar |
| **Module** | SAP Financial Accounting (FI) |
| **Submission Date** | 21/04/2026 |
| **Company Code** | 1000 |
| **Fiscal Year** | FY2024 (April 2023 – March 2024) |

---

## 🎯 Problem Statement

A mid-sized Indian manufacturing firm (3 states, Company Code 1000) was managing its financial close through legacy ERP exports, shared Excel files, and manual sign-offs. This resulted in:

- 🔴 Close cycles of **12–15 business days** (industry benchmark: 5 days)
- 🔴 **Duplicate journal entries** across plant codes — no centralized posting lock
- 🔴 Recurring **GR/IR reconciliation audit findings**
- 🔴 CFO reports **2–3 days stale** — no real-time P&L visibility
- 🔴 **Manual re-keying** of balances into auditor templates at year-end

**Goal:** Standardize, automate, and make fully auditable the entire R2R cycle within SAP FI, reducing close time to **under 5 business days**.

---

## ✅ Features

- **Complete 10-step R2R close cycle** simulated in sequence — from opening balance verification to year-end carry-forward
- **Custom ABAP report** (`ZFIN_PERIOD_CLOSE_REPORT`) — a real-time close status dashboard with RAG traffic-light indicators
- **Special Posting Periods (13–16)** configured for late audit adjustments after period lock
- **Dual GR/IR clearing** — automatic via F.13 and manual via MR11
- **Foreign Currency Revaluation** with automatic reversal scheduling (FAGL_FC_VAL)
- **Custom Financial Statement Version (GFIN)** — aligned to Indian GAAP Schedule III
- **Full asset accounting** — SLM and WDV depreciation keys, 87 assets, AFAB depreciation run
- **GST tax procedure** — TAXIN with IGST, CGST, SGST condition types

---

## 🔧 SAP Modules Used

| Module | Full Name |
|---|---|
| FI-GL | General Ledger Accounting |
| FI-AP | Accounts Payable |
| FI-AR | Accounts Receivable |
| FI-AA | Asset Accounting |
| FI-BL | Bank Accounting |

---

## 🛠️ Tech Stack

| Component | Tool / Version |
|---|---|
| SAP ERP | SAP ECC 6.0 EhP8 / S/4HANA 2021 |
| ABAP | ABAP 7.50 (NW AS ABAP) |
| ALV Grid | CL_SALV_TABLE / REUSE_ALV_GRID |
| SAP GUI | SAP GUI 7.70 for Windows |
| Database | SAP HANA 2.0 / Oracle 19c |
| Output | SAP Smartforms, Excel (ALV export) |
| Transport | SAP STMS (DEV → QAS → PRD) |

---

## 🔄 Process Flow (10-Step Close Cycle)

```
Step 1  →  Verify Opening Balance & Prior Period Close       [FS10N, OB52]
Step 2  →  Post Month-End Accruals & Prepayments             [FB50, FV50]
Step 3  →  Execute Asset Depreciation Run                    [AFAB, AS03]
Step 4  →  GR/IR Account Reconciliation                      [MR11, F.13]
Step 5  →  Foreign Currency Revaluation                      [FAGL_FC_VAL, OB08]
Step 6  →  Clear Open Items (AP / AR)                        [F-44, F-32]
Step 7  →  Run Custom Close Dashboard                        [ZFIN_PERIOD_CLOSE_REPORT]
Step 8  →  Financial Statement Review                        [S_ALR_87012284]
Step 9  →  Lock Posting Period 12                            [OB52]
Step 10 →  Balance Carry-Forward to Next Fiscal Year         [FAGLGVTR, F.16]
```

---

## ⭐ Key Highlights

### 🔹 Custom ABAP Dashboard — `ZFIN_PERIOD_CLOSE_REPORT`
A purpose-built ALV report that aggregates the close status of 5 critical activities into a single screen:

| Check | Status |
|---|---|
| Depreciation Run (AFAB) | 🟢 Completed — 28-Mar-2024 |
| GR/IR Clearing (F.13) | 🟡 7 open items remaining |
| Parked Documents (FBV0) | 🟢 0 pending |
| Forex Valuation (FAGL_FC_VAL) | 🟢 Completed, reversal scheduled |
| Posting Period Lock (OB52) | 🟢 Period 12 closed |

> **Close Readiness Score: 4/5** — Action required on GR/IR Account

### 🔹 SAP Tables Used
`BKPF` · `BSEG` · `FAGLFLEXT` · `T001` · `T001B` · `ANLP` · `BSAS` · `SKA1`

### 🔹 Configuration Highlights
- **250 GL accounts** created across P&L and Balance Sheet
- **Fiscal Year Variant K4** — April to March (12 periods + 4 special)
- **TAXIN tax procedure** with GST components
- **Depreciation methods:** SLM and WDV via AFAMA

---

## 🖥️ Screens / Functionality Summary

| # | Transaction | Action | Result |
|---|---|---|---|
| 1 | FB50 | Post Salary Accrual | ₹12,50,000 Dr Salary Exp / Cr Salary Payable |
| 2 | AFAB | Depreciation Run (Period 12) | ₹34,72,150 across 87 assets |
| 3 | FAGL_FC_VAL | Forex Revaluation | ₹1,23,400 unrealized loss posted |
| 4 | F.13 | GR/IR Auto-Clearing | 42 items cleared; 7 flagged for review |
| 5 | FBL3N | Line Item Review | FY2024 Salary total ₹1,50,00,000 verified |
| 6 | OB52 | Period Lock | Period 12 closed; Period 13 open for audit |
| 7 | ZFIN_PERIOD_CLOSE_REPORT | Close Dashboard | Score 4/5 — GR/IR action required |
| 8 | S_ALR_87012284 | Financial Statements | Total Assets ₹18,45,23,000; Net Profit ₹1,16,60,000 |

---

## 🚀 How to Use / Run

> **Note:** This project was developed in a SAP training/sandbox environment. To replicate or explore it, you will need access to an SAP ECC or S/4HANA system with FI module access.

### Prerequisites
- SAP GUI 7.70 or above
- Access to SAP ECC 6.0 EhP8 or S/4HANA 2021
- Role: FI Accountant / Finance Controller (with posting and configuration authorizations)

### Steps to Explore
1. **Configure Company Code 1000** via `OX02` and `OBY6`
2. **Create GL Master Data** (250 accounts) via `FS00`
3. **Set up Posting Period Variant** via `OMSY` and `OB52`
4. **Configure Asset Classes and Depreciation Keys** via `OAOA` and `AFAMA`
5. **Post test journal entries** via `FB50`
6. **Run the depreciation cycle** via `AFAB`
7. **Execute period-end transactions** in sequence (Steps 3–6 of Process Flow above)
8. **Run ZFIN_PERIOD_CLOSE_REPORT** (requires ABAP transport of custom program)
9. **Review Financial Statements** via `S_ALR_87012284`
10. **Lock the period** via `OB52`

### For ABAP Program
- Import transport of `ZFIN_PERIOD_CLOSE_REPORT` via `STMS`
- Activate via `SE38` or `SE80`
- Execute with Company Code `1000`, Fiscal Year `2024`, Period `12`

---

## 📈 Project Metrics

| Metric | Value |
|---|---|
| SAP Transactions Demonstrated | 20+ |
| Custom ABAP Objects | 1 Report (`ZFIN_PERIOD_CLOSE_REPORT`) |
| SAP Tables Referenced | 10+ |
| GL Accounts Created | 250 |
| Assets in Depreciation Run | 87 |
| Close Steps Simulated | 10 |
| Period Covered | FY2024 (Apr 2023 – Mar 2024) |

---

## 🔮 Future Improvements

- [ ] **SAP CO Integration** — cost center distribution (KSU5) and CO-FI reconciliation (FAGLCOFIIT)
- [ ] **SAP Fiori Close Cockpit** (App ID: F1222) — workflow-based close with deadlines and email triggers
- [ ] **Automated Bank Reconciliation** via MT940/BAI2 upload (FF_5 / FF.5)
- [ ] **Multi-Company Code** — intercompany postings (OBYA, F-03) for group reporting
- [ ] **SAP Analytics Cloud (SAC)** — live HANA connection for self-refreshing CFO dashboard
- [ ] **ABAP Unit Tests** — test coverage for `ZFIN_PERIOD_CLOSE_REPORT` via ABAP Unit Test Framework

---

## 👤 Author

**Gulshan Kumar Dubey**
- 🎓 SAP ABAP Development | Kalinga Institute of Industrial Technology (KIIT)
- 🏫 Roll No: 23052158
- 📅 Submission: April 2026

---

## 📄 Declaration

This project is submitted as original academic work for the SAP ERP Specialization — Financial Accounting Module at KIIT University. All configurations, ABAP programs, and process flows documented here were developed independently based on hands-on SAP training.

---

*SAP, SAP ECC, SAP S/4HANA, ABAP, and related terms are trademarks of SAP SE. This project is for academic and educational purposes only.*
