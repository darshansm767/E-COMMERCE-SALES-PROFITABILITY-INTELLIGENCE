# Project 01 – Superstore
## E-commerce Sales & Profitability Intelligence (Power BI)

### Project overview
This portfolio project uses `SampleSuperstore.csv` to build an interactive Power BI report for exploring sales, profit, quantity, discounting and loss-making records across product categories, customer segments, shipping modes and US geographic regions/states.

### Objectives
- Summarise sales, profit, quantity and profit margin.
- Compare performance by Category and Sub-Category.
- Compare performance by Region, State and Segment.
- Explore how profit varies across discount bands.
- Quantify loss-making records and their share of all records.
- Demonstrate Power Query, DAX, report design, slicers, synced filters and bookmark-based reset behaviour.

### Dataset
- Source: `01_Raw_Data/SampleSuperstore.csv`
- Inspected size: 9,994 rows × 13 columns.
- Fields: Ship Mode, Segment, Country, City, State, Postal Code, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit.
- The inspected source had no missing values across these fields, 17 exact duplicate rows and 1,871 rows with negative Profit.

### Important data limitations
- No Order Date: monthly, quarterly, annual and year-over-year analysis is not supported.
- No Order ID: row counts must not be described as distinct order counts; Average Sales per Record is not Average Order Value.
- No Customer ID: customer-level retention and repeat-purchase analysis is not supported.
- No Product Name: analysis is limited to Category and Sub-Category.
- Currency is not explicitly documented in the CSV. Confirm the currency before assigning a currency symbol.
- The 17 exact duplicate rows are flagged for review and should not be removed automatically without confirmation, because no transaction identifier is available to prove they are erroneous.

### Report pages
1. **Executive Overview** – KPI cards for Total Sales, Total Profit, Profit Margin % and Total Quantity; sales by Category; profit by Region; sales by Segment; slicers.
2. **Product & Discount Analysis** – sales and profit by Sub-Category; Profit Status; Discount versus Profit; profit by Discount Band; Category/Sub-Category matrix.
3. **Regional Performance** – sales and profit by Region and State; Region-by-Category comparison; optional map if geographic matching is validated.

### Folder structure
```text
Project_01_Superstore/
├── 01_Raw_Data/
│   └── SampleSuperstore.csv
├── 02_Cleaned_Data/
├── 03_PowerBI_File/
│   └── Project_01_Superstore.pbix
├── 04_Screenshots/
│   ├── Executive_Overview.png
│   ├── Product_Discount_Analysis.png
│   └── Regional_Performance.png
└── 05_Documentation/
    ├── Project_Report.docx
    ├── DAX_Measures.txt
    ├── Data_Dictionary.xlsx
    └── README.md
```

### How to open
1. Open `03_PowerBI_File/Project_01_Superstore.pbix` in Power BI Desktop.
2. If Power BI requests the source file, point it to `01_Raw_Data/SampleSuperstore.csv` (or the approved cleaned file if the query was intentionally configured to use it).
3. Select **Refresh** and check for source or transformation errors.
4. Review each report page and test all slicers.
5. Test the Reset Filters bookmark button on every page. In Power BI Desktop, use Ctrl+click to activate a button.
6. Check that the values reconcile with the source data before sharing.

### Documentation
- `Project_Report.docx` explains the business problem, objectives, dataset, data preparation, model, report pages, limitations, QA and a template for evidence-based findings.
- `DAX_Measures.txt` contains the DAX measures and calculated columns used in the project.
- `Data_Dictionary.xlsx` describes every source field and summarises the inspected dataset profile.

### Findings and recommendations
Populate the findings section in the project report only after validating the final dashboard values. Do not invent category, sub-category, state or discount conclusions. Distinguish observed association from causation.

### Tools
- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Word / Excel for supporting documentation

### Project status
Documentation starter pack prepared. Update the report's findings and recommendations after the final dashboard has been built, validated and captured.
