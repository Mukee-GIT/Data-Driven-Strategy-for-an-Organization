# Data-Driven Strategy for an Organization
**Digital & Analytics Transformation Blueprint for Schneider Electric Regional Administration**

---

## 📌 Project Overview
Schneider Electric's Regional Administration operates across a complex cross-functional landscape spanning **Finance, Project Delivery, Procurement, Master Data Management, Accounts Payable, and Service Planning**. Despite shared enterprise platforms (SAP, Oracle, Salesforce), decentralised business units suffered from unstructured email/phone intake, inconsistent data capture, high rework cycles, and reactive decision-making[cite: 14, 15, 22].

Developed by a five-member consulting team at **Macquarie University Business School**, this project applies a structured seven-task analytical framework to design a **Hybrid Shared Services operating model** backed by **Jira intake standardisation**, **Power BI decision-support dashboards**, and **SAP/RPA automation**[cite: 14, 15, 23, 24].

### 🎯 Projected Transformation Impact
* **Rework Rate:** `↓ 50%` (from `~23.3%` baseline)[cite: 14, 28]
* **Invoice Corrections:** `↓ 40%` (from `18.92%` baseline)[cite: 14, 28]
* **SLA Attainment:** `≥ 90%` across regional service requests[cite: 14, 28]
* **Task Automation Coverage:** `≥ 30%` of repetitive administrative entries[cite: 14, 28]
* **Forecast Accuracy (MAPE):** Reduced from `18.92%` to `< 8–10%`[cite: 28]

---

## 👤 My Contributions & Ownership
As a core contributor on the consulting team, I led the data architecture specification, governance design, financial KPI visualization, and stakeholder value modelling for administrative and support teams:

* **Appendix Requirements & Data Schema (`Appendix Requirement Final.xlsx`):** Designed and documented the 9-table relational data model (`Projects`, `Bookings`, `DeBookings`, `Forecasts`, `Purchases`, `Billing`, `Timesheets`, `Requests`, and `AdminOps`), including primary/foreign key mappings, data types, validation ranges, and null-handling rules[cite: 17, 18, 39, 40, 41, 42, 43].
* **Finance Controller Visual KPI Dashboard:** Built the Power BI financial analytics view tracking forecast accuracy (`18.92%` MAPE vs. `10%` target), total revenue leakage (`$10.62M AUD`), root-cause attribution (`61.58%` driven by `DATA_QUALITY`), invoice ageing, and correction flags[cite: 19, 20].
* **Target Operating Model — Roles, Capabilities & RACI Matrix:** Defined the governance structure across 8 key functional roles (Regional Admin Lead, Data Analyst, Automation Lead, Process Owner, Change Champion, Project Manager, Finance Controller, and Accounts Payable) and mapped hard/soft skill pathways for role-based enablement[cite: 22, 23, 26].
* **Value Proposition (Admin Teams & Support Functions):** Quantified operational benefits for Regional Admin teams (`50%` rework reduction, `≥90%` SLA attainment, `≥30%` automation) and Support Functions (`40%` reduction in correction cycles, `50%` drop in de-bookings)[cite: 27].

---

## 🏗️ Relational Data Architecture & Schema
The synthetic operational dataset integrates **9 interrelated tables** joined via `Project_ID` (`PRJ-1001` to `PRJ-1030`) across four Business Units (`DIGITAL`, `ENERGY`, `INFRA`, `BUILDINGS`)[cite: 16, 17, 39]. All PII is pseudonymised (`EMP-0021` to `EMP-0099`) in line with Australian Privacy Principles[cite: 16, 22, 41, 42].

<img width="1211" height="780" alt="Dataset Relationship Flowchart" src="https://github.com/user-attachments/assets/cda8bc04-f10b-40e1-b323-83d955ef25b7" />

| Table | Primary Key | Key Analytical Attributes | Operational Purpose |
| :--- | :--- | :--- | :--- |
| **Projects** | `Project_ID` | `BU`, `Manager`, `Status`, `ContractType`, `Total Value (AUD)` | Core dimension table linking all operational records[cite: 17, 39] |
| **Bookings** | `Booking_ID` | `BookingAmount`, `Channel`, `PreCheckCompleted` | Tracks booking intake channels and pre-check compliance[cite: 17, 39, 40] |
| **DeBookings** | `DeBooking_ID` | `ReasonCode`, `RootCause`, `DeBookedAmount` | Quantifies revenue reversals and root-cause categories[cite: 17, 43] |
| **Forecasts** | `Forecast_ID` | `ForecastRevenue`, `Actuals`, `Confidence`, `Method`, `MAPE` | Evaluates manual vs. automated forecast accuracy[cite: 17, 40] |
| **Purchases** | `Purchase_ID` | `Category`, `Amount`, `GRStatus`, `GRDate`, `Purchase Date` | Monitors purchase orders and 3-day Goods Receipt SLAs[cite: 17, 40] |
| **Billing** | `Invoice_ID` | `InvoiceAmount`, `InvoiceStatus`, `CorrectionFlag`, `AgeDays` | Tracks invoice ageing, DSO risk, and post-issue rework[cite: 17, 41] |
| **Timesheets** | `Timesheet_ID` | `EmployeeID`, `Hours`, `UploadSource`, `LateFlag` | Audits weekly submission timeliness and manual vs. SAP uploads[cite: 17, 41] |
| **Requests** | `Request_ID` | `RequestType`, `Channel`, `TouchTime`, `WaitTime`, `FirstTimeRight` | Measures queue bottlenecks and SLA breach rates by channel[cite: 17, 42] |
| **AdminOps** | `Task_ID` | `TaskType`, `ReworkFlag`, `System`, `AutomationFlag` | Evaluates manual vs. automated task execution performance[cite: 17, 42, 43] |

---

## 📊 Power BI Analytics — Finance Controller Dashboard
As part of a wider multi-persona analytics suite (which also included companion views built by teammates for Project Managers and Regional Administrators), I designed and built the **Finance Controller Dashboard** to diagnose forecast variance, revenue leakage drivers, and overdue invoice risk across business units:

<img width="1262" height="711" alt="Finance Controller" src="https://github.com/user-attachments/assets/f7a85123-39a3-4379-a3d7-2cfc67646411" />

* **Forecast Accuracy (`18.92%` MAPE vs. `10%` Target):** Reveals that overall forecast error is nearly double the target threshold, driven primarily by manual forecasting in the `DIGITAL` and `ENERGY` business units compared to `SAP-auto` entries.
* **Revenue Leakage Attribution (`$10.62M` AUD):** Demonstrates that **`61.58%` (`$6.54M`)** of total de-bookings stem from preventable `DATA_QUALITY` errors, validating the need for automated intake validation gates.
* **Invoice Ageing & Correction Risk (`23.33%` Correction Rate):** Flags high-age overdue accounts (such as `PRJ-1003` at `138` cumulative age days and `2` correction flags) to prioritize Days Sales Outstanding (DSO) recovery.

## 🏛️ Governance, RACI Matrix & Capability Enablement

### RACI Governance Framework
To eliminate duplicated effort across business units, accountability is standardised across core administrative workflows (`R` = Responsible, `A` = Accountable, `C` = Consulted, `I` = Informed)[cite: 22, 23]:

| Core Process / Task | Regional Admin Lead | Data Analyst | Automation Lead | Process Owner | Change Champion | Project Manager | Finance Controller | Accounts Payable |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pre-Booking Checks** | **R** | — | — | **A** | — | **C** | **C** | — |
| **Goods Receipting Alerts** | **C** | **R** | **A** | — | — | **C** | — | — |
| **Invoice Readiness Scoring** | — | **R** | **C** | — | — | **C** | **A** | — |
| **Request Intake & Triage** | **R** | — | **C** | **A** | **C** | **C** | — | **I** |
| **Timesheet Processing** | **R** | **C** | **A** | — | — | **I** | — | — |
| **Dashboard & Reporting** | **C** | **R** | **C** | **A** | **I** | **I** | **C** | **I** |

### Hard & Soft Skills Enablement Matrix
Role-based learning pathways pair technical platform proficiency with behavioral change leadership[cite: 25, 26]:
* **Hard Skills:** Power BI & DAX modeling, SAP/Oracle ERP data validation, Jira workflow & SLA configuration, RPA bot exception handling, and data quality profiling[cite: 18, 23, 26, 30].
* **Soft Skills:** Cross-functional stakeholder communication (*"What's In It For Me"* alignment), frontline change advocacy, psychological safety facilitation, and proactive risk escalation[cite: 24, 25, 26].

---

## 💼 Stakeholder Value Proposition: Admin Teams & Support Functions

| Stakeholder Group | Current Baseline Pain Points | Target Transformation Value |
| :--- | :--- | :--- |
| **Regional Admin Teams** | High "swivel-chair" manual entry across emails/spreadsheets; `33.3%` task rework rate; `40.4h` queue delays on GR-Posts[cite: 20, 21, 27]. | **50% reduction in rework**, **≥90% SLA attainment**, and **≥30% automation** of repetitive booking, timesheet, and GR entries[cite: 27]. |
| **Support Functions** *(Finance, AP, MDM, Procurement)* | Downstream billing errors (`23.33%` correction rate), `$10.62M` de-booking leakage, and unreliable manual forecasts (`18.92%` MAPE)[cite: 19, 20, 27]. | **40% reduction in invoice correction cycles**, **50% drop in de-bookings**, and forecast MAPE lowered to **8–10%** via structured intake validation gates[cite: 27]. |

---

## 🤝 Team & Acknowledgments
Completed collaboratively as part of **BUSA8030 — Management of Data, Analytics and Change** at **Macquarie University**[cite: 13, 14]:
* **Mukeshraj Dhayalan**
* **Lukas Nathan Sutandi** — Co-Author & Consulting Team Member[cite: 13]
* **Dheeraj Shankar** — Co-Author & Consulting Team Member[cite: 13]
* **Arun Souri Sadineni** — Co-Author & Consulting Team Member[cite: 13]
* **Shirshak Shrestha** — Co-Author & Consulting Team Member[cite: 13]

---

## 📄 Full Report & License
* **Full Consulting Report:** Complete 31-page academic report available upon request.
* **Copyright:** © 2026 Mukeshraj Dhayalan, Lukas Nathan Sutandi, Dheeraj Shankar, Arun Souri Sadineni, and Shirshak Shrestha. All rights reserved. Published for educational portfolio and showcase purposes only.



