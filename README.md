# Accounts Payable Performance & Risk Analytics

## Project Overview

An end-to-end Excel data analytics portfolio project focused on evaluating Accounts Payable (AP) performance, invoice processing efficiency, parked invoice backlogs, vendor-level financial exposure and operational risks.

The project demonstrates the application of data cleaning, exploratory data analysis, statistical techniques, KPI development, interactive dashboard creation, business storytelling and data quality validation.

## Business Problem

Accounts Payable operations require effective monitoring of invoice processing, outstanding invoice backlogs, supplier-related financial exposure and potential payment risks.

Without centralized analytical visibility, management may face challenges in identifying long-pending invoices, processing bottlenecks, high-risk vendors, recurring invoice exceptions and potential duplicate transactions.

This project transforms invoice-level data into actionable business insights to support operational efficiency, backlog prioritization and financial risk management.

## Project Information

| Parameter | Details |
|---|---|
| Business Domain | Accounts Payable / Procure-to-Pay |
| Project Type | Data Analytics Portfolio Project |
| Tool Used | Microsoft Excel for the web |
| Dataset Type | Practice Dataset |
| Total Records | 508 |
| Original Data Fields | 13 |
| Analysis Period | 2025 |
| Assumed Reporting Date | 31-Dec-2025 |
| Reporting Currency | INR (Assumed) |

## Tools and Technical Skills

- Microsoft Excel
- Data Cleaning and Validation
- Exploratory Data Analysis (EDA)
- Descriptive Statistics
- IQR-Based Outlier Detection
- Potential Duplicate Identification
- Advanced Excel Formulas
- PivotTables and PivotCharts
- Conditional Formatting
- Slicers
- Pareto Analysis
- KPI Development
- Interactive Dashboard Development
- Business Data Storytelling
- Formula and Data Integrity Auditing

## Project Workflow

1. Data Understanding
2. Data Cleaning and Validation
3. Exploratory Data Analysis
4. KPI Development
5. Invoice Aging and Financial Risk Analysis
6. Vendor-Level Risk Assessment
7. Exception and Pareto Analysis
8. Interactive Dashboard Development
9. Management Insights and Recommendations
10. Formula and Data Integrity Audit
11. Final Portfolio Documentation

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Invoice Records | 508 |
| Total Invoice Value | INR 32,455,071.86 |
| Parked Invoice Count | 109 |
| Parked Invoice Percentage | 21.46% |
| Total Parked Invoice Value | INR 7,122,976.36 |
| Average Receipt-to-Posting Duration | 8.40 Days |
| Invoices Exceeding 10-Day Threshold | 150 |
| Processing Threshold Exceedance | 37.59% |
| Additional Potential Duplicate Records | 8 |
| Parked Invoices Over 180 Days | 67 |
| Financial Exposure Over 180 Days | INR 4,214,219.63 |
| Aged Financial Exposure Percentage | 59.16% |
| Average Parked Invoice Aging | 206.89 Days |

## Key Business Findings

### Invoice Backlog Risk

109 parked invoices represented 21.46% of total invoice records, with approximately INR 7.12 million in potential financial exposure.

### Long-Pending Invoice Exposure

67 parked invoices were aged over 180 days, representing approximately INR 4.21 million, or 59.16% of total parked invoice value.

### Processing Efficiency

The average receipt-to-posting duration was 8.40 days. Approximately 37.59% of the 399 measurable invoice records exceeded the assumed 10-day processing threshold.

### Potential Duplicate Risk

Eight additional potential duplicate invoice records were identified for further business validation.

### Vendor-Level Risk

Orion Services recorded the highest parked invoice value of approximately INR 1.18 million, with 91.04% of its parked invoice value aged over 180 days.

### Exception Concentration

Missing PO, Approval Pending and Price Mismatch collectively accounted for 80.14% of total parked invoice value.

### Exception-Level Aging Risk

Quantity Mismatch recorded the highest relative aging risk at 74.48%, while Approval Pending recorded the highest absolute aged financial exposure of approximately INR 1.08 million.

## Business Recommendations

- Prioritize parked invoices aged over 180 days.
- Establish vendor-specific backlog resolution plans.
- Strengthen purchase order compliance.
- Improve invoice approval monitoring and escalation.
- Investigate potential duplicate invoice records before payment.
- Monitor receipt-to-posting performance against defined processing targets.
- Conduct periodic exception analysis and root cause investigations.
- Establish regular management reporting for invoice backlog and financial exposure.

## Dashboard Features

- Executive KPI Cards
- Invoice Status Distribution
- Parked Invoice Aging Distribution
- Top Three Vendors by Parked Invoice Value
- Interactive Vendor-Level Financial Exposure
- Pareto Analysis of Invoice Exceptions
- Aging Risk by Exception Category

## Formula and Data Integrity Audit

A structured audit framework was developed to validate analytical accuracy, formula coverage, source data integrity, cross-worksheet consistency and refresh reliability.

| Audit Category | Checks Passed |
|---|---:|
| Worksheet Formula Error Detection | 10 |
| Calculated Column Formula Coverage | 3 |
| Formula Logic Verification | 6 |
| KPI Formula and Assumption Verification | 6 |
| Source Data Integrity | 13 |
| Cross-Worksheet Reference Integrity | 6 |
| Supporting Analytical Reconciliation | 7 |
| Data Range and Refresh Reliability | 7 |
| Total | 58 |

- Total Validation Checks: 58
- Passed Checks: 58
- Failed Checks: 0
- Audit Pass Percentage: 100%
- Overall Audit Status: PASS

## Project Files

- AP_Performance_Risk_Analytics/ - Final Excel analytical workbook
- Dataset/ - Reconstructed practice dataset
- Screenshots/ - Dashboard and audit screenshots
- README.md - Project documentation

## Assumptions and Limitations

- The project uses a practice dataset and does not represent verified organizational financial performance.
- The reporting date of 31-Dec-2025 is assumed because the actual dataset extraction date is unavailable.
- Invoice statuses are used as provided and are not independently verified as of the assumed reporting date.
- Invoice amounts are assumed to be in INR.
- The 10-day processing threshold is an analytical benchmark, not a confirmed organizational SLA.
- The 109 records with missing posting dates were excluded from receipt-to-posting calculations.
- Potential duplicate records do not represent confirmed duplicate payments.
- Parked invoice values represent potential financial exposure, not confirmed financial losses.
- Business recommendations are analytical proposals and do not represent achieved organizational improvements.

## Skills Demonstrated

This project demonstrates the ability to translate business requirements into analytical solutions, perform structured data analysis, develop meaningful KPIs, build interactive dashboards, validate analytical results and communicate actionable recommendations to business stakeholders.

## About the Author

An Accounts Payable and Procure-to-Pay professional with 8 years of domain experience, transitioning into Data Analytics by combining business process expertise with analytical and visualization skills.


---

## Dashboard Preview

### KPI Overview
![KPI Overview](Screenshots/01_Dashboard_KPI_Overview.png)

### Invoice Status and Aging Analysis
![Invoice Status and Aging](Screenshots/02_Invoice_Status_and_Aging.png)

### Vendor Risk Analysis
![Vendor Risk Analysis](Screenshots/03_Vendor_Risk_Analysis.png)

### Exception and Pareto Analysis
![Exception Analysis](Screenshots/04_Exception_and_Pareto_Analysis.png)

### Formula and Data Integrity Audit
![Data Integrity Audit](Screenshots/05_Formula_and_Data_Integrity_Audit.png)

### Full Interactive Dashboard
![Full Dashboard](Screenshots/06_Full_Dashboard.png)

### Interactive Slicer Demonstration
![Slicer Demo](Screenshots/07_Interactive_Slicer_Demo.png)

### Executive Summary
![Executive Summary](Screenshots/08_Executive_Summary.png)

### Management Recommendations
![Management Recommendations](Screenshots/09_Management_Recommendations.png)

