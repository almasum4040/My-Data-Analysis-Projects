# 📊 Sales Performance & Business Intelligence Dashboard

### An Interactive Power BI Report for Sales, Profit, Returns, and Customer Analysis

---

## 📌 Project Overview

This project is an interactive Business Intelligence report developed in Microsoft Power BI. The report brings together sales, profit, returns, product, customer, territory, and calendar information to provide a consolidated view of business performance.

The Power BI report is organized into three pages — **Home**, **Map**, and **Customer**. It includes KPI cards, charts, a map visual, a customer order history table, and report filters.

The report also includes time-based performance measures for month-over-month (MoM) and year-over-year (YoY) comparisons, along with previous-year values for sales, profit, and returns.

## 🎯 Project Objectives

- Monitor sales, profit, and returns through KPI cards.
- Review month-over-month and year-over-year performance changes.
- Compare current performance with previous-year results.
- Explore sales and profit across selected business dimensions.
- Review the top 10 loyal customers using order and performance metrics.
- Explore geographical information through a map page.
- Review customer order history on a dedicated customer page.
- Provide report filters for interactive exploration.

## 🧰 Tools & Technologies

- **Microsoft Power BI Desktop** — Report development and interactive data visualization.
- **DAX (Data Analysis Expressions)** — Business measures and time-based performance calculations.
- **Power Query / Data Model** — Data preparation and model organization within the Power BI solution.
- **Power BI Visuals** — KPI cards, column charts, line charts, map, tables, and slicers.

## 🗂️ Data Model Overview

The Power BI model contains the following tables:

| Table | Role in the Report |
|---|---|
| `SalesData` | Sales transaction data |
| `ReturnsData` | Product return data |
| `Product` | Product information |
| `Categories Lookup` | Product category lookup |
| `Subcategories Lookup` | Product subcategory lookup |
| `Customer Lookup` | Customer information |
| `Territory Lookup` | Sales territory and geographical lookup |
| `CalendarLookup` | Calendar and date information |
| `_All Calculation` | Calculation table |
| `KPI Parameter` | KPI field parameter used in the report |
| `Location Parameter` | Location parameter used in the report |

## 📊 Report Pages & Features

### 1. Home — Executive Performance Overview

The Home page provides a consolidated view of the key business performance indicators.

**KPI cards include:**

- Total Sales
- Month-over-Month Sales Growth %
- Year-over-Year Sales Growth %
- Previous Year Sales
- Total Profit
- Month-over-Month Profit Growth %
- Year-over-Year Profit Growth %
- Previous Year Profit
- Total Returns
- Return Rate %
- Year-over-Year Returns Growth %
- Previous Year Returns

**Visual analysis included:**

- Sales analysis by Education Level.
- Profit trend over time using a line chart.
- Profit analysis by Gender.
- Top 10 Loyal Customer table, including Total Orders, Total Sales, and Total Profit.

**Interactive filters:**

- Year
- Month Name
- Category Name
- Product Name
- KPI Parameter

These filters help users explore the report by selected time periods, product categories, products, and KPI selections.

### 2. Map — Geographical View

The Map page provides a dedicated geographical view through a map visual.

The page also includes additional slicer controls and report navigation to support geographical exploration within the report.

### 3. Customer — Customer Order History

The Customer page provides a dedicated customer-level view through a table titled **Customer Order History**.

It includes four slicer controls to support focused customer analysis and filtering of the displayed order history.

## 📐 DAX Measures & KPI Framework

The report uses DAX measures for sales, profit, returns, order activity, and time-based comparisons.

The measures referenced by the report visuals include:

| Measure | Purpose |
|---|---|
| `Total Sales` | Sales performance KPI |
| `MOM Sales Growth %` | Month-over-month sales growth |
| `YOY Sales Growth %` | Year-over-year sales growth |
| `Previous Year Sales` | Previous-year sales comparison |
| `Total Profit` | Profit performance KPI |
| `MOM Profit Growth %` | Month-over-month profit growth |
| `YOY Profit Growth %` | Year-over-year profit growth |
| `Previous Year Profit` | Previous-year profit comparison |
| `Total Returns` | Returns KPI |
| `Return Rate %` | Returns rate KPI |
| `YOY Returns Growth %` | Year-over-year returns growth |
| `Previous Year Returns` | Previous-year returns comparison |
| `Total Orders` | Customer order activity |

The report also uses KPI and location parameter tables as part of its interactive report design.

## 🔎 Interactive Reporting

The report includes slicers, parameter-based selection, and page navigation to make it easier to explore the available information.

Users can:

- Filter the Home page by year and month.
- Focus on a selected product category or product.
- Change the KPI selection where the parameter control is available.
- Explore the dedicated Map page.
- Navigate to the Customer page to review customer order history.

The available controls and visuals are part of the Power BI report.

## 💼 Business Value

The report is structured to support several business review activities:

- **Performance monitoring:** Review sales, profit, and returns KPIs in one place.
- **Trend evaluation:** Compare month-over-month and year-over-year performance.
- **Profitability review:** Explore profit trends and profit distribution across selected dimensions.
- **Customer review:** Examine the top 10 loyal customers and customer order history.
- **Product performance review:** Filter the report by product category and product.
- **Geographical exploration:** Use the map page to explore geographical information.
- **Management reporting:** Use a consolidated report layout to support business performance discussions.

## ▶️ How to Use the Report

1. Download `Final Dashboard.pbix` from this repository.
2. Open the file in Microsoft Power BI Desktop.
3. Select the **Home** page to review the main KPIs and performance visuals.
4. Use the available slicers and KPI parameter control to explore the report.
5. Select the **Map** page to view the geographical visual.
6. Select the **Customer** page to review the Customer Order History table.
7. Use the report navigation to move between pages.

## 📁 Repository Contents

| File | Description |
|---|---|
| `README.md` | Project overview, report documentation, and feature guide |
| `Final Dashboard.pbix` | Power BI report file |

## 📝 Conclusion

This Power BI project demonstrates the use of business intelligence reporting to bring sales, profit, returns, customer, product, and geographical information into an interactive report.

Through KPI cards, time-based comparison measures, analytical charts, a map visual, customer order history, and interactive filters, the report provides multiple perspectives for reviewing business performance.

The project showcases practical use of Power BI, DAX measures, data modeling, and interactive visualization for business reporting.

---

**Project:** Sales Performance & Business Intelligence Dashboard  
**Category:** Business Intelligence | Sales Analytics | Customer Analysis | Data Visualization  
**Platform:** Microsoft Power BI  
**Report Pages:** Home | Map | Customer

