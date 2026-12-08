# Hospital Patient Visits & Wait Times Dashboard

In this Excel project, I analyzed 53,346 hospital visits to see which departments get the most patients, when the Emergency Room gets busiest, and how long people stay.

Workbook: `Hospital_Patient_Visits.xlsx`

## Headline numbers

- Total visits: 53,346
- Overnight stays (Inpatient): 1,838
- Emergency visits: 2,090
- Usual Inpatient stay: 24.4 hours (median)

## Dashboard screenshots

### All departments
![Default Dashboard View](images/dashboard_preview.png)

### Emergency selected in slicer
![Emergency Filtered Dashboard View](images/dashboard_emergency_filtered.png)

## How it works

- There is a department slicer at the top. Clicking a department updates the 4 summary KPI cards (visits, share of visits, median stay, and raw average stay). The two charts below show hospital-wide Emergency hourly peaks and all-department visit totals.
- The left chart shows Emergency visits for every hour of the day, with orange bars for the two biggest peaks at 1 PM (214 visits) and 11 PM (188 visits).
- The right chart compares total visits across all 6 departments.
- The bottom table lists 5 operational findings calculated directly from `Summary_Tables`.

## Main things I found

- **Emergency evening rush:** 33% of Emergency visits (690 out of 2,090) happen between 5 PM and 11 PM, with single-hour spikes at 1 PM (214) and 11 PM (188). Aligning evening nurse shifts helps handle this rush.
- **Wellness & Ambulatory visits:** Together they drive 71.3% of all visits (`19,106` Wellness with a 15-minute median, `18,936` Ambulatory with a 45-minute median). Telehealth options for routine visits can free up clinic rooms.
- **Data outlier catch (Mean vs. Median):** For `Outpatient` visits, the raw average stay was ~125 days (2,993.5 hours) because historic `Encounter for check up` records remained unclosed for decades. Showing the median (15 minutes) alongside the raw average reveals the true typical visit length.
- Note: Diagnosis-level breakdowns (like Appendicitis and Breast Cancer stays) are covered separately in my SQL project, which includes the diagnosis and procedure tables.

## Summary sheet

![Summary Sheet Preview](images/summary_tables_preview.png)

`Summary_Tables` holds the hourly ER table (`COUNTIFS`), the department summary table (`COUNTIF`, `% Share`, `MEDIAN(IF(...))`), and one PivotTable (`PT_Department_Operations`) connected to the slicer.

## How I prepared the data

1. Imported `../Raw_Data/encounters.csv` using Excel (`Data -> From Text/CSV`).
2. Standardized `ENCOUNTERCLASS` into clean department names (`Ambulatory`, `Emergency`, `Inpatient`, `Outpatient`, `Urgent Care`, `Wellness`) matching the RCM workbook.
3. Extracted `Arrival_Hour` (`0` to `23`) from `START` and calculated `Stay_Hours` from `STOP - START`.
4. Kept only the 4 columns needed (`Visit_ID`, `Department`, `Arrival_Hour`, `Stay_Hours`) inside `Clean_Data` so the workbook and PivotTable work on any computer without broken file paths.

## Tabs

- `Dashboard`: Slicer, summary boxes, charts, and top 5 list.
- `Summary_Tables`: Summary tables, median/share formulas, and PivotTable (`A:H`).
- `Clean_Data`: 53,346 rows with only the 4 columns needed (`Visit_ID`, `Department`, `Arrival_Hour`, `Stay_Hours`).
