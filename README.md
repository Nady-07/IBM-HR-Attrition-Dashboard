# HR Employee Attrition Dashboard

![Power BI](https://img.shields.io/badge/POWER_BI-4_PAGES-0B0B0B?style=flat-square&labelColor=1D1D1D)
![DAX](https://img.shields.io/badge/DAX-51_MEASURES-1D1D1D?style=flat-square&labelColor=0B0B0B)
![Domain](https://img.shields.io/badge/DOMAIN-HR_ATTRITION-3D3D3D?style=flat-square&labelColor=1D1D1D)
![License](https://img.shields.io/badge/LICENSE-MIT-3D3D3D?style=flat-square&labelColor=1D1D1D)

[Live Portfolio ↗](https://nady-07.github.io/portfolio/#portfolio) · [Download .PBIX File](./IBM_HR_Project.pbix) · [LinkedIn](https://www.linkedin.com/in/mohamed-alnady-52b87123b)

A 4-page Power BI report that shows **who leaves a company, why, and what HR can do about it**. It analyzes 1,470 employee records across demographics, career stage, compensation and satisfaction, using a star-schema model and 51 DAX measures.

> **Disclaimer:** This is a portfolio project built on a sample HR dataset. It does not use real company data and is not affiliated with IBM.

![Overview page](images/01-overview.png)

## Contents

- [Project goal](#project-goal)
- [Dashboard pages](#dashboard-pages)
- [Headline KPIs](#headline-kpis)
- [Key findings](#key-findings)
- [Recommendations](#recommendations)
- [Data model](#data-model)
- [Getting started](#getting-started)
- [Repository structure](#repository-structure)

## Project goal

Employee turnover is expensive: lost skills, hiring and onboarding costs, and lower team morale. This dashboard answers four questions for HR and business leaders:

1. **How big** is the attrition problem?
2. **Who** is most likely to leave?
3. **Which factors** (overtime, travel, pay, satisfaction, tenure) are linked to leaving?
4. **What does our workforce look like**, and where is the risk concentrated?

Each chart is titled as a business question with a one-line answer beneath it.

## Dashboard pages

| # | Page | Questions it answers |
|---|------|----------------------|
| 1 | **Overview** | How much of the workforce have we lost? Which age group, marital status, job roles and departments have the highest attrition? |
| 2 | **Attrition Deep Dive** | Which educational backgrounds, career stages, travel frequency, genders and age groups drive turnover? Does overtime or loyalty change the risk? |
| 3 | **WorkForce Profile** | What does the workforce look like by age, marital status, job level and commute distance? Which departments rely most on overtime? Do senior employees stay longer? |
| 4 | **Compensation & Satisfaction** | Are lower-paid employees leaving more? Do raises, stock options and satisfaction scores affect attrition? How much more do active employees earn than leavers? |

Every page has a filter panel and page navigation.

| Attrition Deep Dive | WorkForce Profile |
|---|---|
| ![Attrition Deep Dive](images/02-attrition-deep-dive.png) | ![WorkForce Profile](images/03-workforce-profile.png) |

**Compensation & Satisfaction**

![Compensation and Satisfaction](images/04-compensation-satisfaction.png)

## Headline KPIs

| Page | KPIs |
|---|---|
| **Overview** | Total employees **1,470** · Active **1,233** · Attrition count **237** · Attrition rate **16.1%** · Retention rate **83.9%** · Flight risk **1.7%** |
| **Attrition Deep Dive** | Overtime attrition rate **30.5%** · Overtime risk premium **20.1%** · Early attrition rate **19.9%** · Frequent-traveler attrition **24.9%** · Satisfaction gap **-1.37%** · Income gap (active vs attrited) **$2,046** |
| **WorkForce Profile** | Average age **37** · Average tenure **7.0 years** · Average total working years **11.3** · High performers **84.6%** · Promotion overdue **12.9%** |
| **Compensation & Satisfaction** | Average monthly income **$6,503** (active $6,833, attrited $4,787) · Average salary hike **15.21%** · No stock options **42.9%** |

## Key findings

| Area | What the data shows |
|---|---|
| **Overall** | **16.1% attrition**: 237 of 1,470 employees have left. |
| **Age** | Employees under 25 leave at nearly 40%. Both genders leave most under age 25. |
| **Role and department** | Sales has the highest department attrition rate at 20.63%. Sales Representative is the highest-risk job role. |
| **Education** | HR and Technical Degree holders have the highest turnover. |
| **Career stage** | Leaving peaks at 1 year of service (38 leavers). Attrition is 19.89% for 0–2 years of service against 12.16% for 20+ years. The early attrition rate is 19.9%. |
| **Travel and overtime** | Frequent travelers leave at **24.91%** against 14.96% for rare travelers and 8.00% for non-travelers. Employees who work overtime leave at **30.5%**, and over 53% of leavers worked overtime. |
| **Pay** | Employees earning under $5K a month leave at over 20%. Active employees earn about $2,046 more per month than leavers. |
| **Raises and stock options** | Attrition stays flat across salary-hike bands, but employees with no stock options leave at 24%. |
| **Satisfaction** | Low satisfaction predicts leaving only slightly. Even satisfied employees leave at 14%. All departments score low on engagement. |
| **Workforce profile** | Over 70% of employees are aged 25 to 44. Most are at Entry or Junior level. Senior employees average 13.9 years of tenure against 3.9 for Entry level. |

## Recommendations

Based on the findings above:

1. **Focus on early tenure.** Strengthen onboarding and early-career support, especially for employees under 25, who leave at nearly 40%.
2. **Review overtime and travel load.** Frequent travelers (24.91%) and overtime workers (30.5%) leave far more often.
3. **Revisit pay for lower-paid roles.** Employees earning under $5K a month leave at over 20%.
4. **Use stock options as a retention tool.** Employees with none leave at 24%, while raise size alone made no visible difference.
5. **Prioritize Sales.** It has the highest department attrition rate, and Sales Representative is the riskiest role.
6. **Look beyond satisfaction scores.** They are a weak predictor on their own, so combine them with tenure, overtime and pay.

## Data model

A **star schema** with one fact table, five dimensions and a dedicated measures table:

| Table | Role |
|---|---|
| `Fact_Employee` | One row per employee: attrition, overtime, income, salary hike, performance, stock options and training |
| `Dim_Employee` | Age, age band, gender, marital status and commute distance |
| `Dim_Job` | Job level, years at company, in role and since promotion, and tenure group |
| `Dim_Department` | Departments and job roles |
| `Dim_Education` | Education level and field of study |
| `Dim_Travel` | Business-travel frequency |
| `Dim_Satisfaction` | Job, environment and relationship satisfaction and work-life balance |
| `_Measures` | 51 DAX measures |

**Example measures:** Attrition Rate, Retention Rate, Overtime Attrition Rate, Income Gap (Active vs Attrited), Flight Risk %, Burnout Risk Count, Stagnation Risk Count, Risk Score (0-100), Early Attrition Rate, Attrition Rate by Income Band.

**Built with:** Power BI Desktop and DAX, with a custom theme, filter panel, page navigation and bookmarks.

## Getting started

1. Clone or download this repository.
2. Open `IBM_HR_Project.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free for Windows).
3. Use the filter button on each page to slice the data, and the navigator to move between pages.

## Repository structure

```
IBM-HR-Attrition-Dashboard/
├── IBM_HR_Project.pbix   # Power BI report
├── images/               # Dashboard screenshots
├── LICENSE
└── README.md
```

---

## License

Licensed under the [MIT License](./LICENSE).

---

**Mohamed Al Nady** — *Data & Business Intelligence Analyst*  
[Live Portfolio ↗](https://nady-07.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/mohamed-alnady-52b87123b) · [Email](mailto:mohamednady0@outlook.com) · [GitHub](https://github.com/Nady-07)
