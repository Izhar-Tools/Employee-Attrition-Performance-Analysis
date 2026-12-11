
# Employee Attrition and Performance Analysis

### TCS iON Industry Project | Microsoft Power BI

An interactive, five-page HR analytics dashboard developed using Microsoft Power BI to analyse employee attrition, workforce demographics, employee performance, job satisfaction and retention patterns.

**Developed by: Khan Izhar Iftekhar**

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Dataset Information](#dataset-information)
- [Tools and Technologies](#tools-and-technologies)
- [Dashboard Overview](#dashboard-overview)
- [Interactive Dashboard Features](#interactive-dashboard-features)
- [Key Analytical Findings](#key-analytical-findings)
- [DAX Measures](#dax-measures)
- [Testing and Validation](#testing-and-validation)
- [Project Structure](#project-structure)
- [Project Demonstration Video](#project-demonstration-video)
- [How to Access the Project](#how-to-access-the-project)
- [Project Deliverables](#project-deliverables)
- [Conclusion](#conclusion)
- [Author](#author)

---

## Project Overview

Employee attrition is an important challenge for organizations because employee turnover can affect workforce stability, productivity, recruitment costs and long-term planning.

This project focuses on analysing employee attrition and performance indicators using the IBM HR Analytics Employee Attrition & Performance dataset.

The project transforms raw employee data into an interactive Power BI dashboard that helps users explore workforce demographics, identify attrition patterns and understand employee performance indicators.

| Project Detail | Information |
|---|---|
| Project Title | Employee Attrition and Performance Analysis |
| Student Name | Khan Izhar Iftekhar |
| Project Provider | TCS iON |
| Project Type | Industry Project |
| Technology | Microsoft Power BI |
| Dataset | IBM HR Analytics Employee Attrition & Performance |
| Data Analysis | Power Query and DAX |
| Visualization | Interactive Power BI Dashboard |
| Dashboard Pages | 5 |

## Project Objectives

- Analyse overall employee attrition and workforce distribution.
- Examine employee demographics such as age, gender and department.
- Identify attrition patterns across departments, job roles and education fields.
- Analyse job satisfaction, job involvement and performance ratings.
- Explore the relationship between monthly income and performance rating.
- Develop an interactive and user-friendly dashboard.
- Present meaningful insights through KPIs and visualizations.

## Dataset Information

The project uses the IBM HR Analytics Employee Attrition & Performance dataset.

| Dataset Detail | Reference Value |
|---|---|
| Total Records | 1,470 |
| Total Columns | 35 |
| Attrition - Yes | 237 |
| Attrition - No | 1,233 |
| Average Age | 36.92 |
| Average Monthly Income | 6,502.93 Dataset Units |
| Data Format | CSV |
| Data Source | Kaggle |

### Data Preparation

- Data inspection and validation.
- Checking missing values and duplicate records.
- Removing unnecessary columns.
- Creating age groups and tenure groups.
- Preparing the employee data model.
- Creating calculated measures using DAX.

**Dataset Disclaimer:** This project uses a publicly available IBM HR Analytics sample dataset. It does not contain actual TCS employee records. Numerical figures are reference dataset values. Monthly income is presented in its original dataset units.

**Dataset Source:** [IBM HR Analytics Employee Attrition & Performance Dataset - Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and KPIs |
| Microsoft Excel | Testing and validation |
| CSV | Dataset storage |
| GitHub | Project documentation |
| Google Drive | Hosting the demonstration video |

---

## Dashboard Overview

The project contains five interactive dashboard pages.

### 1. Home Dashboard

The Home page provides a quick summary of the workforce and navigation options to access other dashboard pages.

**Key Performance Indicators:**

- Total Employees
- Average Age
- Average Tenure
- Attrition Rate

**Navigation Options:**

- Overview
- Demographics & Attrition
- Performance & Retention
- Employee Details

### 2. Overview Dashboard

Provides an overall summary of employee information and attrition patterns.

**Key Performance Indicators:**

- Total Employees
- Active Employees
- Attrition Count
- Attrition Rate
- Average Monthly Income

**Visualizations:**

- Attrition by Department
- Attrition by Gender
- Attrition Rate by Overtime
- Attrition by Age Group
- Average Monthly Income by Department

### 3. Demographics & Attrition Dashboard

Focuses on employee demographics and attrition patterns across different workforce categories.

**Key Performance Indicators:**

- Total Employees
- Average Age
- Male Employees
- Female Employees
- Average Tenure

**Visualizations:**

- Employee Distribution by Age Group
- Employee Distribution by Department
- Employee Distribution by Gender
- Attrition Rate by Marital Status
- Attrition Rate by Education Field
- Attrition Rate by Job Role

### 4. Performance & Retention Dashboard

Examines employee performance indicators, job satisfaction and retention-related patterns.

**Key Performance Indicators:**

- Average Job Satisfaction
- Average Performance Rating
- Average Job Involvement
- Average Tenure
- Overtime Percentage

**Visualizations:**

- Employee Distribution by Performance Rating
- Attrition Rate by Job Involvement
- Attrition Rate by Job Satisfaction
- Attrition Rate by Years at Company
- Monthly Income vs Performance Rating (Scatter Chart)

### 5. Employee Details & Workforce Insights Dashboard

Provides detailed employee-level information using department-based drill-through functionality.

**Key Performance Indicators:**

- Total Employees
- Attrition Count
- Attrition Rate
- Average Tenure
- Average Monthly Income

**Employee Details Include:**

- Employee Number
- Age
- Gender
- Department
- Job Role
- Monthly Income
- Overtime
- Job Satisfaction
- Performance Rating
- Years at Company
- Attrition Status

Users can navigate from department-level analysis to individual employee records.

---

## Interactive Dashboard Features

- **Home Page Navigation:** Easily navigate between dashboard pages.
- **Synchronized Slicers:** Department, Gender, Overtime and Age Group filters are synchronized across the three main analytical pages.
- **Cross-Filtering:** Selecting chart elements updates related visualizations.
- **Drill-Through:** Navigate from department-level analysis to employee details.
- **KPI Cards:** Display important workforce metrics.
- **Scatter Analysis:** Explore monthly income against performance ratings.
- **Interactive Visualizations:** Explore employee data through charts and filters.

## Key Analytical Findings

The reference sample dataset highlights the following observations:

| Metric | Reference Result |
|---|---|
| Total Employees | 1,470 |
| Active Employees | 1,233 |
| Attrition Count | 237 |
| Overall Attrition Rate | 16.12% |
| Research & Development Employees | 961 |
| Sales Employees | 446 |
| Human Resources Employees | 63 |
| Average Age | 36.92 Years |
| Average Monthly Income | 6,502.93 |

- Sales has the highest reference attrition rate among the three departments.
- Employees working overtime have a higher attrition rate in the sample dataset.
- Employee satisfaction and job involvement can be explored alongside retention patterns.

These observations describe the sample dataset and should not be interpreted as findings about actual TCS employees.

## DAX Measures

DAX measures are used to calculate important workforce metrics and analytical indicators.

Examples include:

- Total Employees
- Active Employees
- Attrition Count
- Attrition Rate
- Average Monthly Income
- Average Age
- Average Tenure
- Male Employees
- Female Employees
- Average Job Satisfaction
- Average Performance Rating
- Average Job Involvement
- Overtime Percentage

### Example DAX Calculations

```dax
Total Employees =
DISTINCTCOUNT(Employees_Attrition[EmployeeNumber])
```

```dax
Attrition Count =
CALCULATE(
    [Total Employees],
    Employees_Attrition[Attrition] = "Yes"
)
```

```dax
Attrition Rate =
DIVIDE([Attrition Count], [Total Employees], 0)
```

```dax
Average Monthly Income =
AVERAGE(Employees_Attrition[MonthlyIncome])
```

These examples illustrate the calculation logic used for dashboard KPIs.

## Testing and Validation

According to the completed testing workbook, all 20 test cases passed.

### Testing Summary

| Testing Detail | Result |
|---|---|
| Total Test Cases | 20 |
| Passed Test Cases | 20 |
| Failed Test Cases | 0 |
| Defects Reported | 0 |
| Pass Percentage | 100% |
| Overall Status | Passed |

### Testing Covered

- Dashboard page navigation.
- KPI calculations and displayed values.
- Department-wise employee counts.
- Slicer functionality.
- Synchronized slicers.
- Chart interactions.
- Drill-through functionality.
- Employee-level details.
- Dashboard reopening and final validation.

The Unit Test Results and Defect Log are included in the project deliverables.

---

## Project Structure

```text
Employee-Attrition-Performance-Analysis/
│
├── README.md
│
├── Dashboard/
│   └── TCS_Employee_Attrition_Performance_Analysis.pbix
│
├── Dataset/
│   └── IBM_HR_Analytics_Employee_Attrition_Performance.csv
│
├── Documentation/
│   ├── Project_Report.docx
│   ├── Project_Summary.docx
│   └── Demonstration_Script.pdf
│
├── Testing/
│   └── TCS_Dashboard_All_Tests_Passed.xlsx
│
├── Screenshots/
│   ├── Home.png
│   ├── Overview.png
│   ├── Demographics_Attrition.png
│   ├── Performance_Retention.png
│   └── Employee_Details.png
│
└── Video/
    └── README.md
```

## Project Demonstration Video

The complete project demonstration video is available on Google Drive.

The video demonstrates:

- Introduction to the project.
- Home dashboard and page navigation.
- Overview dashboard.
- Demographics & Attrition analysis.
- Performance & Retention analysis.
- Interactive slicers and charts.
- Department-based drill-through.
- Employee-level details.
- Project conclusion.

### [▶ Watch the Complete Project Demonstration Video](https://drive.google.com/file/d/19Nyr5gLOF1hL0NxsYKnMIIfFYa7xAgq0/view?usp=sharing)

---

## How to Access the Project

1. Clone or download this GitHub repository.
2. Open the Dashboard folder.
3. Download the TCS_Employee_Attrition_Performance_Analysis.pbix file.
4. Open the PBIX file using Microsoft Power BI Desktop.
5. Start from the Home page.
6. Explore the dashboard using slicers, charts, navigation and drill-through features.

**Note:** Microsoft Power BI Desktop is required to open and interact with the PBIX file.

## Project Deliverables

- Power BI Dashboard (.pbix)
- Detailed Project Report (.docx)
- Project Summary (.docx)
- Unit Test Results and Defect Log (.xlsx)
- Demonstration Script (.pdf)
- Dataset (.csv)
- Dashboard Screenshots
- Project Demonstration Video (Google Drive)

## Conclusion

This project demonstrates the application of data analytics and business intelligence techniques to employee attrition and performance analysis.

By combining data preparation, DAX calculations, interactive visualizations, synchronized slicers and drill-through functionality, the dashboard provides a structured way to explore workforce patterns and employee performance.

This project helped me gain practical experience in data cleaning, analytical thinking, Power BI dashboard development, testing and presenting data-driven insights.

---

## Author

**Khan Izhar Ifthekhar**

**Project Provider:** TCS iON

**Project:** Employee Attrition and Performance Analysis

This project was developed for academic and learning purposes using a publicly available sample HR analytics dataset.
