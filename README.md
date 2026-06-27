# IBM HR Employee Attrition Analysis (Excel)

## Overview
End-to-end HR analytics project on IBM's Employee Attrition dataset (1,470 employees), built entirely in Excel. The workbook covers the full pipeline — raw data, cleaning, feature engineering, pivot table analysis, and an interactive dashboard — to identify the key drivers of employee attrition and flag high-risk employee segments.

## Dashboard Preview

![Dashboard Screenshot](dashboard/dashboard.png)

## Objective
HR leadership wants to understand **why employees leave** and **who is most at risk**, so retention efforts can be targeted instead of company-wide. This project analyzes attrition patterns across department, role, age, tenure, income, satisfaction, and work-life balance to answer that.

## Dataset
- **Source:** IBM HR Analytics Employee Attrition dataset
- **Size:** 1,470 employee records, 28 attributes (demographics, compensation, job role, satisfaction scores, tenure, performance)

## Workbook Structure
| Sheet | Purpose |
|---|---|
| `Raw_data` | Original, unmodified dataset |
| `Cleaned_data` | Cleaned dataset — standardized types, removed inconsistencies |
| `Helper Columns` | Engineered features used for segmentation and analysis |
| `Pivot Tables` | 20 pivot tables breaking down attrition across multiple dimensions |
| `Dashboard` | Interactive dashboard with KPI cards, 14 charts, and slicers for filtering |

## Feature Engineering
Created several derived fields on top of the raw attributes to enable segment-level analysis:
- **Age Group** (18-29 / 30-39 / 40-49 / 50+)
- **Salary Bracket**
- **Experience Bracket** (More / Medium / Less)
- **Distance Bracket**
- **Satisfaction Level**
- **Promotion Category** (Recently Promoted / Moderate / Long Time)
- **Risk Segmentation** — custom logic flagging employees as **High Risk** or **Low Risk** of attrition based on combined satisfaction, tenure, and engagement signals

## Analysis Performed
- Built **20 pivot tables** analyzing attrition by:
  - Department and job role
  - Age group and gender
  - Salary bracket and average income
  - Tenure / years at company
  - Job satisfaction and work-life balance
  - Marital status and education field
  - Promotion recency
  - Custom risk segments
- Built **KPI cards** for headline metrics: total employees, attrition rate, average salary, average tenure
- Built an **interactive dashboard** (14 charts + slicers) so stakeholders can filter by department, role, or risk segment without touching the underlying data

## Key Findings
- **Overall attrition rate: 16.1%** (237 of 1,470 employees)
- **Highest attrition by role:** Laboratory Technician (62), Sales Executive (57), and Research Scientist (47) account for the majority of leavers
- **Highest attrition by department:** Research & Development (133 leavers) and Sales (92 leavers) far outweigh HR (12)
- **Age is a major factor:** employees aged 18-29 account for 91 of 237 leavers (38%) — the single largest age-based risk group
- **Promotion recency matters:** 186 of 237 leavers (78%) were "Recently Promoted" — suggesting attrition risk spikes shortly after a promotion, not from being overlooked for one
- **Risk segmentation validated the model:** of 237 actual leavers, 223 fell into the "Low Risk" bucket by the simple segmentation logic and 14 into "High Risk" — highlighting where the segmentation logic could be refined further with more variables
- **Experience level:** employees with "Less" experience show disproportionately higher attrition (113 of 237) compared to "Medium" (66) and "More" (58) experience groups

## Business Recommendations
1. **Target retention efforts at early-career employees (18-29)** and at Lab Technician / Sales Executive / Research Scientist roles specifically, rather than applying blanket retention policies.
2. **Review the post-promotion experience** — since a majority of leavers were recently promoted, investigate whether role expectations, compensation adjustments, or workload changes after promotion are driving exits.
3. **Refine the risk segmentation model** with additional variables (e.g., overtime, job involvement, manager relationship) to reduce the number of actual leavers falling into the "Low Risk" bucket.

## Tools Used
Microsoft Excel — Pivot Tables, Pivot Charts, Slicers, Helper Columns / Calculated Fields, Conditional Formatting, Dashboard Design

## Files
- `dataset/IBM-HR-Employee-Attrition.csv` — raw and cleaned employee attrition data with pivot tables, charts, and dashboard
- `data/` — Raw Data of Excel workbook
- `dashboard/dashboard.png` — dashboard screenshot for quick preview

## How to Use
1. Open the workbook and start on the `Dashboard` sheet for the high-level view.
2. Use the slicers to filter by Department, Risk Segment, or Age Group.
3. Refer to the `Pivot Tables` sheet for the underlying breakdowns behind each chart.
