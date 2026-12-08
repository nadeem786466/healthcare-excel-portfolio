# Hospital Excel Projects

I made two Excel dashboards using a sample hospital dataset with 53,346 patient visits across 6 departments. I wanted to practice Excel on real-looking data and answer two simple questions:

1. Why did the hospital only collect less than half of the total bill amount?
2. When is the Emergency Room busiest, and which patients stay in beds the longest?

## What is inside

- `01_financial_rcm/` - `Hospital_Bills_and_Payments.xlsx`: Checks total bills, payments, and unpaid money by department and insurance company.
- `02_patient_operations/` - `Hospital_Patient_Visits.xlsx`: Checks visit counts by department, busy ER hours, and how long patients stay.
- `Raw_Data/` - The original CSV files I started with.

## Main things I found

### Hospital Bills (`01_financial_rcm`)
- Total billed was $6.87M, and the hospital only got $3.31M (48.2%). $3.56M is still unpaid.
- **Ambulatory** leaves **$1.38M** unpaid (43.6% paid), and **Outpatient** has the lowest insured coverage at **22.9%** (**$897K** unpaid).
- **Uninsured (Self-Pay)** visits have **$1.31M** in unpaid bills across 10,175 visits (`$0` paid).
- **Blue Cross Blue Shield** left **$415,073** unpaid (51.2% paid).
- **Urgent Care** billed **$306,497** across 2,373 visits, with `$0` recorded as paid (0.0%). Collecting flat-fee co-pays at check-in or auditing billing setup is needed.

### Patient Visits (`02_patient_operations`)
- **33%** of **Emergency** visits (690 of 2,090) happen in the evening from 5 PM to 11 PM. The two busiest single hours are **1 PM** (214 visits) and **11 PM** (188 visits).
- **Wellness** (19,106) and **Ambulatory** (18,936) together make up **71.3%** of all hospital visits (with median stay times of 15 minutes and 45 minutes respectively).
- While checking **Outpatient** stay times, the raw average showed ~125 days (**2,993.5 hours**) because historic `Encounter for check up` records stayed unclosed for decades. Using the median (**15 minutes**) shows the normal visit time without those unclosed outliers.

## How I loaded and set up the files

I started from the raw CSV files in `Raw_Data/` (`encounters.csv` and `payers.csv`), imported them into Excel (`Data -> From Text/CSV`), removed the extra columns I did not need, and saved the cleaned 4-column tables inside each workbook (`Clean_Data`) so anyone can open the files without broken local path errors.

Both workbooks standardize on the 6 dataset department names (`Wellness`, `Ambulatory`, `Outpatient`, `Urgent Care`, `Emergency`, `Inpatient`) and use 3 simple tabs:
- `Dashboard`: Charts, summary cards, KPI filter (`dropdown` / `slicer`), and a key findings table.
- `Summary_Tables`: Calculation tables (and a PivotTable in `Hospital_Patient_Visits.xlsx`) that feed the dashboard.
- `Clean_Data`: Only the 4 columns needed for the report (53,346 rows).

Excel formulas and features used across the two workbooks: `VLOOKUP`, `SUMIF`, `COUNTIF`, `COUNTIFS`, `MEDIAN(IF(...))`, `INDEX/MATCH`, `GETPIVOTDATA`, PivotTable, Slicer, Dropdown filter, and Charts.
