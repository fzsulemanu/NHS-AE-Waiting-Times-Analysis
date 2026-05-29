# NHS A&E Waiting Times Analysis

## Project Summary
This project analyses NHS A&E 4-hour performance between November 2010 and February 2026 using publicly available NHS England data. The 4-hour standard which requires 95% of patients to be seen within four hours, is a key NHS operational target and a critical indicator of urgent care. This analysis investigates whether performance has declined over the past 15 years, identifies seasonal patterns, and examines the impact of COVID-19 on A&E performance.

## Key Findings
- NHS A&E 4-hour performance has declined every year since 2015, falling from above 95% to 74.1% by February 2026.
- Performance deteriorates consistently during winter months (October to February), suggesting seasonal demand is a key pressure on urgent care services.
- COVID-19 had a lasting negative impact on performance. Post-COVID monthly performance is substantially lower than Pre-COVID levels on average.

## Visualisations
![Trend Line](trend_line.png)
![Seasonal Trends](seasonal_trends.png)
![COVID Comparison](covid_comparison.png)

## Tools Used
- Excel - initial data cleaning and formatting the raw NHS file.
- R - data transformation and statistical visualisation using ggplot2.
- Power BI - interactive dashboard with KPI card, trend line and Pre/Post COVID comparison.

## Data Source
NHS England - A&E Attendances and Emergency Admissions (Monthly Time Series)
Available at: https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/

## Files in this Repository
- `ae_analysis.R` - full R script for data cleaning and visualisation
- `trend_line.png` - line chart showing A&E performance from 2010 to 2026
- `seasonal_trends.png` - boxplot showing performance by month of the year
- `covid_comparison.png` - boxplot comparing Pre and Post COVID performance
- `NHS_AE_Dashboard.pdf` - Power BI dashboard export
