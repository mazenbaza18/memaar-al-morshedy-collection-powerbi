# Memaar Al Morshedy — Real Estate Collection & Portfolio Risk Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Advanced%20Measures-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL%20Pipeline-217346?style=for-the-badge)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-Source%20Data-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Status](https://img.shields.io/badge/Pages-36%20Interactive%20Views-success?style=for-the-badge)

An end-to-end **Business Intelligence & Financial Collection Analytics** solution built in **Microsoft Power BI** for **Memaar Al Morshedy** (developed as the Final Power BI Project in the Route Academy Data Analysis Diploma).

The dashboard tracks **73,943 total advertised units** and **3,088 sold contracts** totaling **18.64 Billion EGP** in unit value across **8 major residential and coastal developments**, giving executive management full visibility into invoiced installments, collected cash, bank financing exposure, and collection risk—without ever opening raw Excel spreadsheets.

---

## Executive Summary & Portfolio KPIs

| Metric | Value | Share / Rate |
| :--- | :--- | :--- |
| **Total Advertised Units** | **73,943** | Across 8 Compounds |
| **Total Sold Units** | **3,088** | **4.18%** Sold Rate |
| **Total Sold Unit Value** | **18,640,215,000 EGP** | ~18.64 Billion EGP |
| **Total Invoiced Amount** | **13,879,027,300 EGP** | ~13.88 Billion EGP |
| **Total Amount Collected** | **13,088,013,975 EGP** | **94.30%** Value Collection Rate |
| **Total Outstanding Balance** | **791,013,325 EGP** | **5.70%** Unpaid Due |
| — *Bank Financing Outstanding* | *521,878,925 EGP* | *65.98% of Outstanding* |
| — *Cash Segment Outstanding* | *269,134,400 EGP* | *34.02% of Outstanding* |

---

## Portfolio Performance Breakdown (All 8 Projects)

| Project Name | # Units | # Sold | Sold % | Unit Price (EGP) | Invoiced Amount (EGP) | Collected Amount (EGP) | Bank Outstanding | Cash Outstanding | Total Outstanding |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **One Kattameya Compound** | 3,572 | 640 | 17.92% | 3,405,310,000 | 2,493,322,150 | 2,370,514,900 | 80,743,350 | 42,063,900 | 122,807,250 |
| **Zahra North Coast** | 25,132 | 20 | 0.08% | 145,374,000 | 145,374,000 | 118,002,700 | 0 | 27,371,300 | 27,371,300 |
| **Degla Landmark** | 5,082 | 600 | 11.81% | 2,946,844,000 | 2,946,844,000 | 2,791,641,350 | 155,202,650 | 0 | 155,202,650 |
| **Skyline Katamya Compound** | 13,500 | 528 | 3.91% | 5,667,579,000 | 5,384,200,050 | 5,186,249,300 | 75,035,350 | 122,915,400 | 197,950,750 |
| **Degla Palms 6 October** | 23,928 | 279 | 1.17% | 1,309,473,000 | 597,703,250 | 516,028,550 | 46,682,000 | 34,992,700 | 81,674,700 |
| **Lake Front 6 October** | 1,203 | 249 | 20.70% | 1,380,254,000 | 276,050,800 | 207,128,600 | 39,762,200 | 29,160,000 | 68,922,200 |
| **Crystal Plaza Maadi** | 635 | 317 | 49.92% | 1,519,421,000 | 1,017,194,800 | 975,515,950 | 29,047,750 | 12,631,100 | 41,678,850 |
| **Rihana / Rayhanna Avenue** | 891 | 455 | 51.07% | 2,265,960,000 | 1,018,338,250 | 922,932,625 | 95,405,625 | 0 | 95,405,625 |
| **TOTAL PORTFOLIO** | **73,943** | **3,088** | **4.18%** | **18,640,215,000** | **13,879,027,300** | **13,088,013,975** | **521,878,925** | **269,134,400** | **791,013,325** |

---

## Architecture & Data Pipeline

```mermaid
flowchart LR
    A["Raw Excel Sheets<br/>(8 Compounds + Adopted Units)"] --> B["Power Query ETL<br/>• Exclude 3 Control Rows<br/>• Parse Paid / Due / Not-Due<br/>• Standardize 21 Columns"]
    B --> C["Semantic Data Model<br/>• Unified Fact Table<br/>• Dim_Date Calendar<br/>• Adopted Units Dim"]
    C --> D["DAX Calculation Engine<br/>• Summary & Installment KPIs<br/>• OLD vs NEW Cut-off Logic<br/>• Bank vs Cash Segmentation"]
    D --> E["36-Page Power BI UI<br/>• Action Button Navigation<br/>• Dynamic HTML/CSS Visuals<br/>• Executive & Bank Views"]
```

### Key Technical Highlights
1. **Complex Installment Cell Parsing**: Source installment columns (`P1`–`P7`) mix Arabic status prefixes (e.g., `تم السداد ...`), `غير مستحقة` (Not Due), and raw overdue numeric values. Each cell is classified into `PAID`, `DUE - NOT PAID`, or `NOT DUE` before aggregating counts and amounts.
2. **Control Row Isolation & Reconciliation**: Every project sheet ends with three summary rows (`Summary Total`, `Paid Installments`, `Remaining Installments`). These are excluded from customer counts and date slicing, and used strictly to validate `Invoiced Amount = Collected Amount + Outstanding Balance`.
3. **Custom HTML/CSS UI Rendering in Power BI**: Alongside native slicers and action buttons, the report uses the **HTML Content** custom visual driven by dynamic DAX measures (`UI_Global_Summary_FullPage`, `UI_Date_Summary_FullPage`, `UI_Project_Overall`, etc.) to deliver crisp executive scorecards and matrix tables.

---

## Dashboard Navigation (36 Pages)

The report is designed for **zero-tab-hunting navigation** using dedicated action buttons across all 36 pages:

- **Welcome & Showcase (2 Pages):**
  - `Welcome`: Executive entry portal.
  - `Projects`: Interactive directory to jump directly to any of the 8 compounds.
- **Global Analytics (2 Pages):**
  - `Global Summary`: Portfolio-wide comparison of sales, invoiced amounts, collections, and bank/cash receivables.
  - `Date Summary`: Dynamic cut-off period analysis comparing `OLD` (`Date < Start`) vs. `NEW` (`Start <= Date <= End`) collections and outstanding balances.
- **Project Deep-Dives (32 Pages — 4 Pages × 8 Compounds):**
  - `Overall`: Installment-by-installment (`P1`–`P7`) funnel showing Issued Invoices, Collected Invoices, Collection Rate %, Outstanding Invoices, and Project Completion % (`POC`).
  - `Bank`: Same installment KPIs filtered exclusively to bank-financed customers.
  - `Cash`: Same installment KPIs filtered exclusively to direct cash customers.
  - `Bank-wise`: Exposure matrix across lending institutions (National Bank of Egypt, Banque Misr, CIB, Banque du Caire, QNB Egypt, EGBANK, Credit Agricole, AAIB, AlexBank, Housing & Development Bank).

---

## Key Business Insights & Recommendations

1. **Strong Overall Collection, Concentrated Late-Stage Risk**: The portfolio achieves a **94.30% collection rate** (13.09B EGP collected out of 13.88B EGP invoiced). However, delinquency rises sharply in later installments (`P4`–`P7`), such as Degla Landmark's `P7` (only 2.17% collected, 143.99M EGP outstanding).
2. **Bank vs. Cash Risk Split**: Roughly **66% (521.88M EGP)** of the total 791.01M EGP outstanding balance sits with bank-financed contracts, while **34% (269.13M EGP)** is in the Cash segment—driven heavily by Skyline Katamya (122.92M EGP cash outstanding) and One Kattameya (42.06M EGP cash outstanding).
3. **Lending Concentration**: **National Bank of Egypt (NBE)** and **Banque Misr** represent the largest financed volumes across mature projects like One Kattameya, Degla Landmark, and Rihana, requiring dedicated bank-liaison follow-up to clear pending disbursements.
4. **Sales Velocity Variance**: Mature urban compounds like **Rihana (51.07% sold)** and **Crystal Plaza Maadi (49.92% sold)** lead absorption, whereas mega-scale developments like **Zahra North Coast (0.08% sold in dataset)** and **Degla Palms (1.17% sold)** highlight inventory where sales-to-collection tracking should be paired with marketing attribution.

---

## Repository Structure

```text
├── data/
│   ├── Data.xlsx                                       # 8-sheet raw customer & installment data
│   └── Morshedy_8_Projects_Advertised_Total_Units.xlsx # Adopted total units per compound
├── docs/
│   ├── DATA_DICTIONARY.md                              # 21-column schema, states, & control rows
│   ├── DAX_AND_MODEL_GUIDE.md                          # Data model & DAX measure definitions
│   ├── Data Analysis Graduation.pdf                    # Project brief & architecture specs
│   └── Route_Collection_Model_Answer_Instructors.pdf   # Validated benchmark figures
├── pbix/
│   ├── Memaar_Al_Morshedy_Collection_Analysis.pbix     # Power BI Desktop report (EN filename)
│   └── معمار المرشدي.pbix                              # Power BI Desktop report (AR filename)
├── .gitignore
├── LICENSE
└── README.md
```

---

## How to Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/mazenbaza18/memaar-al-morshedy-collection-powerbi.git
   ```
2. Open `pbix/Memaar_Al_Morshedy_Collection_Analysis.pbix` in **Microsoft Power BI Desktop**.
3. If updating data sources, point Power Query parameters/paths to the `data/` folder and click **Refresh**.

---

## Author

**Mazen Ali**  
Computer Science Student (Data Analysis Track) @ Menoufia National University (MNU) | Data Analyst & Power BI Developer  
- LinkedIn: [Mazen Baza](https://www.linkedin.com/in/mazen-baza-75899b329/)
- GitHub: [@mazenbaza18](https://github.com/mazenbaza18)
- Email: mazenbaza188@gmail.com
