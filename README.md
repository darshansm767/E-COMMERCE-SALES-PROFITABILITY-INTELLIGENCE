📊 E-Commerce Sales & Profitability Intelligence

Power BI | Data Analytics | Business Intelligence

An interactive Power BI dashboard project that analyses e-commerce sales, profitability, product performance, discount strategies and regional performance using the Sample Superstore dataset.

The project transforms raw data into meaningful business insights through data cleaning, Power Query, DAX calculations and interactive visualizations.

---

🎯 1. Project Overview

Business Problem:

Businesses may generate high sales but still experience low profitability due to excessive discounts, unprofitable products and regional performance differences.

Project Objective:

Develop an interactive Power BI dashboard to monitor business performance, identify profitability issues and support data-driven decision-making.

Project Details:

Category| Details
Project| E-Commerce Sales & Profitability Intelligence
Domain| Retail / E-Commerce
Tool| Microsoft Power BI
Dataset| Sample Superstore
Project Type| Business Intelligence
Level| Beginner to Intermediate

---

🎯 2. Project Objectives

- Analyse overall sales, profit and quantity.
- Calculate profit margin percentage.
- Evaluate product category and sub-category performance.
- Compare regional and customer segment performance.
- Analyse discount impact on profitability.
- Identify profitable and loss-making records.
- Develop interactive dashboards and business KPIs.
- Provide actionable business recommendations.

---

📂 3. Dataset Description

Dataset: Sample Superstore

Description| Details
Total Records| 9,994
Total Columns| 13
Format| CSV
Data Type| Structured Transactional Data

Important Columns:

- Ship Mode
- Segment
- Country, City, State and Region
- Category and Sub-Category
- Sales
- Quantity
- Discount
- Profit

Data Quality Findings:

- No missing values identified in the inspected fields.
- 17 exact duplicate rows identified for review.
- 1,871 records contained negative profit values.

---

🛠️ 4. Tools & Technologies

Tool| Purpose
Power BI Desktop| Dashboard development
Power Query| Data cleaning and transformation
DAX| Measures and calculations
Microsoft Excel| Data inspection
CSV| Dataset format
Microsoft Word| Project documentation

Skills Demonstrated:

Data Cleaning • Data Transformation • EDA • Data Modelling • DAX • KPI Development • Data Visualization • Dashboard Design • Business Analysis.

---

🔄 5. Project Workflow

1. Data Collection: Import the Sample Superstore dataset.
2. Data Inspection: Examine columns, data types, missing values and duplicates.
3. Data Cleaning: Clean and transform data using Power Query.
4. Data Modelling: Organize fields for analytical reporting.
5. DAX Calculations: Develop measures and calculated columns.
6. Dashboard Development: Create interactive charts, KPI cards and slicers.
7. Validation: Verify calculations and dashboard functionality.
8. Business Analysis: Interpret findings and develop recommendations.

---

📊 6. Dashboard Pages

The Power BI report contains three analytical pages.

Page 1 – Executive Overview

- Total Sales
- Total Profit
- Profit Margin %
- Total Quantity
- Sales by Category
- Profit by Region
- Sales by Customer Segment

Purpose: Understand overall business performance.

Page 2 – Product & Discount Analysis

- Sales by Sub-Category
- Profit by Sub-Category
- Discount vs Profit
- Profit by Discount Band
- Profit Status Analysis

Purpose: Evaluate product profitability and discount patterns.

Page 3 – Regional Performance

- Sales by Region
- Profit by Region
- State-Level Performance
- Region and Category Comparison

Purpose: Compare geographical performance and identify areas requiring attention.

---

📈 7. Key Performance Indicators (KPIs)

KPI| Description
Total Sales| Overall sales value
Total Profit| Overall profit
Profit Margin %| Profit as a percentage of sales
Total Quantity| Total quantity sold
Total Records| Number of dataset rows
Average Discount %| Average discount
Loss-Making Records| Records with negative profit
Profitable Records| Records with positive profit

Important DAX Measures

Total Sales

Total Sales = SUM(Superstore[Sales])

Total Profit

Total Profit = SUM(Superstore[Profit])

Profit Margin %

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)

Total Records

Total Records = COUNTROWS(Superstore)

Loss-Making Records

Loss-Making Records =
CALCULATE(
    COUNTROWS(Superstore),
    Superstore[Profit] < 0
)

Refer to "DAX_Measures.txt" for the complete calculations.

---

🔍 8. Business Questions

This project helps answer:

1. What is the overall sales and profit performance?
2. Which categories and sub-categories generate the most profit?
3. Which records generate negative profit?
4. How do discounts relate to profitability?
5. Which customer segments contribute to sales?
6. Which regions and states perform better?
7. Where should management investigate profitability issues?

---

💡 9. Business Recommendations

- Discount Management: Evaluate discount strategies to understand their relationship with profitability.
- Product Optimization: Investigate products with high sales but low or negative profit.
- Regional Improvement: Identify geographical areas requiring performance improvements.
- Profitability Monitoring: Regularly monitor KPIs and loss-making records.
- Data-Driven Decisions: Use dashboard insights to support business planning.

Recommendations should be validated against actual dashboard findings before implementation.

---

⚠️ 10. Data Limitations

The dataset does not contain:

- Order Date – Limits time-series analysis.
- Order ID – Prevents distinct order counting.
- Customer ID – Limits customer retention analysis.
- Product Name – Limits individual product analysis.

Note: Total Records represents dataset rows, not distinct orders. Average Sales per Record should not be interpreted as Average Order Value. Discount-profit relationships do not establish causation.

---

📁 11. Repository Structure

E-COMMERCE-SALES-PROFITABILITY-INTELLIGENCE/
│
├── SampleSuperstore.csv
├── Cleaned_data.csv
├── Project_01_Superstore_Sales_Profitability.pbix
├── DAX_Measures.txt
├── Data_Dictionary.xlsx
├── Project_Report.docx
├── Executive overview..png
├── Product and discount analysis..png
├── Regional performance..png
└── README.md

---

🚀 12. How to Run the Project

Prerequisite: Microsoft Power BI Desktop.

Step 1: Clone the repository

git clone https://github.com/darshansm767/E-COMMERCE-SALES-PROFITABILITY-INTELLIGENCE.git

Step 2: Open the project folder

cd E-COMMERCE-SALES-PROFITABILITY-INTELLIGENCE

Step 3: Open "Project_01_Superstore_Sales_Profitability.pbix" in Power BI Desktop.

Step 4: Verify the CSV data source and refresh the dataset if required.

Step 5: Explore the three dashboard pages using interactive slicers and filters.

---

📚 13. Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and transformation.
- Power Query and DAX.
- Data analysis and KPI development.
- Interactive Power BI dashboard creation.
- Business performance analysis.
- Converting data into business insights and recommendations.

---

🔮 14. Future Enhancements

- Add time-based sales trend analysis.
- Integrate SQL for data processing.
- Improve dashboard drill-through functionality.
- Introduce customer-level analytics.
- Implement automated data refresh.
- Explore predictive analytics.

---

👨‍💻 15. Author

Darshan S M

MBA Student | Aspiring Data Analyst | Business Analytics Enthusiast

GitHub: https://github.com/darshansm767

Project Repository:
https://github.com/darshansm767/E-COMMERCE-SALES-PROFITABILITY-INTELLIGENCE

---

⭐ If you find this project useful, consider giving the repository a star!

Turning Data into Insights and Insights into Better Business Decisions.