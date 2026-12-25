# HR Analytics Dashboard \| Power BI

## Project Overview

This project is an interactive HR Analytics dashboard built in
**Microsoft Power BI**. It explores employee information and attrition
patterns to make HR data easier to understand.

The dashboard brings key HR metrics and visual analysis into one place,
including employee count, attrition rate, age groups, education
background, salary slabs, gender and job roles. Department buttons at
the top help users explore different parts of the organization.

## Dashboard Preview

Add your Power BI dashboard screenshot to this repository and name it
`HR_Analytics_Dashboard.png`. Then the preview below will appear on
GitHub.![HR Analytics Dashboard](HR_Analytics_Dashboard.png)
![HR Analytics Dashboard](HR_Analytics_Dashboard.png)

## Key Dashboard Metrics

The following values are visible in the dashboard screenshot shared for
this project:

  Metric                       Displayed value
  -------------------------- -----------------
  Employee Count                           920
  Attrition Count                          127
  Attrition Rate                         13.8%
  Average Age                            37.03
  Average Monthly Income                 6.31K
  Average Years at Company                6.91

*Note: These are the values shown in the supplied dashboard view. They
may change when department selections or other report filters are
changed.*

## Key Insights

-   **Age group:** The 26--35 age group has the highest attrition count
    in the displayed age chart, with 64 employees.
-   **Salary slab:** The `Upto 5k` salary slab accounts for the largest
    displayed attrition count (105).
-   **Education field:** Life Sciences represents the largest share in
    the education-wise attrition chart (about 46%), followed by Medical
    (33%).
-   **Gender:** The displayed gender chart shows 84 male and 36 female
    attrition cases.
-   **Job role:** Laboratory Technicians (60) and Research
    Scientists (44) have the highest displayed attrition counts among
    the job roles shown.

These patterns can help HR teams decide where to investigate further.
They show associations in this dataset and do not, by themselves,
explain why an employee leaves.

## Tools and Skills

-   Microsoft Power BI
-   Power Query (data preparation, if used in the report)
-   Data visualization
-   HR analytics
-   Employee attrition analysis
-   KPI reporting and interactive filtering

## Dashboard Features

-   KPI cards for employee count, attrition count, attrition rate and
    average employee metrics
-   Attrition analysis by gender
-   Attrition analysis by education field
-   Attrition analysis by age group
-   Attrition analysis by salary slab
-   Attrition analysis by years at company
-   Attrition analysis by job role
-   Department-based navigation/filtering

## Repository Files

Suggested repository structure:

``` text
HR-Analytics-PowerBI/
│
├── HR_Analytics_Dashboard.png
├── HR_Analytics.csv
├── HR_Analytics.pbix
└── README.md
```

-   `HR_Analytics_Dashboard.png` --- screenshot of the dashboard.
-   `HR_Analytics.csv` --- source dataset used for analysis.
-   `HR_Analytics.pbix` --- Power BI report file. Add this file before
    uploading if you have saved the report.
-   `README.md` --- project documentation.

## Dataset Note

The CSV file supplied with this project contains **1,480 rows** and **38
columns**, with **1,470 distinct EmpID values**. The dashboard
screenshot displays 920 employees. The CSV totals and the screenshot
KPIs therefore should not be presented as if they are the same
unfiltered total. Check the report's filters and data preparation steps
if you want to reconcile these figures before publishing.

## What I Learned

While working on this project, I practised presenting HR data through
KPI cards and charts, comparing attrition across employee groups, and
arranging multiple visuals into a single dashboard. The project helped
me understand how Power BI can turn employee data into information that
is easier to explore.

## How to View

1.  Download or clone this repository.
2.  Open `HR_Analytics.pbix` using Microsoft Power BI Desktop.
3.  If Power BI asks for the data source, point it to
    `HR_Analytics.csv`.
4.  Use the department selections and report filters to explore the
    dashboard.

------------------------------------------------------------------------

**Project:** HR Analytics Dashboard\
**Tool:** Microsoft Power BI\
**Author:** Pankaj Kumar Vishwakarma
