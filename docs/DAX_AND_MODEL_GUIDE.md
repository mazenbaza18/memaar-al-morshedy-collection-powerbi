# Data Model & DAX Logic Guide

This guide documents the analytical architecture, data modeling approach, and KPI formulas powering the **36-page Power BI Dashboard**.

---

## 1. Data Model Architecture

The `.pbix` solution uses a clean, unified semantic model:
- **Consolidated Fact Layer**: All 8 project sheets from `Data.xlsx` are cleaned, standardized, and appended into a unified analytical structure, preserving project identity and segment attributes (`Cash` vs. financing `Bank`).
- **Adopted Units Dimension**: Linked from `Morshedy_8_Projects_Advertised_Total_Units.xlsx` to provide fixed denominator unit counts per compound.
- **`Dim_Date` Table**: Dedicated calendar table driving the interactive date range slicer on the **Date Summary** and **Global Summary** pages.
- **`HTML` Presentation Layer**: Custom DAX-driven HTML/CSS measures (`UI_Home_Welcome`, `UI_Compounds_Showcase`, `UI_Global_Summary_FullPage`, `UI_Date_Summary_FullPage`, `UI_Project_Overall`, `UI_Project_Bank`, `UI_Project_Cash`, `UI_Project_BankWise`) rendered via the **HTML Content** custom visual for pixel-perfect KPI cards, executive tables, and responsive styling.

---

## 2. Core KPI Definitions & Formulas

### A. Portfolio Summary KPIs
- **`# Sold`**: Count of valid customer contract rows (excluding the 3 control rows).
- **`Sold %`**:
  ```dax
  DIVIDE([# Sold], [Adopted Total Units], 0)
  ```
- **`Unit Price`**: `SUM('Fact'[Unit Price])`
- **`Invoiced Amount`**: Total due/issued value across installments P1 through P7.
- **`Amount Collected`**: Total paid amount across all collected installments.
- **`Outstanding Balance`**:
  ```dax
  [Invoiced Amount] - [Amount Collected]
  ```
- **`Bank Outstanding`**: `SUM('Fact'[Total Due])` where `Bank <> "Cash"` and `NOT ISBLANK(Bank)`.
- **`Cash Outstanding`**: `SUM('Fact'[Total Due])` where `Bank = "Cash"`.
- **`Project Completion %`**:
  ```dax
  COALESCE(AVERAGE('Fact'[POC]), 0)
  ```

### B. Installment-Level KPIs (P1 – P7)
Evaluated per installment column across `Overall`, `Bank`, and `Cash` views:
- **`Issued Invoices`**: Count of rows where installment is not `Not-Due` and (`Paid` status exists OR numeric amount > 0).
- **`Collected Invoices`**: Count of rows where installment is not `Not-Due` and `Paid` status exists.
- **`Collection Rate %`**:
  ```dax
  DIVIDE([Collected Invoices], [Issued Invoices], 0)
  ```
- **`Outstanding Invoices`**:
  ```dax
  [Issued Invoices] - [Collected Invoices]
  ```
- **`Outstanding %`**:
  ```dax
  DIVIDE([Outstanding Invoices], [Issued Invoices], 0)
  ```
- **`Total Invoice Amount`**: `[Collected Amount] + [Outstanding Amount]`

### C. Date Cut-Off Analysis (`OLD` vs. `NEW`)
Controlled dynamically by `Dim_Date[Date]` slicer boundaries (`Selected Start Date = MIN(Dim_Date[Date])`, `Selected End Date = MAX(Dim_Date[Date])`):
- **`Collected OLD`**: `SUM(Total Paid)` for customer rows where `Date < Selected Start Date`.
- **`Collected NEW`**: `SUM(Total Paid)` for customer rows where `Selected Start Date <= Date <= Selected End Date`.
- **`Outstanding OLD`**: `SUM(Total Due)` for customer rows where `Date < Selected Start Date`.
- **`Outstanding NEW`**: `SUM(Total Due)` for customer rows where `Selected Start Date <= Date <= Selected End Date`.

### D. Bank-Wise Exposure
Groups financed contracts by lending institution (excluding `Cash` and blanks) to evaluate:
- **Customer Rows**, **Unit Price**, **Invoiced Amount**, **Amount Collected**, and **Outstanding Balance** per bank (e.g., National Bank of Egypt, Banque Misr, CIB, Banque du Caire, QNB Egypt, EGBANK, Credit Agricole Egypt, AAIB, AlexBank, Housing & Development Bank).
