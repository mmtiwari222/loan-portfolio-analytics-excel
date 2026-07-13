# Loan Portfolio & Collections Analytics Dashboard (Excel)

An end-to-end Excel analytics project simulating loan-portfolio MIS reporting for a microfinance institution (MFI) — raw data ingestion, formula-driven data cleaning, KPI computation, and an executive dashboard.

## 🎯 Business Problem

Branch-level loan and collections data in lending institutions is typically scattered across systems and reported to leadership manually — slow, error-prone, and blind to early warning signs (which branches or officers are slipping) until month-end. Bad source data (duplicates, missing fields, inconsistent formats) further distorts these manual reports without anyone noticing.

## 💡 What This Solves

- **Portfolio visibility** — single view of disbursement, collections, and outstanding across 15 branches instead of stitching together separate branch reports
- **Early risk detection** — PAR (Portfolio at Risk) bucket analysis flags loans slipping into 31-90 / 90+ day overdue *before* they become full NPAs, enabling proactive collections instead of reactive write-offs
- **Performance accountability** — branch-wise NPA-rate heatmap and loan-officer ranking make underperformance visible immediately, not at quarter-end
- **Data trust** — the `Data_Quality_Flag` layer auto-catches missing/duplicate records so KPIs aren't silently distorted by bad source data (the date-parsing bug below is a real example of the kind of silent error this is designed to catch)
- **Faster refresh cycle** — every KPI is formula-linked to source data, so updating for a new month means dropping in new rows, not rebuilding pivots/charts from scratch

## 📊 Project Overview

Built to mirror the real MIS reporting workflow used in BFSI/lending businesses: messy source data comes in, gets cleaned and validated, and gets turned into branch-level and portfolio-level decision-ready metrics.

**Business context (synthetic data):** 15 branches across 5 states, ~2,800 loans across 4 products (Group Loan, Individual Loan, MSME Loan, Gold Loan), FY2025.

## 🗂️ Workbook Structure

| Sheet | Purpose |
|---|---|
| `README` | Project overview, methodology, assumptions |
| `Dashboard` | 6 KPI cards + 4 charts (branch disbursement, product mix, monthly trend, PAR buckets) |
| `Summary_Analysis` | 5 formula-driven KPI tables — branch performance, product mix, portfolio-at-risk buckets, top loan officers, monthly disbursement trend |
| `Cleaned_Data` | 2,800+ rows, fully formula-driven from `Raw_Data` (no hardcoded values) with a `Data_Quality_Flag` column |
| `Raw_Data` | Original "as-imported" messy dataset — inconsistent casing, blanks, duplicates, mixed date formats |

## 🛠️ Key Excel Techniques Demonstrated

- **Data cleaning:** `TRIM`, `PROPER`, `VALUE`, `DATEVALUE`/explicit date parsing, `ABS`, `IFERROR`
- **Aggregation:** `SUMIFS`, `COUNTIFS`, `AVERAGEIFS` across multiple criteria
- **Data quality control:** `COUNTIF`-based duplicate detection, conditional flagging (`Missing Data` / `Duplicate` / `OK`)
- **Conditional formatting:** color scales (NPA-rate heatmap), data bars (disbursement)
- **Dashboard design:** KPI cards, Bar / Pie / Line charts — all series formula-linked, not static
- **Time intelligence:** `DATE` / `EDATE`-based monthly trend bucketing

## 🐛 Data Quality Bug Found & Fixed

During validation, a date-parsing ambiguity was discovered: mixing `DD/MM/YYYY` and `MM/DD/YYYY` text formats in the same column caused Excel's locale-based date parsing to silently fail for ~46 rows (wherever day > 12), which understated the Monthly Disbursement Trend total versus the Branch-wise Total. Fixed by (a) standardizing the source format convention and (b) replacing locale-dependent `DATEVALUE()` with explicit `DATE()`-based parsing. Verified post-fix: Monthly Trend total now reconciles exactly with the Branch-wise Total — **0 formula errors across 48,000+ formulas**.

## 📁 Files

- `Loan_Portfolio_Analytics_Dashboard.xlsx` — the workbook
- `raw_data.csv` — source messy dataset (for reference/reproducibility)
- `cleaned_data.csv` — cleaned dataset (calculated values, exported from the Cleaned_Data sheet)

## ✅ Verification

All 48,057 formulas recalculated with 0 errors. Cross-table totals reconciled (branch-wise disbursement = monthly-trend disbursement = product-wise disbursement).

## 📸 Screenshots

### Dashboard
![Dashboard](screenshots/01_dashboard.png)

### Summary Analysis
![Summary Analysis](screenshots/02_summary_analysis.png)

### Cleaned Data (formula-driven)
![Cleaned Data](screenshots/03_cleaned_data_formulas.png)

### Raw Data (before cleaning)
![Raw Data](screenshots/04_raw_data.png)

## 👤 Author

Madanmohan Tiwari — Aspiring AI-Powered Data Analyst
[LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/mmtiwari222)

`#DataAnalyst` `#Excel` `#LearningInPublic`
