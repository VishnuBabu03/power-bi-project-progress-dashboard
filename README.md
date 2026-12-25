# Project Progress Dashboard | Power BI

An interactive Power BI dashboard designed to monitor project performance, analyse financial data and identify potential delays. This project demonstrates how raw data can be transformed into meaningful visual insights to support better project management and data-driven decision-making.

## Dashboard Preview

![Dashboard Overview](Screenshots/dashboard-overview.png)

## Project Objectives

The aim of this project was to develop an interactive dashboard that provides an overview of project performance, helping users understand progress, monitor budgets and identify areas requiring attention.

Key objectives:
- Track overall project progress.
- Compare planned budgets against actual expenditure.
- Identify delayed projects and tasks.
- Monitor project statuses and project managers.
- Present key information through interactive visualisations.

## Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualisation.
- **DAX** – Creating calculated measures and dynamic titles.
- **Power Query** – Data preparation and transformation.
- **Data Modelling** – Establishing relationships between datasets.

## Data Model

The dashboard uses four datasets:

| Dataset | Description |
|---|---|
| Project Master | Project details, managers, statuses and timelines. |
| Project Budget | Planned budgets and actual costs. |
| Project Progress | Planned and actual project progress. |
| Project Tasks | Task statuses and delay information. |

## Key Features

- **Total Projects:** Displays the number of projects being monitored.
- **Overall Progress:** Tracks actual project progress.
- **Delayed Projects:** Identifies projects with delayed tasks.
- **Budget Variance (%):** Highlights differences between planned and actual expenditure.
- **Dynamic Dashboard Title:** Updates according to selected filters.
- **Interactive Slicers:** Allows users to filter information by project manager and project status.

## Budget Analysis

![Budget Analysis](Screenshots/budget-analysis.png)

The budget analysis compares planned expenditure against actual costs to highlight financial differences and potential overspending.

Budget variance is calculated as:

`(Planned Budget - Actual Cost) / Planned Budget`

A negative percentage indicates spending above the planned budget, while a positive percentage indicates spending below budget.

## Skills Developed

Through this project, I gained practical experience in:

- Building interactive dashboards in Power BI.
- Writing DAX measures and calculations.
- Creating relationships between multiple datasets.
- Designing dynamic titles and interactive filters.
- Analysing project performance and financial information.
- Communicating data through clear visualisations.

## Project Files

- `Project_Progress_Dashboard.pbix` – Power BI project file.
- `Screenshots/` – Dashboard screenshots.

---

**Author:** Vishnu Babu
