# Meridian Corporate Bank – Profitability & Risk Dashboard

## Project Overview

The **Meridian Corporate Bank – Profitability & Risk Dashboard** is an end-to-end Power BI project designed to analyze corporate banking performance, profitability, lending margins, loan exposure, and credit risk.

The dashboard provides a consolidated view of key financial metrics, helping management understand portfolio performance, identify margin pressure, monitor overdue loans, and evaluate the impact of provisions on net profit.

## Business Problem

Financial information such as loan balances, interest income, funding costs, operating expenses, and credit risk indicators can be difficult to analyze when viewed separately.

The objective of this project was to develop an interactive Power BI dashboard that brings these metrics together and supports better financial and risk analysis.

Key business questions:
- How is the bank performing in terms of profitability?
- Is loan portfolio growth translating into higher earnings?
- How are funding costs affecting Net Interest Margin?
- Which months experienced financial losses?
- Where is credit risk increasing?
- How are provision expenses affecting net profit?

## Dashboard Features

### 1. Financial Performance KPIs
- Loan Book
- Interest Income
- Net Interest Income (NII)
- Net Profit

### 2. Profitability & Margin Analysis
- Net Interest Margin (NIM)
- Cost of Funds
- Yield on Advances
- Operating Income vs Operating Expense
- Net Profit Margin

### 3. Monthly Trend Analysis
- Interest Income vs Interest Expense
- Net Interest Margin trends
- Operating Income vs Operating Expense
- Net Profit Margin trends

### 4. Profitability Bridge
A profitability bridge visualizes the contribution of income and expenses towards the final net profit.

### 5. Loan & Risk Analysis
- Total Risk Exposure
- Total Loan Exposure
- Performing Loan Book
- Overdue Principal
- Provision Amount
- 30+ DPD Exposure
- 90+ DPD Exposure
- High-Risk Exposure
- Available Limit
- Average Days Past Due

### 6. Interactive Filtering
- Date range selection
- Quarter selection (Q1, Q2, Q3, Q4)
- Scenario selection:
  - Normal
  - MTD
  - QTD
  - Rolling 3 Months (R3M)

### 7. Detailed Reporting
- Facility Detail report
- Client Summary report
- Smart Insights for important financial trends and observations

## Dataset Description

The project uses the `Meridian_Corporate_Bank_2025.xlsx` workbook.

It contains four tables:

| Table | Description |
|---|---|
| Fact_Banking_Monthly | Monthly banking transactions, balances, income, expenses and risk information |
| Dim_Client | Client details, industry and client segment |
| Dim_Product | Product name and product category |
| Dim_Branch | Branch details, city and region |

The main fact table includes fields such as:
- FacilityID
- ClientKey
- ProductKey
- BranchKey
- OpeningPrincipal
- DisbursementAmount
- PrincipalRepayment
- ClosingPrincipal
- InterestIncome
- InterestExpense
- FeeIncome
- OperatingExpense
- ProvisionExpense
- TaxExpense
- OverduePrincipal
- DaysPastDue
- RiskGrade

## Key Financial Metrics

| Metric | Calculation / Meaning |
|---|---|
| Loan Book | Outstanding principal at the latest available snapshot |
| Net Interest Income | Interest Income − Interest Expense |
| Net Interest Margin | NII / Average Earning Assets, annualized |
| Cost of Funds | Interest Expense / Average Funding Balance, annualized |
| Yield on Advances | Interest Income / Average Loan Balance, annualized |
| Operating Income | NII + Fee Income |
| Net Profit | NII + Fee Income − Operating Expense − Provision Expense − Tax Expense |
| Net Profit Margin | Net Profit / Operating Income |
| Available Limit | Facility Limit − Current Loan Book |

Percentage-based metrics are recalculated for the selected reporting period rather than added across months.

## Key Business Insights

The dashboard highlights the following observations from the 2025 dataset:

1. **Portfolio Growth:** The Loan Book closed at ₹20.74B in December, increasing by 7.6% compared with January.

2. **Interest Income:** December recorded the highest Interest Income at ₹174.23M, approximately 20.9% higher than February.

3. **Profitability:** September was the only loss-making month, with Net Profit declining to -₹7.46M, mainly associated with a ₹76.79M Provision Expense spike.

4. **Margin Pressure:** June experienced the highest margin pressure, with NIM falling to approximately 4.15% while Cost of Funds reached around 6.01%.

5. **Credit Risk:** Overdue Principal peaked in October at approximately ₹252.90M.

6. **Portfolio Quality:** Around 82% of the Loan Book was performing at year-end, while High-Risk Exposure represented approximately 18% of total loans.

## Reporting Logic

An important part of this project is distinguishing between financial flows and balance snapshots.

- **Flows:** Income, expenses and profit are aggregated across the selected reporting period.
- **Snapshots:** Loan Book, exposure and other balance-related measures use the latest available snapshot.
- **Ratios:** Measures such as NIM and Cost of Funds are recalculated using the selected period's underlying values.

The reporting logic also includes a latest-available-snapshot approach for balance and status measures when the selected reporting date does not have an exact snapshot.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel
- Data Modeling
- Financial KPI Analysis
- Interactive Data Visualization

## Repository Structure

```text
Meridian-Corporate-Bank-PowerBI-Dashboard/
│
├── Dashboard/
│   └── financeDashboard.pbix
│
├── Dataset/
│   └── Meridian_Corporate_Bank_2025.xlsx
│
├── Documentation/
│   ├── Meridian_Corporate_Bank_Simple.pptx
│   └── Smart Insights.txt
│
├── Screenshots/
│   └── Dashboard.png
│
└── README.md
```

## How to Use the Project

1. Clone or download this repository.
2. Open the `financeDashboard.pbix` file using Microsoft Power BI Desktop.
3. If prompted, update the Excel data source path to the downloaded `Meridian_Corporate_Bank_2025.xlsx` file.
4. Refresh the data if required.
5. Explore the dashboard using the date, quarter and scenario filters.
6. Refer to the Documentation folder for financial terminology and calculation explanations.

## Project Outcome

This project demonstrates the practical application of Power BI in corporate banking analytics, including financial performance monitoring, profitability analysis, risk exposure assessment, interactive reporting, and business insight generation.

It provides experience in transforming financial data into meaningful visualizations that support management reporting and data-driven decision-making.

---

**Project Category:** Data Analytics / Business Intelligence  
**Domain:** Banking & Financial Services  
**Tool:** Microsoft Power BI  
**Year:** 2026
