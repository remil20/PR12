# Job Salary Prediction Dataset - DAT Practical

This repository summary is generated from **P12.ipynb**.

## Project Objective
Perform a basic exploratory data analysis (EDA) on a job salary dataset and summarize:
- dataset structure
- missing values
- categorical distributions
- simple concatenation / merge demo
- numeric correlation analysis
- visual output for reporting / dashboarding

## Notebook Workflow
The practical performs these steps:
1. Loads `job_salary_prediction_dataset.csv`
2. Prints head, data types, and summary statistics
3. Checks missing values and unique categorical values
4. Demonstrates vertical concatenation and conditional merge
5. Creates missing-value visuals using `missingno`
6. Creates categorical distribution outputs
7. Builds a numeric correlation matrix and heatmap

## Dataset Snapshot
- **Rows:** 244,732
- **Columns:** 10
- **Columns used in notebook:**
  - `job_title`
  - `experience_years`
  - `education_level`
  - `skills_count`
  - `industry`
  - `company_size`
  - `location`
  - `remote_work`
  - `certifications`
  - `salary`

## Key Findings
- Missing values are almost zero in the saved notebook output.
- `remote_work`, `certifications`, and `salary` show about **0.000409%** missing each.
- Average salary is about **$145,718**.
- Median salary is about **$143,435**.
- `experience_years` shows the strongest positive relationship with salary (**0.4377**).
- Category distributions are close to uniform across job titles, education levels, industries, company sizes, and locations.
- One location value appears to be a typo / truncated category: **`Netherla`**.

## Important Note
The raw CSV file was **not present in the current workspace** when these deliverables were created.  
So the generated README, Excel, output PNG, and Power BI preview were built from the **saved outputs already embedded in `P12.ipynb`**.

## Generated Files
- `job_salary_practical_analysis.xlsx` - structured Excel summary
- `job_salary_practical_output.png` - EDA summary output image
- `power_bi_job_salary_dashboard_preview.png` - Power BI style dashboard preview
- `power_bi_job_salary_guide.md` - steps to rebuild the dashboard in Power BI

## How to Run the Notebook
```bash
pip install pandas matplotlib seaborn missingno
jupyter notebook
```

Then open `P12.ipynb` and make sure `job_salary_prediction_dataset.csv` is in the same folder.

## Suggested Improvements
- Add data cleaning for the `Netherla` location value
- Add salary by industry and salary by education visuals
- Add outlier analysis for salary
- Add Power BI slicers and drill-through pages
- Add predictive modeling after EDA
