# 📊 Superstore Sales Analysis Dashboard | Microsoft Excel

## 1. Project Overview


This project focuses on analyzing Superstore sales data to understand business performance, customer purchasing behaviour, product performance, and regional profitability.

I developed an interactive Excel dashboard to transform raw transactional data into meaningful business insights. The dashboard enables users to monitor key performance indicators (KPIs), compare sales and profit across different dimensions, and identify business growth opportunities.

**Project Type:** Data Analysis & Business Intelligence  
**Tool:** Microsoft Excel  
**Dataset:** Superstore Sales Dataset  
**Records:** 9,994  
**Columns:** 21

---

## 2. Business Objectives

The main objective of this project is to answer important business questions:

- How much revenue and profit is the business generating?
- Which product category contributes the highest sales?
- Which customer segment generates the most revenue?
- Which region has the highest profit margin?
- Which subcategories contribute the most to overall sales?
- Who are the top-performing customers?
- How do sales and profit change over time?
- How can management identify opportunities to improve profitability?

---

## 3. Dataset Understanding

Before developing the dashboard, I performed an initial examination of the dataset to understand its structure, columns, business meaning, and unique values.

The dataset contains **9,994 records and 21 columns**, covering order information, customer details, geographical information, product details, and financial measures.

### Dataset Structure

| Column Name | Description | Unique Values |
|---|---|---:|
| Row ID | Unique record identifier | 9,994 |
| Order ID | Order reference number | 5,009 |
| Order Date | Date when order was placed | — |
| Ship Date | Date when order was shipped | — |
| Ship Mode | Shipping method | 4 |
| Customer ID | Unique customer identifier | 793 |
| Customer Name | Customer name | — |
| Segment | Customer segment | 3 |
| Country | Country of order | 1 |
| City | City of order | 531 |
| State | State of order | 49 |
| Postal Code | Postal code of location | — |
| Region | Geographical region | 4 |
| Product ID | Unique product identifier | 1,862 |
| Category | Main product category | 3 |
| Sub-Category | Product subcategory | 17 |
| Product Name | Product name | 1,850 |
| Sales | Sales amount | — |
| Quantity | Units ordered | — |
| Discount | Discount applied | — |
| Profit | Profit generated | — |

*Note: A dash indicates that the unique-value count was not provided in the initial dataset summary.*

### Understanding the Dataset

The dataset can be divided into five major groups:

**1. Order Information**
- Row ID
- Order ID
- Order Date
- Ship Date
- Ship Mode

**2. Customer Information**
- Customer ID
- Customer Name
- Segment

**3. Geographical Information**
- Country
- City
- State
- Postal Code
- Region

**4. Product Information**
- Product ID
- Category
- Sub-Category
- Product Name

**5. Financial Information**
- Sales
- Quantity
- Discount
- Profit

### Initial Observations

- The dataset contains 9,994 records but only 5,009 unique Order IDs.
- Customers can place multiple orders, with 793 unique Customer IDs.
- There are 3 product categories and 17 subcategories.
- The business operates across 4 geographical regions.
- There are 1,862 unique Product IDs and 1,850 unique Product Names.

**Important:** Multiple Order IDs across rows are expected in transaction-level data because one order can contain multiple products. They should not automatically be treated as duplicate records.

---
# Super_Store_Analysis_Dashboard
![Super_Store_Analysis_Dashboard](https://github.com/stushailesh/Superstore-Sales-Analysis-Dashboard-Microsoft-Excel/blob/main/Super_Store_Data_Analysis.png)

## 4. Dashboard KPIs

The dashboard provides seven key performance indicators to give management a quick overview of business performance.

| KPI | Value |
|---|---:|
| Total Sales | $2,297K |
| Total Orders | 5,009 |
| Total Records | 9,994 |
| Total Profit | $286K |
| Total Customers | 793 |
| Average Order Value | $458.61 |
| Profit Margin | 12% |

These KPIs help management monitor revenue, profitability, customer activity, and overall business performance.

---

## 5. Dashboard Features & Visual Analysis

### 1. Sales and Profit Analysis by Category

This chart compares sales and profit across three major product categories:

- Furniture
- Office Supplies
- Technology

**Key Insight:**
Technology generates the highest sales, approximately $836K, followed by Furniture at $742K and Office Supplies at $719K.

Office Supplies generates approximately $122K in profit, while Technology generates approximately $145K.

This comparison helps identify categories contributing to both revenue and profitability.

### 2. Sales Contribution by Customer Segment

The pie chart shows the percentage contribution of different customer segments.

| Customer Segment | Sales Contribution |
|---|---:|
| Consumer | 50% |
| Corporate | 31% |
| Home Office | 19% |

**Key Insight:**
The Consumer segment contributes half of the overall sales, making it the largest customer segment.

This indicates an opportunity to strengthen customer retention and marketing strategies in the Consumer segment.

### 3. Profit Margin by Region

The doughnut chart compares profit margin across four geographical regions.

| Region | Profit Margin |
|---|---:|
| Central | 16% |
| East | 28% |
| South | 25% |
| West | 31% |

**Key Insight:**
The West region records the highest profit margin at 31%, followed by East at 28%.

The Central region has the lowest profit margin at 16%, indicating an opportunity to investigate discounting, product mix, and operating performance.

### 4. Top 5 Subcategories by Sales

This horizontal bar chart identifies the five leading product subcategories based on sales.

- Phones
- Chairs
- Storage
- Tables
- Binders

**Key Insight:**
Phones and Chairs are the leading subcategories by sales.

This analysis helps identify high-demand product groups and supports inventory and sales planning.

### 5. Top 5 Customers by Sales

This chart highlights the five highest-value customers based on total sales.

The dashboard identifies:

- Sean Miller
- Tamara Chand
- Raymond Buch
- Tom Ashbrook
- Adrian Barton

**Key Insight:**
Customer-level analysis helps management identify high-value customers and develop targeted retention and relationship management strategies.

### 6. Monthly Sales and Profit Analysis

The line chart compares monthly sales and profit trends.

**Key Insight:**
The chart helps identify fluctuations in monthly revenue and profitability, allowing management to observe seasonal patterns and investigate months with significant changes.

---

## 6. Interactive Dashboard Features

To make the dashboard dynamic and user-friendly, I implemented Excel Slicers.

Users can filter the entire dashboard using:

- **Category:** Furniture, Office Supplies, Technology
- **Segment:** Consumer, Corporate, Home Office
- **Ship Mode:** First Class, Same Day, Second Class, Standard Class
- **State:** Individual state-level filtering

These interactive filters allow users to explore business performance from different perspectives without manually changing the underlying data.

---

## 7. Key Business Insights

Based on the dashboard analysis:

1. **Technology leads in sales:** Technology contributes approximately $836K in sales.
2. **Consumer is the largest segment:** It contributes 50% of total sales.
3. **West leads in profitability:** The West region has the highest profit margin at 31%.
4. **Product performance:** Phones and Chairs are among the top-performing subcategories.
5. **Customer analysis:** The dashboard identifies the top five customers based on sales.
6. **Performance monitoring:** Monthly sales and profit trends provide visibility into business fluctuations.

These insights can help management make informed decisions related to product strategy, customer retention, regional performance, and profitability.

---

## 8. Tools & Technical Skills Used

| Tool / Feature | Application |
|---|---|
| Microsoft Excel | Dashboard development |
| Pivot Tables | Data summarization and aggregation |
| Pivot Charts | Data visualization |
| Slicers | Interactive dashboard filtering |
| Excel Formulas | KPI calculations |
| Data Analysis | Business performance evaluation |
| Data Visualization | Communicating business insights |

---

## 9. Project Conclusion

This project demonstrates how Microsoft Excel can be used to convert raw transactional data into an interactive business intelligence dashboard.

By analyzing sales, profit, customer segments, geographical performance, and product categories, the dashboard provides a consolidated view of business performance.

The project strengthened my practical understanding of data analysis, Pivot Tables, Pivot Charts, interactive slicers, KPI reporting, and business storytelling.

**The ultimate goal was not just to create charts, but to transform business data into meaningful insights that support better decision-making.**

---

## 10. Project Files

- `Superstore_Dashboard.xlsx` – Interactive Excel dashboard
- `Dashboard_Screenshot.png` – Dashboard preview
- `README.md` – Project documentation

---

**Author:** Shailesh Kumar Maurya  
**Project:** Superstore Sales Analysis Dashboard  
**Technology:** Microsoft Excel

#Excel #DataAnalytics #DataVisualization #BusinessIntelligence #MISAnalyst
