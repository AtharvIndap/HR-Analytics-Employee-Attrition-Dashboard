# HR Analytics & Employee Attrition Dashboard (Power BI)

An interactive 1-page Power BI dashboard analyzing workforce demographics, employee retention, and key attrition drivers across a dataset of 1,470 employees.

## Dashboard Preview
![HR Analytics Dashboard]

## Tools & Technologies
- **Microsoft Power BI Desktop** (Data Visualization & Dashboard Design)
- **DAX** (Custom KPIs & Calculated Measures)
- **Power Query** (Data Cleaning & Transformation)
- **Dataset:** `HR_Analytics_Cleaned.csv` (1,470 rows, 32 columns)

## Key Metrics (KPIs)
- **Total Employees:** 1.47K
- **Active Employees:** 1.23K
- **Attrition Count:** 237
- **Attrition Rate:** 16.12%
- **Average Age:** 36.9 years

## Dashboard Highlights & Visuals
- **Attrition Count by Department:** Horizontal bar chart highlighting turnover across Research & Development (133), Sales (92), and Human Resources (12).
- **Attrition Count by Gender:** Donut chart breaking down attrition by Male (63.29%) and Female (36.71%).
- **Attrition Count by Age Group:** Column chart showing the highest attrition in the 25–34 age group (112), followed by 35–44 (51) and Under 25 (38).
- **Interactive Slicers:** 5 dynamic filters (`Department`, `Gender`, `JobRole`, `OverTime`, and `WorkLifeBalance`) for instant cross-filtering across all visuals.

## Key Insights
- **Research & Development** accounts for the highest raw attrition count (133 employees), followed by **Sales** (92).
- Employees aged **25–34** represent the largest share of attrition (112 out of 237 departures).
- **Male** employees account for **63.29%** of total attrition compared to **36.71%** for female employees.

## Files in This Repository
- `HR_Analytics_Dashboard.pbix` — Full interactive Power BI report file
- `HR_Analytics_Cleaned.csv` — Cleaned dataset used for the dashboard
- `HR_Analytics_Dashboard.pdf` — Exported PDF version of the report
- `dashboard.png` — Dashboard preview image
