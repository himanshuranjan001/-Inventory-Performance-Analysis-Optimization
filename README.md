# Inventory Performance Analysis & Optimization

## 📌 Project Overview

This project analyzes sales and demand data to derive inventory-related insights and demonstrate inventory optimization techniques using Python.

Using the Walmart Sales Dataset, the project evaluates product demand and revenue performance and applies key inventory management concepts such as **ABC Analysis, Economic Order Quantity (EOQ), Safety Stock, Reorder Point (ROP), and Inventory Turnover Ratio**.

The objective is to demonstrate how sales data can be transformed into actionable insights to support inventory planning and data-driven supply chain decisions.

---

## 🎯 Objectives

- Analyze product demand and revenue performance.
- Identify high-demand and high-revenue product categories.
- Perform ABC Analysis based on revenue contribution.
- Calculate Economic Order Quantity (EOQ).
- Estimate Safety Stock levels.
- Calculate Reorder Points (ROP).
- Analyze Inventory Turnover Ratio.
- Visualize key inventory performance metrics.

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 Dataset

The project uses the **Walmart Sales Dataset**, containing sales transaction data across different product lines.

Key variables used in the analysis include:

- Product Line
- Quantity
- Unit Price
- Total Sales
- Date
- Cost of Goods Sold (COGS)
- Gross Income

> **Note:** Since the dataset is primarily a sales dataset and does not contain actual inventory levels, supplier lead times, ordering costs, or holding costs, reasonable assumptions were used to demonstrate inventory optimization techniques.

---

## 🔄 Project Workflow

### 1. Data Cleaning & Preparation

- Checked for missing values.
- Checked and removed duplicate records.
- Converted the Date column into datetime format.
- Created additional date-related features such as Month, Day, and Year.

### 2. Demand Analysis

Analyzed the total quantity sold across different product lines to identify high-demand and low-demand categories.

### 3. Revenue Analysis

Evaluated revenue contribution by product line to identify the categories generating the highest sales value.

### 4. ABC Analysis

Products were classified based on their cumulative revenue contribution:

- **A Category:** High-value products contributing the majority of revenue.
- **B Category:** Medium-value products.
- **C Category:** Lower-value products contributing a smaller percentage of revenue.

### 5. Inventory Turnover Analysis

The Inventory Turnover Ratio was estimated using Cost of Goods Sold and average inventory assumptions.

### 6. Safety Stock Calculation

Safety Stock was calculated using demand variability and lead time assumptions to reduce the risk of stockouts.

### 7. Reorder Point Calculation

The Reorder Point was calculated to determine when inventory should be replenished.

**ROP = (Average Daily Demand × Lead Time) + Safety Stock**

### 8. Economic Order Quantity

EOQ was calculated to determine an optimal order quantity that balances ordering and holding costs.

---

## 📈 Key Metrics Calculated

- Total Revenue
- Total Quantity Sold
- Average Order Value
- Gross Income
- Product Demand
- Revenue Contribution
- ABC Category
- Inventory Turnover Ratio
- Safety Stock
- Reorder Point
- Economic Order Quantity (EOQ)

---

## ⚙️ Assumptions Used

Since certain inventory-specific variables were unavailable in the dataset, the following assumptions were used:

| Parameter | Assumption |
|---|---:|
| Lead Time | 7 Days |
| Service Level | 95% |
| Z-Score | 1.65 |
| Ordering Cost | 50 |
| Holding Cost per Unit | 5 |

These assumptions are used for analytical demonstration purposes.

---

## 📊 Visualizations

The project includes visual analysis of:

- Revenue by Product Line
- Demand by Product Line
- Economic Order Quantity (EOQ)
- Inventory Turnover Ratio
- ABC Classification

---

## 💡 Business Value

This analysis can help businesses:

- Identify high-priority products.
- Understand demand patterns.
- Prioritize inventory using ABC Analysis.
- Reduce the risk of stockouts using Safety Stock.
- Determine appropriate inventory replenishment levels.
- Optimize order quantities using EOQ.
- Support data-driven inventory and supply chain decisions.

---

## 📁 Project Structure

```text
Inventory-Performance-Analysis-Optimization/
│
├── Inventory_Performance_Analysis_and_Optimization.ipynb
├── WalmartSalesData.csv
├── Final_Inventory_Optimization_Report.csv
├── README.md
└── requirements.txt
