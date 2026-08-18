# Product-Pricing-Optimization-Simulator

## Project Overview
This repository package analyzes the supplied 100-record pricing strategy dataset.

## Files
- `Pricing_Strategy_Analytics_Dashboard.xlsx` — interactive Excel dashboard, cleaned data, summaries, and data-quality notes.
- `Pricing_Strategy_Analytics_Report.pdf` — executive report with findings, segment/regional analysis, recommendations, and limitations.
- `Pricing_Strategy_Documentation.docx` — methodology and documentation.
- `Pricing_Strategy_Analysis.csv` — cleaned/analysis-ready customer-level dataset.
- `README_Pricing_Strategy_Analytics.md` — GitHub project overview.

## Headline KPIs
- Unique customers: 100
- Segments: 5
- Regions: 4
- Analyst-adjusted revenue: 13,590,534
- Analyst-adjusted gross profit: 11,754,434
- Average gross margin: 85.0%
- Average LTV:CAC: 17.1x
- Average churn: 5.0%

## Main Insight
The supplied recommendations are strongly segmented: students are mostly assigned penetration pricing/reductions, while Mid-Market and Enterprise are predominantly assigned premium pricing and price increases.

## Data Quality
The source contains a duplicated C001–C100 block. It also contains visibly incomplete values in several financial cells. These were flagged and repaired only in separate analyst fields where necessary. See the workbook's `Data Quality Notes` sheet for details.

## Suggested GitHub Structure
```text
pricing-strategy-analytics/
├── data/
│   └── Pricing_Strategy_Analysis.csv
├── dashboard/
│   └── Pricing_Strategy_Analytics_Dashboard.xlsx
├── docs/
│   └── Pricing_Strategy_Documentation.docx
├── reports/
│   └── Pricing_Strategy_Analytics_Report.pdf
└── README.md
```
