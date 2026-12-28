# Loan Portfolio & Asset Quality Dashboard (Power BI)

Interactive Power BI report built to monitor loan portfolio size, delinquency buckets, NPA deterioration, and branch-level credit risk using monthly snapshot data through December 2025.

## Files Included
- `PowerBI_Project2_HarshaVardhanBajjuri.pbix` — Full Power BI Desktop report and data model
- `PowerBI_Project2_HarshaVardhanBajjuri.pdf` — Static 3-page PDF export
- `PowerBI_Project2_HarshaVardhanBajjuri_Summary.docx` — Executive summary (under 150 words)

## Report Pages
1. **Portfolio** — *How big is our loan portfolio and how is delinquency distributed?* KPI cards with MoM % indicators (`Outstanding`, `NPA %`, `Active Loans`), DPD bucket distribution, and monthly `Outstanding` trend.
2. **Asset quality** — *Where is asset quality deteriorating?* Monthly `NPA %` trend line (decoupled from the month slicer), `NPA %` by product, and `NPA %` by region.
3. **Branch scorecard** — *Which branches require immediate risk intervention?* Worst branches table (`Active Loans >= 50`, Top 3 by `NPA %`) and full branch summary table.
4. **Branch Loans** *(hidden drill-through page)* — *Which loans drive this branch's risk?* Loan-level breakdown (`loan_id`, `product`, `Outstanding`, `Latest DPD`) accessible by right-clicking any branch on **Branch scorecard**.

## Key Findings (Dec 2025)
- **Portfolio & NPA:** Closed at ₹3,525.99M across 3,000 active loans (-₹35.75M / -1.00% MoM vs Nov 2025). NPA (>90 DPD) reached ₹64.40M (**1.83%**), up from **1.12%** in Aug 2025 and **+2.1 bps** MoM.
- **Early delinquency:** ₹108.21M (**3.07%**) sits in 1–90 DPD, including ₹42.32M in 31–90 DPD and ₹14.91M (**0.42%**) in 61–90 DPD. If the 61–90 DPD bucket rolls past 90 days, NPA could reach **2.25%** in Q1 2026.
- **Product & region:** Personal (**4.7%**) and MSME (**3.9%**) drive ₹29.80M (**46.3%** of total NPA), ahead of Gold (**2.1%**), Auto (**1.7%**), and Home (**1.2%**). By region: North **2.9%**, West **2.0%**, South **1.3%**, East **1.0%**.
- **Branch concentration:** Ahmedabad Navrangpura (**6.2%**, 140 loans; 9 NPA loans, peaking at `LN101617` with 675 DPD), Gurugram Cyber City (**5.7%**, 145 loans), and Patna Boring Road (**4.4%**, 75 loans) account for ₹25.74M (**40.0%** of total NPA).

## Recommended Actions
1. Focus collections and credit underwriting checks on the top three stressed branches and North-region Personal/MSME accounts.
2. Start early follow-ups on 31–90 DPD accounts (₹42.32M) before they roll past 90 days.

## Technical Implementation
- **Star-schema model:** Fact table (`monthly snapshots`) linked to `loans`, `branches`, and a dedicated `Date` table, synced via a `'Date'[Month Year]` slicer across the three main pages.
- **Core DAX measures:** `Outstanding`, `Active Loans`, `NPA Outstanding`, `NPA %`, `Outstanding PM`, `Outstanding MoM %`, `NPA % PM`, `NPA % MoM` (using `EOMONTH`), and `Latest DPD` (so drill-through tables do not sum DPD across months).
- **UX & navigation:** Page navigator across the three main pages (with hidden pages excluded), conditional color rules on MoM KPI cards, and drill-through with `Keep all filters` enabled.

## Dashboard Preview

### Portfolio
![Portfolio Page](screenshots/portfolio.png)

### Asset Quality
![Asset Quality Page](screenshots/asset_quality.png)

### Branch Scorecard
![Branch Scorecard Page](screenshots/branch_scorecard.png)
