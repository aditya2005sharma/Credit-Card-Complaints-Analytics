# Credit Card Complaints Analytics | Power BI

## Project Overview

An end-to-end data analytics project analysing approximately 184,000 real-world credit card complaints submitted to the Consumer Financial Protection Bureau (CFPB) between January 2025 and November 2026.

The project transforms raw consumer complaint data into an interactive, four-page Power BI report to identify complaint trends, evaluate company response performance, understand customer pain points and generate actionable business recommendations.

## Business Problem

Financial institutions receive thousands of consumer complaints related to credit card transactions, billing disputes, fees, account management and unauthorised activities.

Without structured analysis, identifying recurring customer issues, monitoring response performance and prioritising operational improvements becomes challenging.

This project addresses these challenges through data-driven analysis and interactive business reporting.

## Project Objectives

- Analyse monthly and year-over-year complaint trends.
- Identify major complaint categories and recurring customer pain points.
- Evaluate company response timeliness and resolution outcomes.
- Identify geographical concentrations of consumer complaints.
- Compare complaint volumes and response performance across companies.
- Develop actionable recommendations to support operational improvements.

## Dataset

| Attribute | Details |
|---|---|
| Data Source | Consumer Financial Protection Bureau (CFPB) |
| Industry | Banking and Financial Services |
| Product | Credit Cards |
| Total Complaints | Approximately 184,000 |
| Companies | 708 |
| Analysis Period | January 2025 – November 2026 |
| Data Format | CSV |

**Official Data Source:** [CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/)

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- Data Analysis Expressions (DAX)
- Data Modelling
- Data Cleaning and Transformation
- Time Intelligence
- Business Intelligence and Reporting
- GitHub

## Data Cleaning and Transformation

Performed data preparation using Power Query to improve data quality and analytical consistency.

- Imported and consolidated multiple CSV files using the Folder connector.
- Removed unnecessary columns to optimise the data model.
- Checked complaint records for duplicate identifiers.
- Standardised data types and categorical text values.
- Transformed timestamp fields into date fields.
- Calculated complaint forwarding duration.
- Excluded December 2026 to avoid analysing a partial month.
- Created simplified sub-issue labels for improved dashboard readability.

## Data Modelling

- Created a dedicated calendar table.
- Established a one-to-many relationship between the calendar and complaints tables.
- Created calculated columns for date-based analysis.
- Developed DAX measures for dynamic KPI calculations.
- Implemented year-over-year and month-over-month comparisons.
- Enabled interactive filtering across report visuals.

## Key DAX Measures

| Measure | Purpose |
|---|---|
| Total Complaints | Count unique consumer complaints |
| Total Companies | Count distinct companies |
| Timely Response % | Evaluate response timeliness |
| Untimely Response % | Identify response delays |
| YoY Growth % | Compare annual complaint trends |
| MoM Growth % | Monitor monthly changes |
| Monetary Relief | Measure complaints receiving financial relief |
| Non-Monetary Relief | Measure complaints receiving non-financial relief |
| Total Relief % | Evaluate relief outcomes |
| Average Forwarding Time | Measure CFPB complaint forwarding duration |
| Complaint Share % | Analyse category and geographical contribution |

## Dashboard Preview

### Page 1 — Executive Overview

Provides a high-level summary of complaint volumes, company coverage, response timeliness, complaint growth and resolution outcomes.

![Executive Overview](Screenshots/01_Executive_Overview.png)

### Page 2 — Customer Complaint Analysis

Identifies major complaint categories, recurring sub-issues, submission channels, credit card types and geographical complaint distribution.

![Customer Complaint Analysis](Screenshots/02_Customer_Analysis.png)

### Page 3 — Company Response and Resolution Analysis

Evaluates company response performance, complaint resolution outcomes, untimely response trends and company-level benchmarking.

![Company Response Analysis](Screenshots/03_Company_Response.png)

### Page 4 — Business Insights and Recommendations

Summarises key analytical findings and translates them into actionable recommendations for financial institutions.

![Business Insights](Screenshots/04_Business_Insights.png)

## Key Business Insights

- Credit card complaints increased by approximately **14.40% year-over-year**, comparing January–November 2026 with the corresponding period in 2025.
- Approximately **99.18% of complaints received timely responses**.
- Purchase-related complaints increased substantially compared with the previous year, indicating a growing area of customer concern.
- Unresolved purchase disputes accounted for approximately **40,000 complaints**, making them a major customer pain point.
- California, Texas and Florida collectively accounted for approximately **36% of total complaints**.
- Synchrony Financial recorded an untimely response rate of approximately **2.56%**, more than three times the overall rate of 0.82%.
- Web-based submissions accounted for approximately **93% of consumer complaints**.
- The monthly untimely response rate reached approximately **2.23% in May 2026**, indicating a period requiring further investigation.

## Business Recommendations

| Business Finding | Recommended Action |
|---|---|
| Increasing purchase-related complaints | Strengthen transaction dispute management processes |
| High volume of unresolved disputes | Improve dispute escalation and follow-up mechanisms |
| Geographical complaint concentration | Investigate regional complaint drivers |
| Spikes in untimely responses | Implement response deadline monitoring and early-warning alerts |
| Company-level response performance gaps | Investigate operational bottlenecks and strengthen response workflows |
| Variation in resolution outcomes | Monitor resolution effectiveness alongside response timeliness |

## Interactive Dashboard Features

- Dynamic KPI cards
- Year, month, company and state slicers
- Year-over-year complaint comparisons
- Interactive geographical visualisation
- Company performance scorecards
- Conditional formatting
- Dynamic tooltips
- Cross-filtering
- Page navigation
- Clear All Slicers functionality

## Project Limitations

- Complaint volumes are not normalised by company customer base or transaction volume.
- Timely responses do not necessarily indicate successful resolution or customer satisfaction.
- CFPB forwarding time represents the time taken to forward complaints to companies, not company resolution time.
- Complaint publication delays may affect recent-period comparisons.
- The analysis reflects complaints submitted to the CFPB rather than all credit card customer experiences.

## Project Files

| File | Description |
|---|---|
| [Download Power BI Dashboard](./Credit_Card_Complaints_Analytics.pbix?raw=true) | Complete interactive Power BI project |
| [View PDF Report](./Credit_Card_Complaints_Report.pdf) | Complete four-page dashboard report |
| [Download PDF Report](./Credit_Card_Complaints_Report.pdf?raw=true) | Downloadable PDF report |
| [Dashboard Screenshots](./Screenshots/) | Individual dashboard previews |

## Skills Demonstrated

Data Cleaning | Data Transformation | Data Modelling | DAX | Power BI | KPI Reporting | Time Intelligence | Business Analysis | Data Visualisation | Analytical Storytelling

## Author

**Aditya Sharma**

BBA Finance Graduate | Aspiring Data Analyst

[LinkedIn](https://www.linkedin.com/in/aditya-sharma-511515319/) | [GitHub](https://github.com/aditya2005sharma)
