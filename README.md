# Prism-Insurance-Dashboard

## Introduction

This project is part of my internship work where I built an end-to-end Power BI dashboard for Prism Insurance Pvt. Ltd.

The goal was to transform raw Excel-based policy and claims data into actionable insights for business leaders.
Using SQL, Power Query, DAX, and Power BI, I developed interactive reports covering premiums, claims, coverage, policy activity, and customer demographics.

## Business Problems

The business team wanted answers to questions such as:

Which policy types generate the highest premium revenue?

How are claims distributed across statuses (Settled, Pending, Rejected)?

What are the patterns of claims across customer demographics (age, gender)?

How many policies are active vs inactive?

Can we drill down into record-level details for audits and fraud checks?

## Data Preparation

Data Import → Raw Excel imported into MSSQL Server for structured storage, then connected to Power BI.

Cleaning & Transformation →

Removed duplicates and nulls.

Standardized column names & corrected data types.

Created calculated fields:

AgeGroup (Young Adult, Adult, Elder).

PolicyActiveStatus (Active/Inactive based on end date).

Modeling → Built relationships Customer → Policy → Claim, and created a Calendar Table for time-based analysis.

## Key DAX Measures

Total Premium = SUM(PremiumAmount)

Total Claim Amount = SUM(ClaimAmount)

Total Coverage = SUM(CoverageAmount)

Total Policies = DISTINCTCOUNT(PolicyNumber)

Claim Count = COUNTROWS(Claims)

Premium by Policy Type = CALCULATE([Total Premium], ALLEXCEPT(Claims, Claims[PolicyType]))

## Requirements Fulfilled

Premium Revenue Analysis:

Identified which policy types generate the highest and lowest premiums.

Built bar charts and KPIs to show contribution by product line.

Claims Status Tracking:

Designed visuals to monitor claims by status (Settled, Pending, Rejected).

Helped operations prioritize pending claims.

Customer Demographics Insights:

Grouped customers by Age Group and Gender.

Analyzed claim patterns across these categories to reveal high-risk groups.

Policy Activity Monitoring:

Created a calculated field for Active vs Inactive Policies.

Delivered a KPI card to show real-time policy activity levels.

Record-Level Drill-through

Built a detailed claims/policies table.

Enabled drill-through from summary visuals to audit individual transactions.

## Business Value Delivered

Executives: Monitor premium vs claim performance across products.

Operations: Resolve pending/rejected claims faster.

Risk & Audit: Access record-level data for compliance and fraud detection.

Customer Insights: Understand claim patterns by age and gender.

## Tech & Skills Used

Power BI Desktop – Data modeling, visualization.

Power Query Editor – Data cleaning & transformation.

Microsoft SQL Server (MSSQL) – Data storage and integration.

Excel – Source data.

Data Analysis & Business Intelligence

## Conclusion

This Power BI dashboard helped Prism Insurance Pvt. Ltd. improve decision-making by providing both high-level KPIs and transaction-level drill-through.
It supports executives, operations, and risk teams in tracking claims, ensuring compliance, and analyzing customer behavior.

## Repository Includes

Project Report (PDF)

Power BI Dashboard File (.pbix)

README with problem statement, solutions, and insights
