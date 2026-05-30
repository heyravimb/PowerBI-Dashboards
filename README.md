# Data Jobs Dashboard - Power BI

An interactive Power BI dashboard analyzing data job postings, covering salary **trends, job types, and role-level** breakdowns across the data industry.

![Page 1 Dashboard](Image1.png)

## Project Overview

Built to help job seekers, analysts, and hiring managers understand the data job market at a glance. It answers key questions like:

- Which data roles pay the most?
- How have job postings trended across quarters?
- What percentage of jobs require a degree?
- What does the salary landscape look like for a specific job title?

## Skills Showcased

- **BI Tool** - Microsoft Power BI Desktop
- **Data Modeling** - Star schema, DAX measures
- **DAX** - MEDIAN(), CALCULATE(), DISTINCTCOUNT(), DIVIDE()
- **Visualizations** - Line chart, scatter plot, bar chart, donut chart, treemap, sparklines, KPI cards
- **Features**
  - Drill Through - navigate from summary to role-level detail page
  - Cross-report filtering - visuals filter each other on interaction
  - Slicers - filter entire dashboard by job title
  - Conditional formatting - highlight trends in the data table

## Key KPIs Tracked

- Total Jobs Count
- Median Hourly Salary
- Median Yearly Salary
- Jobs with No Degree Mentioned

## Dashboard Pages

### Page 1 - Data Job Dashboard

![Page 1 Dashboard](Image1.png)

Main overview with global filters and high-level insights across all job titles.

- Line chart showing job posting volume across Q1 to Q4
- Scatter plot comparing hourly vs yearly salary for each role
- Bar chart ranking roles by highest median yearly salary
- Summary table with job count, salary, and sparkline trend per role
- Slicer to filter the entire dashboard by job title

### Page 2 - Job Title Drill Through

![Page 1 Dashboard](Image2.png)

Role-specific deep dive that activates when drilling through from any job title on page 1.

- Salary gauges showing median hourly and yearly salary for that role
- Donut charts for WFH percentage, degree requirement, and health insurance mentions
- Waterfall chart showing month over month salary movement
- Treemap breaking down employment type such as full time, contractor, part time, and internship

## What I Learned

- How to build and structure a multi-page Power BI report
- Writing DAX measures for median salary, job counts, and percentage calculations
- Implementing Drill Through navigation between pages
- Designing an intuitive layout for non-technical stakeholders
- Using scatter plots to compare two salary dimensions across multiple job roles
- Analyzing real-world job posting data to surface meaningful hiring trends