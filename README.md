# Financial & Budget Analysis | Microsoft Excel

![Excel](https://img.shields.io/badge/Microsoft-Excel-217346)
![FP&A](https://img.shields.io/badge/Finance-FP%26A-blue)
![Budget Analysis](https://img.shields.io/badge/Budget-Variance%20Analysis-orange)
![PivotTables](https://img.shields.io/badge/Excel-PivotTables-green)
![Financial Reporting](https://img.shields.io/badge/Financial-Reporting-purple)

## Project Overview

This project presents an interactive IT expenditure and financial budget analysis dashboard developed using Microsoft Excel.

The project focuses on financial planning and analysis (FP&A), expenditure monitoring, budget variance analysis, forecast evaluation and management reporting.

Using a source dataset containing 93,729 combined expenditure records, the project transforms detailed financial information into meaningful performance indicators, interactive visualisations and actionable business insights.

The dashboard enables finance teams and business stakeholders to evaluate expenditure against planned budgets, identify favourable and adverse financial variances, monitor spending trends and assess anticipated full-year financial performance.

## Dashboard Preview

![Financial and Budget Analysis Dashboard](Dashboard_Preview.png)

## Executive Summary

| Financial KPI | Result |
|---|---:|
| Year-to-Date Actual Expenditure | 555.73M |
| Year-to-Date Planned Expenditure | 611.31M |
| Year-to-Date Forecast Expenditure | 574.82M |
| Year-to-Date Plan vs Actual Variance | 55.57M |
| Full-Year Planned Expenditure | 900.40M |
| Full-Year Forecast Expenditure | 890.54M |
| Full-Year Plan vs Forecast Variance | 9.86M |
| YTD Underspend Relative to Budget | 9.09% |
| Forecast Full-Year Underspend Relative to Budget | 1.10% |

The analysis indicates that actual expenditure is below the year-to-date budget. However, the full-year forecast suggests that a substantial proportion of this favourable variance may be absorbed by expenditure during the remaining months.

All financial values are presented in the dataset's original monetary units. The reporting currency has not been independently verified.

## Business Problem

Organisations require effective financial reporting mechanisms to monitor expenditure, control operating costs and ensure that financial resources are allocated efficiently.

Without consolidated reporting, finance teams may experience difficulties identifying:

- Overspending against approved budgets.
- Unexpected expenditure fluctuations.
- Differences between planned and forecast expenditure.
- High-cost business functions.
- Regional financial performance variations.
- Emerging financial risks.
- Opportunities for expenditure optimisation.

This project addresses these challenges through an interactive Excel-based financial reporting solution.

## Project Objectives

- Analyse actual, planned and forecast IT expenditure.
- Calculate year-to-date and full-year financial variances.
- Monitor monthly expenditure trends.
- Compare expenditure across cost element groups.
- Identify business areas contributing to financial variances.
- Evaluate geographical expenditure performance.
- Investigate anticipated full-year financial outcomes.
- Develop interactive financial KPIs.
- Create a structured management reporting dashboard.
- Translate financial findings into actionable business recommendations.

## Tools and Technologies

| Tool / Technique | Application |
|---|---|
| Microsoft Excel | Financial analysis and dashboard development |
| PivotTables | Financial aggregation and multidimensional analysis |
| PivotTable Calculated Fields | Financial variance calculations |
| GETPIVOTDATA | Dynamic financial KPI retrieval |
| Excel Tables | Structured financial data storage |
| Excel Charts | Financial performance visualisation |
| Sparklines | Compact expenditure trend analysis |
| Slicers | Interactive dashboard filtering |
| Custom Number Formatting | Financial KPI presentation |
| Financial Planning and Analysis | Budget and forecast evaluation |
| Management Information Reporting | Business performance communication |

## Dataset Overview

The source workbook contains two financial datasets.

| Worksheet | Data Records | Purpose |
|---|---:|---|
| Data | 81,610 | Actual, planned and forecast expenditure |
| Future Data | 12,119 | Additional actual expenditure records for subsequent reporting |
| Total | 93,729 | Combined source records |

The completed dashboard's saved PivotTables use the primary Data worksheet as their source. The additional Future Data worksheet is retained for potential reporting updates.

### Dataset Structure

| Field | Description |
|---|---|
| Date | Monthly financial reporting period |
| Business Area | Organisational business function |
| Region | Geographical reporting region |
| Country | Country associated with expenditure |
| IT Sub Area | Detailed IT functional classification |
| IT Area | Primary IT functional classification |
| Cost element name | Individual expenditure classification |
| Cost Element Group | Higher-level expenditure category |
| Cost Element Sub Group | Detailed expenditure category |
| Actual | Recorded expenditure |
| Forecast | Anticipated expenditure |
| Plan | Budgeted expenditure |

### Financial Dimensions

The dataset supports financial analysis across multiple reporting dimensions:

- Monthly reporting periods.
- Business areas.
- Geographical regions.
- Countries.
- IT functions.
- Cost element groups.
- Cost element subgroups.
- Individual expenditure classifications.

This structure enables both high-level management reporting and more detailed financial investigation.

## Workbook Structure

| Worksheet | Function |
|---|---|
| Dashboard | Interactive financial reporting interface |
| Pivottables | Supporting financial calculations and aggregated reporting tables |
| Data | Primary financial expenditure dataset |
| Future Data | Additional actual expenditure records for subsequent reporting |

The separation of source data, analytical calculations and presentation improves workbook organisation, maintainability and reporting transparency.

## Analytical Methodology

### 1. Data Preparation and Structuring

The financial source data was organised into a structured Excel table.

The dataset separates actual, planned and forecast expenditure into distinct financial fields, allowing expenditure scenarios to be compared across common reporting dimensions.

The structured data supports aggregation by month, business area, country, region and expenditure category.

Blank financial fields are not automatically treated as data errors, as individual records may represent different expenditure scenarios.

Negative expenditure values are retained because they may represent financial adjustments, credits or reversals. Their precise accounting treatment would require confirmation from the original data provider.

### 2. PivotTable Development

Nine PivotTables were developed to support the dashboard's financial reporting requirements.

| PivotTable | Analytical Purpose |
|---|---|
| HeadlineYTD | Year-to-date actual expenditure and budget variance |
| HeadlineFY | Full-year forecast and planned expenditure variance |
| ColumnChart | Monthly actual, forecast and planned expenditure |
| CostElementBar | Expenditure comparison by cost element group |
| CostElementSparkline | Monthly actual expenditure trends by cost category |
| BusAreaBar | Financial variances by business area |
| BusAreaSparkline | Cumulative business area variance trends |
| ITAreaBar | Financial variances by IT function |
| Country | Planned versus actual expenditure variance by country |

These PivotTables provide reusable financial aggregations and support interactive management reporting.

### 3. Financial Variance Calculations

The workbook contains four PivotTable calculated fields.

#### Plan vs Actual Variance

```excel
=Plan-Actual
```

Measures the difference between budgeted and recorded expenditure.

For expenditure analysis:

- Positive variance indicates expenditure below budget.
- Negative variance indicates expenditure above budget.

#### Plan vs Actual Variance Percentage

```excel
=Plan/Actual-1
```

Expresses the financial variance relative to actual expenditure.

#### Plan vs Forecast Variance

```excel
=Plan-Forecast
```

Measures the difference between planned expenditure and forecast expenditure.

#### Plan vs Forecast Variance Percentage

```excel
=Plan/Forecast-1
```

Expresses the financial variance relative to forecast expenditure.

#### Financial Interpretation

The workbook's existing percentage calculations use actual or forecast expenditure as their denominator.

An alternative commonly used in financial reporting is to calculate the variance relative to the original budget:

```excel
=(Plan-Actual)/Plan
```

For full-year forecast analysis:

```excel
=(Plan-Forecast)/Plan
```

These approaches produce different percentage results. The denominator should therefore be clearly defined before communicating financial performance.

The executive summary uses budget-relative percentages, while the original workbook calculations are documented above.

### 4. Dynamic KPI Development

The dashboard uses GETPIVOTDATA formulas to retrieve financial performance indicators directly from supporting PivotTables.

Examples from the completed workbook include:

```excel
=GETPIVOTDATA(" Actual",Pivottables!$A$4)
```

```excel
=GETPIVOTDATA(" Plan v Actual Var.",Pivottables!$A$4)
```

```excel
=GETPIVOTDATA(" Forecast",Pivottables!$A$10)
```

```excel
=GETPIVOTDATA(" Plan v Forecast Var.",Pivottables!$A$10)
```

This approach provides structured retrieval of aggregated financial information and reduces reliance on manually maintained KPI values.

### 5. Interactive Dashboard Development

The completed dashboard incorporates financial headline figures, comparative expenditure charts, trend analysis and interactive filtering.

The reporting interface supports:

- Year-to-date actual expenditure.
- Year-to-date budget variance.
- Full-year forecast expenditure.
- Full-year forecast variance.
- Monthly actual, plan and forecast comparisons.
- Actual expenditure trends.
- Cumulative budget versus actual analysis.
- Cost element group comparisons.
- Business area variance analysis.
- IT function variance analysis.
- Country-level variance analysis.
- Compact trend visualisations using sparklines.

Interactive slicers allow users to explore financial performance across date, IT area and geographical region.

## Key Financial Findings

### 1. Year-to-Date Expenditure Is Below Budget

| Financial Measure | Amount |
|---|---:|
| Planned Expenditure | 611.31M |
| Actual Expenditure | 555.73M |
| Favourable Variance | 55.57M |
| Budget-Relative Underspend | 9.09% |

The organisation recorded expenditure approximately 55.57M below its year-to-date financial plan.

This indicates a favourable expenditure variance at the reporting date.

However, favourable variances do not necessarily represent permanent cost savings. They may also arise from delayed projects, deferred expenditure, unprocessed invoices or changes in operational activity.

**Business implication:** Finance teams should investigate the underlying drivers before treating the full variance as an available saving.

### 2. Full-Year Forecast Indicates a Narrower Favourable Variance

| Financial Measure | Amount |
|---|---:|
| Full-Year Plan | 900.40M |
| Full-Year Forecast | 890.54M |
| Forecast Favourable Variance | 9.86M |
| Budget-Relative Forecast Underspend | 1.10% |

Although the organisation is currently below budget by 55.57M, the full-year forecast anticipates an underspend of only 9.86M.

This represents a reduction of approximately 45.71M in the favourable variance between the year-to-date position and anticipated full-year performance.

**Business implication:** The remaining reporting periods require close monitoring because anticipated expenditure may absorb most of the existing favourable variance.

### 3. Labour Represents the Largest Expenditure Category

| Cost Element Group | YTD Actual Expenditure |
|---|---:|
| Labour | 290.29M |
| Depreciation and Amortisation | 134.39M |
| Hardware and Software | 102.63M |
| Other | 27.43M |
| Shared Services | 0.99M |
| Total | 555.73M |

Labour represents approximately 52.2% of total year-to-date actual expenditure.

Depreciation and amortisation, together with hardware and software, represent the next largest expenditure categories.

Collectively, these three categories account for approximately 94.9% of recorded expenditure.

**Business implication:** Labour, depreciation and technology-related expenditure should receive particular attention during financial planning and cost-control reviews.

### 4. Labour and Technology Expenditure Drive Budget Variances

| Cost Element Group | YTD Plan | YTD Actual | Favourable Variance |
|---|---:|---:|---:|
| Labour | 312.97M | 290.29M | 22.68M |
| Depreciation and Amortisation | 145.39M | 134.39M | 10.99M |
| Hardware and Software | 118.15M | 102.63M | 15.52M |
| Other | 33.06M | 27.43M | 5.63M |
| Shared Services | 1.74M | 0.99M | 0.75M |

Labour provides the largest absolute favourable variance, followed by hardware and software expenditure.

These categories also represent substantial proportions of the overall expenditure base.

**Business implication:** Management should investigate whether these variances arise from sustainable efficiencies, lower resource utilisation, procurement delays or expenditure timing differences.

### 5. Research and Development Leads Business Area Underspending

| Business Area | YTD Favourable Variance |
|---|---:|
| Research and Development | 17.91M |
| BU | 15.42M |
| Infrastructure | 11.89M |
| Office and Administrative | 4.49M |
| Services | 3.94M |
| Manufacturing | 1.29M |
| Distribution | 0.64M |

Research and Development records the largest favourable business area variance.

Research and Development, BU and Infrastructure collectively contribute approximately 45.22M of the total 55.57M favourable variance.

These three business areas account for approximately 81.4% of the overall year-to-date favourable variance.

**Business implication:** Financial reviews should prioritise these areas because changes in their expenditure forecasts could materially influence overall financial performance.

### 6. Functional IT Records the Largest IT Area Variance

| IT Area | YTD Favourable Variance |
|---|---:|
| Functional | 21.71M |
| BU Support | 17.39M |
| Infrastructure | 9.78M |
| Enablement | 6.07M |
| Governance | 0.64M |

Functional IT and BU Support contribute approximately 39.09M of the total favourable variance.

**Business implication:** Understanding expenditure commitments within these two IT functions would improve management's assessment of the sustainability of the current budget position.

### 7. Geographical Performance Is Highly Concentrated

The United States records a favourable plan versus actual variance of approximately 52.86M.

This represents approximately 95.1% of the organisation's net favourable year-to-date variance.

However, several countries record adverse expenditure variances.

| Country | Adverse YTD Variance |
|---|---:|
| Germany | -1.79M |
| Spain | -1.74M |
| United Kingdom | -0.45M |
| Switzerland | -0.16M |
| Czech Republic | -0.13M |

The favourable aggregate position therefore masks overspending within individual geographical markets.

**Business implication:** Finance teams should assess country-level performance independently rather than relying exclusively on consolidated expenditure figures.

### 8. Monthly Expenditure Trends

| Month | Planned Expenditure | Actual Expenditure |
|---|---:|---:|
| January | 86.71M | 58.46M |
| February | 72.90M | 65.35M |
| March | 77.82M | 73.79M |
| April | 75.50M | 66.73M |
| May | 71.77M | 72.85M |
| June | 78.70M | 75.50M |
| July | 76.79M | 73.21M |
| August | 71.12M | 69.83M |

January recorded the largest monthly favourable variance, at approximately 28.25M.

May recorded expenditure approximately 1.08M above its monthly budget.

June recorded the highest actual expenditure among the eight reported months, at approximately 75.50M.

**Business implication:** Monthly monitoring is necessary because individual periods can experience adverse expenditure performance even when the cumulative financial position remains favourable.

## Business Recommendations

| Finding | Recommended Action | Expected Benefit |
|---|---|---|
| Significant YTD underspend | Review outstanding commitments, delayed projects and unprocessed invoices | Distinguish sustainable savings from timing differences |
| Narrowing full-year favourable variance | Increase forecast monitoring during remaining reporting periods | Improve financial visibility and budget control |
| High labour expenditure concentration | Review workforce expenditure and contractor commitments | Improve understanding of major cost drivers |
| Hardware and software underspending | Investigate procurement schedules and technology project delivery | Identify deferred technology expenditure |
| Large R&D and Infrastructure variances | Conduct targeted discussions with budget owners | Improve departmental financial accountability |
| Functional IT variance concentration | Review expenditure commitments and anticipated project costs | Strengthen forecast reliability |
| Adverse country-level variances | Investigate overspending in Germany, Spain and the United Kingdom | Support targeted corrective actions |
| Different variance percentage definitions | Standardise financial calculation methodology | Improve reporting consistency |
| Monthly expenditure fluctuations | Introduce regular variance commentary and exception reporting | Support earlier identification of financial risks |

These recommendations represent potential management actions arising from the analysis rather than confirmed operational changes or realised financial benefits.

## Financial Planning and Analysis Applications

This project demonstrates several core FP&A responsibilities.

### Budget Monitoring

- Comparing actual expenditure against approved financial plans.
- Identifying favourable and adverse variances.
- Monitoring departmental financial performance.

### Forecast Evaluation

- Assessing anticipated full-year expenditure.
- Identifying potential deterioration in financial performance.
- Supporting forward-looking financial discussions.

### Cost Analysis

- Identifying major expenditure categories.
- Evaluating expenditure concentration.
- Investigating cost-related financial variances.

### Management Reporting

- Developing financial KPIs.
- Presenting financial performance through dashboards.
- Communicating expenditure trends and financial exceptions.

### Business Partnering

- Supporting discussions with departmental budget owners.
- Identifying areas requiring further investigation.
- Translating financial information into potential business actions.

## Data Quality and Analytical Limitations

- The reporting currency has not been independently verified.
- The precise calendar year is not established by the month-only reporting fields.
- Actual expenditure in the saved dashboard covers January to August.
- Forecast expenditure is an estimate rather than a confirmed financial outcome.
- Favourable expenditure variances do not necessarily represent permanent savings.
- Negative expenditure records may represent legitimate accounting adjustments.
- Blank expenditure fields may reflect the underlying reporting structure rather than missing financial information.
- The additional Future Data worksheet is not included in the saved primary PivotTable source.
- Financial variance percentages depend on the denominator selected.
- The analysis does not establish the underlying operational causes of expenditure variances.
- The project focuses on expenditure rather than complete organisational profitability, cash flow or balance sheet analysis.
- The dashboard does not independently establish whether expenditure reductions have affected operational performance.

## Opportunities for Further Development

Potential improvements include:

- Standardising budget-relative variance percentages across the dashboard.
- Introducing automated data preparation using Power Query.
- Building a dedicated monthly financial reporting process.
- Incorporating additional actual expenditure records.
- Adding rolling forecast analysis.
- Developing scenario and sensitivity analysis.
- Introducing financial variance thresholds.
- Creating automated exception reporting.
- Adding expenditure commitments and accrual analysis.
- Measuring forecast accuracy across reporting periods.
- Developing prior-year expenditure comparisons.
- Expanding reporting to revenue, profitability and cash flow.
- Migrating the reporting solution to Microsoft Power BI.

## Repository Structure

| File | Description |
|---|---|
| [Financial_and_Budget_Analysis.xlsx](Financial_and_Budget_Analysis.xlsx) | Completed Excel financial analysis workbook |
| [IT_Expenditure_Dataset.xlsx](IT_Expenditure_Dataset.xlsx) | Original financial expenditure dataset |
| [Dashboard_Preview.png](Dashboard_Preview.png) | Financial dashboard preview |
| README.md | Project documentation, financial findings and recommendations |

## How to Explore the Workbook

1. Download Financial_and_Budget_Analysis.xlsx.
2. Open the workbook using Microsoft Excel Desktop.
3. Navigate to the Dashboard worksheet.
4. Review the headline financial KPIs.
5. Use the available slicers to investigate expenditure across reporting dimensions.
6. Navigate to the Pivottables worksheet to inspect the supporting financial calculations.
7. Review the Data worksheet to explore the underlying expenditure records.
8. Review the Future Data worksheet for additional expenditure information.

Microsoft Excel Desktop is recommended for the full interactive reporting experience.

## How to Refresh the Analysis

The completed workbook uses a structured Excel table named Table1 as the primary PivotTable source.

To incorporate additional financial information:

1. Review and validate the new expenditure records.
2. Ensure the new records align with the existing source table's financial fields.
3. Check for duplicate records and overlapping reporting periods.
4. Append the validated records to the primary Excel source table.
5. Update the applicable year-to-date reporting filters.
6. Select Data > Refresh All in Microsoft Excel.
7. Verify that all PivotTables and headline KPIs reflect the intended reporting period.
8. Reconcile the updated expenditure totals against the source data.

Additional records should not be appended indiscriminately, particularly where actual, planned or forecast figures may overlap.

The future-data refresh process should be validated before the updated workbook is used for financial decision-making.

## Skills Demonstrated

### Technical Skills

- Advanced Microsoft Excel
- PivotTables
- PivotTable calculated fields
- GETPIVOTDATA
- Structured Excel tables
- Financial calculations
- Dashboard development
- Interactive slicers
- Excel charts
- Sparklines
- Financial KPI reporting
- Multidimensional data analysis

### Financial and Analytical Skills

- Financial planning and analysis
- Budget variance analysis
- Actual versus forecast analysis
- Expenditure forecasting interpretation
- Financial performance monitoring
- Cost driver analysis
- Departmental expenditure analysis
- Geographical financial analysis
- Management information reporting
- Financial risk identification
- Business performance interpretation
- Data-driven recommendations
- Financial reporting accuracy

## Conclusion

This project demonstrates how Microsoft Excel can transform detailed financial expenditure data into an interactive management reporting solution.

Through structured data, PivotTables, financial variance calculations, dynamic KPIs and interactive visualisations, the dashboard provides visibility into expenditure performance across organisational functions and geographical markets.

The analysis identifies a favourable year-to-date expenditure position while highlighting the potential reduction in this favourable variance by the end of the reporting year.

The project demonstrates practical technical and commercial capabilities relevant to financial analysis, FP&A, management information, business intelligence, commercial analysis and performance reporting.

## Data Source and Acknowledgements

This project was completed for educational and professional portfolio development purposes using a supplied IT expenditure analysis dataset.

The original dataset provider and any associated tutorial or learning materials should receive appropriate attribution once confirmed.

The underlying dataset remains subject to its original ownership and redistribution terms.

The financial findings represent analysis of the supplied dataset and should not be interpreted as audited financial statements or investment advice.
