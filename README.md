# Real Estate Collection Analysis Dashboard

An end-to-end Power BI business intelligence project analyzing real estate portfolio collections, payment installments, and bank financing exposures across 8 residential developments.

## Project Overview

- **Tool:** Power BI Desktop, DAX, Power Query, Excel
- **Domain:** Real Estate Financial Analytics & Collection Tracking
- **Scope:** 8 Major Developments (One Kattameya, Zahra, Degla Landmark, Skyline, Degla Palms, Lake Front, Crystal Plaza, Rihana)
- **Scale:** 73,000+ total units, 3,000+ sold contracts, ~18.6B EGP total sold portfolio value

## Key Business Objectives

1. **Portfolio Collection Monitoring:** Track overall invoiced amounts, actual collections, and outstanding dues.
2. **Installment Lifecycle Analysis:** Monitor multi-stage payment plans across installments (P1 to P7) to spot delinquency trends.
3. **Financing Channel Breakdown:** Compare collection performance between cash buyers and bank-financed contracts.
4. **Time-Based Performance:** Measure collections before and during specific reporting cut-off periods.

## Repository Structure

```text
├── data/
│   ├── Data.xlsx
│   └── Morshedy_8_Projects_Advertised_Total_Units.xlsx
├── docs/
│   ├── Data Analysis Graduation.pdf
│   └── Route_Collection_Model_Answer_Instructors.pdf
├── pbix/
│   ├── Memaar_Al_Morshedy_Collection_Analysis.pbix
│   └── معمار المرشدي.pbix
├── .gitignore
└── README.md
```

## Report Architecture

The report features 36 interactive pages:
- **Navigation & Summary:** Welcome portal, Project Directory, Global Portfolio Summary, and Cut-off Date Summary.
- **Project Deep-Dives:** 4 dedicated views for each of the 8 projects:
  - *Overall:* Installment KPIs, collection efficiency, and project completion.
  - *Bank Segment:* Invoiced vs. collected values for bank-financed units.
  - *Cash Segment:* Performance of direct cash installment contracts.
  - *Bank-wise Matrix:* Breakdown of receivables by individual lending bank.

## How to Run

1. Clone this repository.
2. Open the `.pbix` file located in the `pbix/` directory using Microsoft Power BI Desktop.
3. Refresh data source connections if the Excel files in `data/` are relocated.
