# Sales Analysis Report 2020 — Power BI

## Project overview
An interactive sales dashboard built in **Microsoft Power BI Desktop**, inspired by the Kms BI tutorial *How to create beautiful Power BI dashboard* / *Sales Analysis Report 2020*.

The report is designed to explore sales and profit performance across regions, customer segments, product categories, products, and customers. It includes KPI cards, trend analysis, segment analysis, and Top 5 customer/product views.

> **Dataset note:** `sales_data_2020.csv` is a synthetic practice dataset created for this portfolio project. It is not claimed to be the original downloadable dataset from the video.

## Technology
- Microsoft Power BI Desktop
- Power Query (data import and basic cleaning)
- DAX (measures, CALCULATE, DISTINCTCOUNT, RANKX)
- CSV dataset

## Dataset
1,200 sample order records from 2020 with these fields:

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Order_Date | Order date in 2020 |
| Region | Sales region |
| Segment | Consumer, Corporate, or Home Office |
| Category | Product category |
| Product | Product name |
| Customer | Customer name |
| Quantity | Units sold |
| Unit_Price | Price per unit |
| Discount | Discount rate |
| Sales | Net sales amount |
| Profit | Estimated profit amount |

## Dashboard pages / sections
Build a one-page interactive report with:
1. **KPI cards:** Total Sales, Total Profit, Total Orders, Total Customers.
2. **Sales trend:** monthly sales by Order_Date.
3. **Sales by region:** bar or column chart.
4. **Sales by category:** donut or bar chart.
5. **Profit by segment:** clustered column chart.
6. **Top 5 customers:** ranked bar chart.
7. **Top 5 products:** ranked bar chart.
8. **Slicers:** Region, Segment, Category, and Order_Date.

Use buttons and bookmarks if you want a single-page navigation experience like the tutorial.

## How to build
1. Open Power BI Desktop.
2. Select **Home → Get data → Text/CSV** and import `sales_data_2020.csv`.
3. In Power Query, check data types:
   - `Order_Date` = Date
   - `Quantity` = Whole number
   - `Unit_Price`, `Discount`, `Sales`, `Profit` = Decimal number
4. Select **Close & Apply**.
5. In the Fields pane, select the table and create the DAX measures from `DAX_Measures.dax`.
6. Add visuals listed in the dashboard sections above.
7. Add slicers and test cross-filtering using **Format → Edit interactions**.
8. Save the Power BI report as `Sales_Analysis_Report_2020.pbix`.
9. Take a screenshot of the finished report and save it as `dashboard_screenshot.png` in this folder.

## Suggested GitHub repository structure
```text
Sales-Analysis-Report-2020/
├── README.md
├── sales_data_2020.csv
├── DAX_Measures.dax
└── dashboard_screenshot.png   # add after building the report
```

## Portfolio note
This project demonstrates data import, data modelling basics, DAX measures, ranking, interactive filtering, and business insight presentation. The `.pbix` file can be added to this repository after you build and save it in Power BI Desktop.
