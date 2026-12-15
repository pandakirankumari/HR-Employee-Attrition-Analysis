# HR Employee Attrition Analysis
An end-to-end data analysis project that finds **who leaves a company, and why**, using Python, Excel and an interactive dashboard.

## Problem statement

Employee attrition is costly: the company loses skills and pays to hire and train replacements. This project answers four business questions:

1. What is the overall attrition rate?
2. Which departments and job roles lose the most people?
3. Do overtime, pay, age, tenure, travel or satisfaction affect attrition?
4. What should HR do to reduce attrition?

**Attrition rate = employees who left ÷ total employees × 100**

## Dataset

**IBM HR Analytics Employee Attrition & Performance** (Kaggle). It is a fictional dataset created by IBM data scientists.

- 1,470 employees, 35 columns
- Key columns: `Attrition`, `Age`, `Department`, `JobRole`, `MonthlyIncome`, `OverTime`, `BusinessTravel`, `JobSatisfaction`, `WorkLifeBalance`, `YearsAtCompany`

## Tools
| Tool | Used for |
|------|----------|
| Python (Pandas, Matplotlib, Seaborn) | Cleaning, feature engineering, analysis |
| Google Colab | Running the notebook |
| Excel | Dashboard with summary tables and charts |
| Interactive HTML dashboard | Filterable dashboard with KPIs and charts |
| Power BI | Dashboard with KPI cards, charts and filters (slicers) |

## Project steps
1. **Load and inspect** the data (1,470 rows, 35 columns)
2. **Clean**: no missing values or duplicates; dropped 3 constant columns (`EmployeeCount`, `Over18`, `StandardHours`)
3. **Feature engineering**: `AttritionFlag`, `AgeGroup`, `IncomeBand`, `TenureBand`
4. **Exploratory analysis**: attrition rates by category, group sizes, numeric comparison, satisfaction scores and correlations
5. **Dashboards**: Excel and interactive dashboard

## Key findings

**Overall attrition is 16.1% (237 of 1,470 employees).**

| Finding | Attrition rate | Share of staff | Share of leavers |
|---------|----------------|----------------|------------------|
| Works overtime (vs 10.4% without) | 30.5% | 28% | 54% |
| Lowest income band (vs 10.3% for highest) | 29.3% | 25% | 46% |
| First 2 years at company (vs 8.1% for 10+ years) | 29.8% | 23% | 43% |
| Age 18-25 (vs 9.2% for ages 36-45) | 35.8% | 8% | 19% |
| Single employees (vs 12.5% married) | 25.5% | 32% | 51% |
| Frequent business travel (vs 8.0% non-travel) | 24.9% | 19% | 29% |

Other results:
- **Sales** has the highest department attrition (20.6%); R&D is the lowest (13.8%).
- **Sales Representatives** have the highest job-role attrition (39.8%). Laboratory Technicians lose the most people in number (about 62).
- Overtime adds roughly **20 percentage points** of attrition at every work-life balance level.
- Frequent travelers who also work overtime leave at **41.9%**.
- Employees who left earned about **30% less** on average (4,787 vs 6,833 per month) and were about 4 years younger.
- Seniority-related columns (`TotalWorkingYears`, `JobLevel`, `MonthlyIncome`, `Age`) have the strongest links to lower attrition, but all correlations are small (about -0.17 at most).

**Highest-risk profile:** a young employee in their first two years, in the lowest pay band, working overtime and traveling frequently, especially in Sales Representative and Laboratory Technician roles.

## Recommendations
1. **Control overtime**, especially for frequent travelers, Sales Representatives and Laboratory Technicians.
2. **Review pay in the lowest income band**, where raises are most likely to reduce attrition.
3. **Improve the first two years** with onboarding, 90-day check-ins, mentoring and clear growth paths.
4. **Create career progression for 26-35 year olds**, the largest group of leavers (116 people).
5. **Review the travel load** for frequent-travel roles (rotate duties, offer comp-off days).
6. **Use satisfaction surveys** to flag employees who score 1 and follow up, especially on work-life balance.

## Dashboards
**Power BI:** `HR_Attrition_Dashboard.pbix` (open with Power BI Desktop)
**Excel:** `HR_Attrition_Dashboard.xlsx`
**Interactive dashboard:** download `HR_attrition_dashboard.html` and open it in any browser. It has filters for department, job role, overtime, gender and marital status.

![Dashboard preview 1](Screenshot%201.png)

![Dashboard preview 2](Screenshot%202.png)

## Limitations

- The analysis shows what is **associated with** attrition, not what **causes** it. Many factors overlap (age, income, tenure and job level).
- Some groups are small, so their percentages are tentative. For example, HR has 63 employees, and low work-life balance with overtime has only 22 people.
- The dataset is fictional, so results may not match real companies.

## Repository structure
```
HR-Employee-Attrition-Analysis/
├── README.md
├── HR_Attrition_Analysis.ipynb      # Python analysis
├── HR-Employee-Attrition.csv        # Original dataset
├── HR_cleaned.xlsx                  # Cleaned data
├── HR_Attrition_Dashboard.xlsx      # Excel dashboard
├── HR_Attrition_Dashboard.pbix      # Power BI dashboard
├── HR_attrition_dashboard.html      # Interactive dashboard
├── Screenshot 1.png                 # Dashboard screenshot
└── Screenshot 2.png                 # Dashboard screenshot
```
## How to run
1. Open `HR_Attrition_Analysis.ipynb` in Google Colab or Jupyter Notebook.
2. Upload `HR-Employee-Attrition.csv` to the same folder.
3. Run all cells from top to bottom.

## Author

**Kiran Kumari Panda**
[LinkedIn](https://www.linkedin.com/in/kiran-kumari-panda-790866398) | [GitHub](https://github.com/pandakirankumari)
