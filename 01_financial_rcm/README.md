# Hospital Bills & Payments Dashboard

In this Excel project, I looked at $6.87M in hospital bills across 53,346 visits to see how much money was actually paid and where bills are getting stuck.

Workbook: `Hospital_Bills_and_Payments.xlsx`

## Quick numbers

- Total billed: $6,868,313
- Total paid: $3,307,392 (48.2%)
- Unpaid bills: $3,560,921 (51.8%)

I kept the dashboard simple so anyone can see how much money is unpaid and which insurance companies or departments need follow-up first.

## Dashboard screenshot

![Hospital Bills Dashboard](images/dashboard_preview.png)

## What is on the sheet

- A dropdown filter at the top right (`ALL DEPARTMENTS` or pick any single department) to update the 4 top KPI boxes.
- 4 summary boxes for Total Billed, Total Money Collected, Unpaid Bills, and Paid % (compared to a 70% goal).
- A bar chart comparing billed vs paid amounts for each department.
- A chart showing the paid % for all 10 insurance companies.
- A summary table of key unpaid balances and billing anomalies (`Ambulatory`, `Uninsured (Self-Pay)`, `Outpatient`, `Blue Cross Blue Shield`, and `Urgent Care`).

## What I noticed in the data

- **Ambulatory ($1.38M unpaid, 43.6% paid)** and **Outpatient ($897K unpaid, 22.9% paid)** have the largest departmental unpaid balances.
- **Uninsured (Self-Pay)** visits have **$1.31M** in unpaid bills across 10,175 visits. Offering payment plans could help recover part of this balance.
- **Blue Cross Blue Shield** paid **51.2%** of their bills (lowest among major commercial payers) and left **$415,073** unpaid across 6,604 visits.
- **Urgent Care** is a 0% billing anomaly: all 2,373 visits ($306,497 billed) show **$0** paid. Collecting flat-fee co-pays at check-in or auditing billing setup is needed.

## Summary sheet

![Summary Sheet Preview](images/summary_tables_preview.png)

In `Summary_Tables`, I used `COUNTIF` and `SUMIF` to group all 53,346 rows by insurance company and by department. Both tables add up to the exact same total ($6,868,312.95).

## How I prepared the data

1. Imported `../Raw_Data/encounters.csv` and `../Raw_Data/payers.csv` using Excel (`Data -> From Text/CSV`).
2. Matched each visit's `PAYER` ID to the insurance company name from `payers.csv` (and labeled blank/uninsured rows as `Uninsured (Self-Pay)`).
3. Kept only the 4 columns needed (`Department`, `Company_Name`, `Total_Billed`, `Total_Paid`) and stored them inside `Clean_Data` so the file opens cleanly on any computer without local path errors.

## Tabs

- `Dashboard`: Charts, summary boxes, dropdown filter, and top 5 list.
- `Summary_Tables`: Calculation tables using `COUNTIF` and `SUMIF`.
- `Clean_Data`: 53,346 rows with just the 4 columns used in the tables (`Department`, `Company_Name`, `Total_Billed`, `Total_Paid`).
