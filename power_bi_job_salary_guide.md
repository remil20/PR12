# Power BI Dashboard Guide - Job Salary Prediction Dataset

## 1) Import
Open Power BI Desktop and import:
- `job_salary_prediction_dataset.csv`

## 2) Recommended Data Types
- `job_title` -> Text
- `experience_years` -> Whole number
- `education_level` -> Text
- `skills_count` -> Whole number
- `industry` -> Text
- `company_size` -> Text
- `location` -> Text
- `remote_work` -> Text
- `certifications` -> Whole number
- `salary` -> Decimal / Whole number

## 3) Suggested DAX Measures
```DAX
Total Rows = COUNTROWS(Jobs)

Average Salary = AVERAGE(Jobs[salary])

Median Salary = MEDIAN(Jobs[salary])

Average Experience = AVERAGE(Jobs[experience_years])

Average Skills = AVERAGE(Jobs[skills_count])

Missing Salary Rows =
CALCULATE(
    COUNTROWS(Jobs),
    ISBLANK(Jobs[salary])
)

Missing Remote Work Rows =
CALCULATE(
    COUNTROWS(Jobs),
    ISBLANK(Jobs[remote_work])
)
```

## 4) Recommended Visual Layout
### Top Row
- Card: Total Rows
- Card: Average Salary
- Card: Median Salary
- Card: Average Experience

### Middle Row
- Bar chart: Job Title Distribution
- Donut chart: Education Level
- Column chart: Remote Work Distribution

### Bottom Row
- Bar chart: Top Locations
- Matrix / heatmap style view: Salary driver correlations
- Text box: Key findings / notes

## 5) Suggested Slicers
- job_title
- education_level
- industry
- company_size
- location
- remote_work

## 6) Insight to Highlight
The notebook output indicates:
- **experience_years** has the strongest salary correlation (**0.4377**)
- missing values are negligible
- category shares are broadly balanced

## 7) Modeling Tip
If you want a fully interactive Power BI report:
- use the original CSV as the main model table
- optionally create separate lookup tables for job title, industry, education level, and location
- add drill-through pages for salary by job title and salary by industry

## 8) Limitation
This preview was prepared from notebook-captured outputs because the original CSV was not available in the current workspace.
