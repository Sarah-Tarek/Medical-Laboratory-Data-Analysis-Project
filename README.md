# Medical Laboratory Data Analysis Project

![](./intro_image.png)

## Project Overview

This project focuses on analyzing a medical laboratory dataset containing **3,000 orders across 22 columns**, covering the period from **June to November 2026**. The goal is to transform raw data into meaningful business insights that help laboratory management understand performance, identify operational challenges, evaluate financial results, and make data-driven decisions. The project follows the **PACE (Plan, Analyze, Construct, Execute) workflow**, providing a structured approach from defining business objectives to presenting actionable recommendations.

## Project Objectives

The analysis aims to answer key business questions across three main areas:

- **Executive Performance:** How many orders and patients does the laboratory serve? Which branches and test categories receive the highest demand? What are the patient demographics and satisfaction levels?
- **Financial Performance:** What are the gross and net revenues? How much is given as discounts? Which payment types and test services contribute most to revenue?
- **Operational Performance:** How efficiently are orders processed? How does actual turnaround time compare with expected turnaround time? Which visit types experience more delays? How does SLA performance relate to patient satisfaction?

## Tools & Technologies
- **PACE Workflow:** Structured project planning, analysis, construction, and execution.
- **Google Sheets:** Data exploration, calculations, statistical analysis, and pivot tables.
- **Google Looker Studio:** Interactive dashboards and data visualization.

## Dataset Overview

The project uses a medical laboratory dataset containing **3,000 records and 22 columns**.

| # | Column | Description |
|:---:|---|---|
| 1 | Order_ID | Unique identifier assigned to each laboratory order |
| 2 | Order_Date | Date on which the order was placed |
| 3 | Order_Time | Time at which the order was placed |
| 4 | Day_of_Week | Day of the week on which the order was placed |
| 5 | Patient_ID | Unique identifier assigned to each patient |
| 6 | Gender | Patient's gender |
| 7 | Age | Patient's age in years |
| 8 | Age_Group | Patient's demographic age category |
| 9 | Branch | Laboratory branch handling the order |
| 10 | Visit_Type | Type of service: Walk-in or Home Sample Collection |
| 11 | Test_Category | General category of the requested laboratory test |
| 12 | Test_Name | Specific name of the laboratory test |
| 13 | Base_Price_EGP | Original test price before applying discounts |
| 14 | Payment_Type | Payment method or insurance/syndicate category |
| 15 | Discount_Pct | Discount percentage applied to the order |
| 16 | Home_Visit_Fee_EGP | Fee charged for home sample collection |
| 17 | Net_Revenue_EGP | Revenue generated after applying discounts and adding applicable home visit fees |
| 18 | Expected_TAT_Hours | Expected turnaround time for completing the test |
| 19 | Actual_TAT_Hours | Actual turnaround time recorded for the test |
| 20 | SLA_Status | Indicates whether the order was completed on time or delayed |
| 21 | Result_Status | Laboratory result classification: Normal, Abnormal, or Critical |
| 22 | Patient_Satisfaction | Patient satisfaction rating |

## Project Workflow – PACE Workflow

### 1. Plan
- Defined the project objectives and scope.
- Identified key stakeholders.
- Identified metrics and dimensions within the dataset.
- Established key business questions covering revenue, discounts, SLA performance, patient satisfaction, and operational efficiency.

### 2. Analyze
- Explored and understood the dataset, including its 22 columns, data types, categories, and possible values.
- Used **Google Sheets** to perform data analysis and calculations.
- Applied spreadsheet functions to calculate key metrics and performance indicators.
- Created pivot tables to summarize data, compare performance, and identify trends and patterns.

### 3. Construct
Developed three interactive dashboards using **Google Looker Studio**:

- **Executive Dashboard:** Provides an overview of business performance, including order volume, patient demographics, revenue, SLA achievement, and patient satisfaction.
- **Financial Dashboard:** Focuses on gross and net revenue, discounts, pricing, payment methods, and revenue distribution across branches.
- **Operational Dashboard:** Evaluates turnaround time (TAT), SLA performance, delayed orders, patient satisfaction, and test demand.

### 4. Execute
- Summarized the key findings in simple business terms.
- Developed data-driven recommendations to improve financial performance, operational efficiency, and patient experience.

## Dashboards

The project includes **three interactive dashboards** developed using **Google Looker Studio**.

All three dashboards share a consistent design and include:

- **KPI Cards**: Display key performance indicators and important business metrics.
- **Charts & Visualizations**: Present trends, comparisons, and patterns in the dataset.
- **Interactive Filters**: Allow users to explore data based on different dimensions, such as date, branch, test name, and payment type.
- **Consistent Color Palette**: Use the same blue and white color scheme across all dashboards to maintain a unified visual identity.
- **Navigation Buttons and Tabs**: Allow users to easily navigate between the Executive, Financial, and Operational dashboards.

You can view and interact with the dashboards through [Google Looker Studio Link](https://datastudio.google.com/reporting/4c67ab53-bd1d-4922-9403-7407fb169745/page/d9jFG)

### Executive Dashboard

Provides a high-level overview of the laboratory's overall performance, including order volume, patient demographics, revenue, and satisfaction.

![](./executive_dashboard.png)


### Financial Dashboard

Focuses on financial performance, revenue generation, pricing, and discount distribution.

![](./financial_dashboard.png)

### Operational Dashboard

Evaluates laboratory operational efficiency, turnaround time, SLA performance, and service demand.

![](./operational_dashboard.png)

## Key Insights

### 1. Executive Insights

- The laboratory processed **3,000 orders** from **1,480 unique patients** during the six-month period.
- Ismailia – El Sheikh Zayed was the busiest branch, handling **1,197 orders**.
- The Middle-Aged group (35–54) represented the largest patient age group, with **711 patients**.
- Female patients represented **54.1%**, compared with **45.9%** male patients.
- Average patient satisfaction reached **4.1 out of 5**.

### 2. Financial Insights

- Gross revenue reached **850,590 EGP**, while net revenue amounted to **757,126.5 EGP**.
- Total discounts reached **117,163.5 EGP**.
- Home visit fees contributed **23,700 EGP**.
- Vitamin D (25-OH) was the most expensive test at **650 EGP**.
- Medical Syndicate payments had the highest average discount percentage at **30%**.

### 3. Operational Insights

- The laboratory recorded **1,040 delayed orders**.
- Average expected TAT was **7.29 hours**, compared with **7.68 hours** actual TAT.
- CBC (Complete Blood Count) was the most requested test, with **699 orders**, and was also the second cheapest test.
- Home sample collection was associated with more frequent delays, with **318 delayed orders** compared to **156 on-time orders**, while walk-in services recorded **1,804 on-time orders** and **722 delayed orders**.
- Delays were associated with lower patient satisfaction, with an average rating of **4.8** for on-time orders compared to **2.9** for delayed orders.

## Recommendations

### 1. Operational Improvements

- Investigate the reasons behind the 318 delayed home collection orders and improve scheduling, transportation, and sample collection coordination.
- Review staffing and resource allocation at Ismailia – El Sheikh Zayed, which handled 1,197 orders, to maintain service quality during high demand.
- Regularly compare actual TAT (7.68 hours) against expected TAT (7.29 hours) and investigate recurring delays.
- Ensure sufficient resources and supplies for frequently requested tests, especially CBC, which recorded 699 orders.

### 2. Financial Improvements

- Evaluate the discounts offered across payment types, particularly the 30% average discount for Medical Syndicate payments, to understand their impact on profitability.
- Track gross revenue, discounts, home visit fees, and net revenue regularly to identify opportunities for improving financial performance.

### 3. Patient Experience

- Investigate the lower satisfaction associated with delayed orders and improve communication with patients regarding expected result delivery times.
- Continue monitoring patient satisfaction and identify practices that contribute to positive experiences.

## Repository Files

The repository contains the original Excel workbook, screenshots of the three dashboards, README, and project introduction image.

### Excel Workbook Structure

The Excel workbook is called `Lab data.xlsx` and is organized into five worksheets.

| Sheet Name | Purpose |
|---|---|
| PACE | Tracks the four project phases: Plan, Analyze, Construct, and Execute, including objectives, activities, and deliverables |
| medical_lab | Contains the original laboratory dataset with 3,000 records and 22 columns. This is the primary data source for the analysis |
| for analysis | Contains supporting calculations, helper fields, and KPI analysis used to prepare the analytical results |
| Pivot Tables | Contains pivot tables using SUM, COUNT, and AVERAGE aggregations to summarize financial, operational, and executive metrics |
| LOG | Documents the analysis process, including calculations, pivot tables, and charts |

### Dashboard Images

- `executive_dashboard.png` – Overall business performance and patient demographics.
- `financial_dashboard.png` – Revenue, discounts, pricing, and payment analysis.
- `operational_dashboard.png` – Turnaround time, SLA performance, and laboratory operations.

## Conclusion

This project demonstrates the complete data analysis process, from understanding a raw dataset and defining business questions to performing statistical analysis, constructing pivot tables, developing interactive dashboards, and translating findings into actionable business recommendations. The final deliverables provide laboratory management with a structured view of financial performance, operational efficiency, and patient demographics, supporting more informed and evidence-based decision-making.
