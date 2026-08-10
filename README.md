# 📊 Online Retail Sales Analytics Dashboard

A professional **Tableau business intelligence dashboard** built to analyze online retail performance through revenue trends, product performance, customer contribution, and geographic distribution.  
This project turns raw transaction data into an interactive, presentation-ready dashboard that helps stakeholders quickly understand **what is selling, where it is selling, when it is selling, and who is buying**.

---

## 1. Project Overview

This dashboard was created to provide a complete view of an online retail business using a structured and visually clean analytics layout. The objective was not only to build charts, but to design a dashboard that looks like something a real business team could use during a performance review or management presentation.

The dashboard answers core business questions such as:

- How much revenue is the business generating?
- Which months perform best?
- Which products contribute the most revenue?
- Which products are purchased in the highest quantity?
- Which countries drive the highest sales?
- Which customers are the most valuable?
- What is the average order value?
- Is there a visible relationship between price and quantity sold?

The final result is a **portfolio-ready Tableau dashboard** with KPIs, trend analysis, product analysis, customer analysis, and geographic insights in one place.

---

## 2. Business Objective

The purpose of this project is to transform retail transaction data into actionable insight.  
Rather than looking at raw rows of invoices and product records, the dashboard allows the user to quickly spot patterns such as:

- growth and decline in revenue across months
- top-performing products by revenue and quantity
- revenue concentration by country
- high-value customers
- pricing and demand behavior
- average order performance

This makes the dashboard useful for:

- business reporting
- sales performance review
- strategic decision-making
- retail analysis
- interview and portfolio demonstration

---

## 3. Dashboard Features

### KPI Summary Cards
The top section of the dashboard contains four high-level indicators:

- **Total Revenue**
- **Total Orders**
- **Total Customers**
- **Average Order Value**

These cards provide an instant snapshot of business performance without requiring the viewer to inspect each chart individually.

### Monthly Revenue Trend
A line chart that shows how revenue changes over the selected year month by month.  
This helps identify:

- peak revenue months
- seasonal fluctuations
- slow periods
- year-end growth patterns

### Top Products by Revenue
A ranked bar chart showing which products generate the most revenue.  
This is useful for identifying the strongest sales drivers in the catalog.

### Revenue by Country
A world map visualization showing revenue distribution geographically.  
This reveals which regions contribute the most to sales.

### Price vs Quantity
A scatter plot used to analyze the relationship between price and quantity sold.  
It helps highlight:

- product demand behavior
- outlier items
- high-volume low-price items
- low-volume high-price items

### Top Customers
A customer-level revenue view highlighting the highest contributing customers in the dataset.

### Top Products by Quantity
A quantity-based ranking that shows which products are sold most frequently, regardless of revenue.

### Interactive Filters
The dashboard includes two main filters at the top:

- **Year**
- **Country**

These allow the user to instantly refine the analysis and compare sales by time period or region.

---

## 4. Dataset Used

This project is based on an online retail transaction dataset containing fields such as:

- `Invoice`
- `InvoiceDate`
- `Customer ID`
- `Country`
- `Description`
- `StockCode`
- `Price`
- `Quantity`
- `Revenue`

The data structure supports analysis across multiple dimensions:

- time
- product
- geography
- customer behavior
- pricing and quantity patterns

---

## 5. Key Calculations

### Total Revenue
Calculated as the sum of the revenue field.

### Total Orders
Calculated using the distinct count of invoices.

### Total Customers
Calculated using the distinct count of customer IDs.

### Average Order Value
Calculated using:

```text
SUM(Revenue) / COUNTD(Invoice)
