# HR Analytics Dashboard — Power BI

## Project Overview
Interactive 4-page Power BI dashboard analyzing 
HR data of 1470 employees to identify attrition 
drivers and satisfaction levels.

## Dataset
- Source: Kaggle HR Analytics Dataset
- Records: 1470 employees
- Columns: 35 attributes

## Dashboard Pages
1. Overview — Company headcount and workforce structure
2. Attrition — Who is leaving and why
3. Employee Details — Salary and experience analysis
4. Satisfaction — Job and environment satisfaction scores

## Key Insights
- Overall attrition rate is 16.12%
- R&D department has highest attrition (56%)
- Overtime employees leave significantly more
- Employees with salary hike below 13% leave most
- 26-35 age group is most at risk

## Tools Used
- Power BI Desktop
- DAX for calculated measures
- Power Query for data cleaning

## DAX Measures Used
- Total Employees = COUNTROWS(HR_Analytics)
- Attrition Rate = DIVIDE([Attrition Count],[Total Employees],0)*100
- Avg Monthly Income = AVERAGE(HR_Analytics[MonthlyIncome])
