# Data Dictionary

This document describes the raw data sources, schema, and business rules used in the **Memaar Al Morshedy Collection Analysis** Power BI project.

---

## 1. Source Workbooks

### `data/Data.xlsx`
Contains **8 worksheets**, one per real estate compound:
1. `One Kattameya Compound`
2. `Zahra North Coast`
3. `Degla Landmark`
4. `Skyline Katamya Compound`
5. `Degla Palms 6 October Compound`
6. `Lake Front 6`
7. `Crystal Plaza Maadi Compound`
8. `Rihana`

### `data/Morshedy_8_Projects_Advertised_Total_Units.xlsx`
Contains the adopted total advertised unit counts (`Morshedy Projects` sheet) used as the denominator for `Sold %` across all 8 compounds (totaling **73,943 units**).

---

## 2. Standardized 21-Column Schema (`Data.xlsx`)

Every project worksheet shares an identical 21-column structure:

| # | Original Arabic Column | English Meaning | Data Type | Description |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `اسم العميل` | Customer Name | Text | Buyer full name (also holds summary labels in the 3 control rows at the bottom of each sheet) |
| 2 | `رقم الهوية` | Customer ID | Text | National ID or customer identifier |
| 3 | `رقم الوحدة` | Unit Number | Text/Int | Physical unit number |
| 4 | `كود الوحدة` | Unit Code | Text | Unique unit code (e.g., `OKC-000001`) |
| 5 | `سعر الوحدة` | Unit Price | Decimal | Total contractual selling price of the unit (EGP) |
| 6 | `نسبة الانجاز من الاستشاري الهندسي` | Engineering Completion % | Percentage | Construction progress reported by the engineering consultant |
| 7 | `جدول الدفعات` | Payment Schedule | Text | Installment percentage plan (e.g., `20%, 20%,20%, 15%,15%, 5%, 5%`) |
| 8–14 | `الدفعة 1` – `الدفعة 7` | Installments P1 – P7 | Mixed Text/Numeric | Installment state and/or amount (see Section 3) |
| 15 | `مجموع الدفعات المستحقة` | Total Due Installments | Decimal | Remaining unpaid due balance for the customer |
| 16 | `مجموع الدفعات المدفوعة` | Total Paid Installments | Decimal | Total amount already collected from the customer |
| 17 | `البنك` | Bank / Payment Channel | Text | Financing bank name (e.g., `البنك الأهلي المصري`, `CIB`, `Banque Misr`) or `Cash` |
| 18 | `تاريخ عقد البيع` | Sales Contract Date | Date | Date the contract was signed |
| 19 | `POC` | Percentage of Completion | Percentage | Project completion metric used for the `Project Completion %` KPI |
| 20 | `رقم عقد البيع` | Sales Contract Number | Text | Contract reference code (e.g., `OKC0001`) |
| 21 | `Date` | Reporting Date | Date | Transaction/reporting date used for `OLD` vs `NEW` cut-off analysis |

---

## 3. Installment Cell State Classification

Installment columns (`الدفعة 1` to `الدفعة 7`) contain mixed text and numeric values representing three distinct business states:

1. **PAID**
   - Indicates the installment became due and was collected (e.g., prefixed with `تم السداد` followed by the numeric amount).
   - Counts toward **Issued Invoices**, **Collected Invoices**, and **Collected Amount**.
2. **DUE - NOT PAID (Outstanding)**
   - Indicates the installment became due (`> 0` numeric value without paid status) and has not been collected yet.
   - Counts toward **Issued Invoices**, **Outstanding Invoices**, and **Outstanding Amount**.
3. **NOT DUE**
   - Marked as `غير مستحقة` (Not Due).
   - Excluded from **Issued Invoices** and all due/collected totals.

---

## 4. Control Rows Handling

At the bottom of each worksheet, three special summary rows appear (`Summary Total`, `Paid Installments`, `Remaining Installments`). During ETL:
- **Customer-level metrics** (`# Sold`, `Sold %`, `OLD/NEW` date analysis, Bank/Cash segmentation) strictly **exclude** these 3 control rows.
- **Control totals** serve as reconciliation benchmarks verifying that `Invoiced Amount = Amount Collected + Outstanding Balance`.
