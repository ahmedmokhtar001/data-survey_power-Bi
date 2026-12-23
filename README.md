# data-survey_power-Bi
An interactive Power BI dashboard analyzing survey responses from 628 data professionals, highlighting geographic distribution, age demographics, average salaries by role, and satisfaction with salary and work-life balance
# Data Professional Survey Breakdown — Power BI Dashboard

An interactive Power BI dashboard analyzing survey responses from 628 data professionals, covering geographic distribution, perceived difficulty entering the data field, income distribution, yearly salaries by role, and satisfaction indicators for compensation and work-life balance[cite: 2].

## Dashboard Preview

![Data Professional Survey Breakdown](images/dashboard-overview.png)

## Key Metrics & Highlights
- **Total Respondents:** 628 voters
- **Average Age:** 29.87 years
- **Geographic Distribution:** United States (261), Other (224), India (73), United Kingdom (40), Canada (32)
- **Yearly Salary Benchmarks (USD):**
  - Data Scientist: 77.36K
  - Data Architect: 50.67K
  - Data Engineer: 50.05K
  - Other: 45.02K
  - Data Analyst: 40.87K
  - Database Developer / Admin: 16.40K
  - Student / Looking for Job: 7.93K
- **Satisfaction Indicators:**
  - *Happy with Salary:* 4.27 (displayed gauge max: 8.54)
  - *Work/Life Balance Satisfaction:* 5.74 (displayed gauge max: 11.48)

## Visual Breakdown
- **Difficulty to Break Into Data:** Donut chart summarizing respondent perceptions (e.g., 269 / 42.7%, 156 / 24.76%, 134 / 21.2%+, 44 / 6.98%) across difficulty categories.
- **Count of Voters in Each Country:** Treemap highlighting respondent concentration across regions.
- **Count of Average Income by Average Income:** Column distribution across income brackets in thousands (20, 53, 75.5, 95.5, 115.5, 137.5, 187.5).
- **Yearly Salary (in USD) by Each Job:** Horizontal bar chart comparing compensation across data roles.
- **KPI Cards & Gauges:** Top-level respondent count, average age, salary satisfaction gauge, and work-life balance satisfaction gauge[cite: 2].

## Repository Structure

```text
├── dashboard.pbix              # Power BI report file
├── images/
│   └── dashboard-overview.png  # Dashboard screenshot
└── README.md
