# 🛒 DMart Sales Dashboard | Microsoft Excel

## 📌 Project Overview

The **DMart Sales Dashboard** is an interactive Microsoft Excel dashboard designed to analyze retail sales performance, profitability, customer behavior, regional performance, product categories, and payment preferences.

The dashboard transforms raw transaction data into meaningful business insights using **Excel formulas, Pivot Tables, Pivot Charts, and Slicers**.

The project is designed to help understand overall business performance and identify trends across different regions, categories, customer types, payment methods, months, and cities.

---

## 🎯 Project Objective

The main objective of this project is to create an interactive sales dashboard that answers important business questions such as:

* How much total sales and profit has the business generated?
* Which region generates the highest sales?
* Which product category is the most profitable?
* Which customer type contributes the most sales?
* Which payment method is most frequently used?
* Which cities generate the highest sales?
* How does sales performance change month by month?
* What is the average order value?
* What is the overall profit margin?
* How much discount has been provided?
* How do sales and profit vary across different business segments?

---

## 📂 Dataset Description

The dataset contains retail sales transaction records from a DMart store.

Each row represents an individual customer order and contains information about sales, orders, products, customers, discounts, revenue, profit, location, payment method, and delivery.

### Dataset Columns

| Column            | Description                                       |
| ----------------- | ------------------------------------------------- |
| **Order ID**      | Unique identifier for each order                  |
| **Sales**         | Total sales amount before discount                |
| **Order Date**    | Date on which the order was placed                |
| **Month**         | Month extracted from Order Date                   |
| **Region**        | Sales region such as East, West, North, and South |
| **Category**      | Product category                                  |
| **Quantity**      | Number of units sold                              |
| **Delivery Date** | Date on which the order was delivered             |
| **Customer Type** | Member, New, or Regular                           |
| **Payment Mode**  | UPI, Card, or Cash                                |
| **Discount**      | Discount amount applied to the order              |
| **Net Revenue**   | Revenue after deducting the discount              |
| **Profit**        | Profit generated from the order                   |
| **City**          | City where the order was placed                   |

---

## 🧮 Data Preparation & Calculated Columns

The dataset was prepared and analyzed using Microsoft Excel.

### Calculated Columns

**Month**

Extracted from the Order Date to enable monthly sales analysis.

**Discount**

Calculated to determine the amount deducted from the original sales value.

**Net Revenue**

Calculated as:

```text
Net Revenue = Sales - Discount
```

**Profit Margin**

Calculated as:

```text
Profit Margin = Total Profit / Total Sales × 100
```

**Average Order Value**

Calculated as:

```text
Average Order Value = Total Sales / Total Orders
```

---

## 📊 Dashboard KPIs

The dashboard contains the following key performance indicators:

* 💰 **Total Sales:** ₹39.26M
* 💵 **Total Net Revenue:** ₹35.34M
* 📈 **Total Profit:** ₹6.87M
* 🛍️ **Total Orders:** 15,345
* 📦 **Total Quantity Sold:** 76.8K units
* 🧾 **Average Order Value:** ₹2,559
* 📊 **Overall Profit Margin:** 17.5%

These KPIs provide a quick overview of the overall business performance.

---

## 📈 Dashboard Visualizations

The dashboard contains multiple charts to analyze different aspects of the business.

### 1. 📈 Monthly Sales Trend

Shows how sales change throughout the year and helps identify high-performing and low-performing months.

### 2. 📊 Sales vs Profit by Month

Compares monthly sales with profit to understand whether higher sales are also generating higher profitability.

### 3. 📊 Profit by Category

Compares profitability across different product categories.

### 4. 🥧 Sales by Customer Type

Shows the contribution of:

* New Customers
* Member Customers
* Regular Customers

### 5. 🍩 Payment Mode Distribution

Shows the percentage of customers using:

* UPI
* Card
* Cash

### 6. 📊 Sales by Region

Compares sales performance across:

* North
* South
* East
* West

### 7. 📍 Sales vs Profit by City

Compares sales and profit across different cities to identify stronger-performing locations.

---

## 🎛️ Interactive Dashboard Filters

The dashboard includes interactive Excel **Slicers** for:

* 📅 Year
* 📅 Order Month
* 🌍 Region
* 🛍️ Category
* 👥 Customer Type
* 💳 Payment Mode

These filters allow users to dynamically explore different segments of the business.

---

## 🔍 Key Business Insights

### 🌍 Regional Performance

* **North** is the highest-performing region, generating approximately **₹10.1M** in sales.
* **East** records the lowest sales among the four regions at approximately **₹9.5M**.
* Overall, sales are relatively balanced across the regions.

### 🛍️ Category Performance

* **Electronics** is the most profitable category, generating approximately **₹1.40M** in profit.
* **Grocery** generates approximately **₹1.35M** in profit.
* **Clothing** records approximately **₹1.34M** in profit.
* Profit is relatively evenly distributed across the product categories.

### 👥 Customer Type

Sales contribution is fairly balanced across customer types:

* **New Customers:** ~34%
* **Member Customers:** ~33%
* **Regular Customers:** ~33%

This indicates that no single customer segment dominates overall sales.

### 💳 Payment Mode

Payment methods are also distributed relatively evenly:

* **UPI:** ~34%
* **Card:** ~33%
* **Cash:** ~33%

UPI is the most-used payment method, although the difference between payment methods is small.

### 📅 Monthly Sales Performance

* Sales fluctuate throughout the year.
* **January** is one of the strongest months at approximately **₹3.47M**.
* **April** records the lowest sales at approximately **₹3.12M**.
* Sales recover after April, with stronger performance during **July, September, and October**.

### 🏙️ City Performance

* Sales are relatively close across the six cities.
* **Chennai and Delhi** are among the stronger-performing cities.
* **Pune** records the lowest sales among the cities shown.
* Profit generally follows a similar pattern to sales.

---

## ❓ Business Questions Answered

The dashboard answers the following questions:

1. What are the total sales and total profit?
2. What is the total net revenue after discounts?
3. Which region generates the highest sales?
4. Which category is the most profitable?
5. Which customer type contributes the most sales?
6. Which payment mode is used the most?
7. Which cities generate the highest sales?
8. How do sales change month by month?
9. What is the average order value?
10. What is the overall profit margin?
11. How much discount has been provided?
12. How do sales and profit vary across regions, categories, months, and cities?

---

## 🛠️ Tools & Technologies

* **Microsoft Excel**
* Excel Formulas
* Pivot Tables
* Pivot Charts
* Slicers
* Data Cleaning
* Data Transformation
* Dashboard Design
* Data Analysis

---

## 📁 Project Structure

```text
DMart-Sales-Dashboard/
│
├── 📊 DMart Sales Dashboard.xlsx
├── 📄 README.md
└── 🖼️ DMart Dashboard.png
```

---

## 📸 Dashboard Preview

> Add your final dashboard screenshot here.

```text
DMart Sales Dashboard
```

---

## 💡 Key Takeaways

The analysis shows that DMart generated **₹39.26M in total sales**, **₹35.34M in net revenue**, and **₹6.87M in profit**, resulting in an overall **17.5% profit margin**.

Regional performance is relatively balanced, while **Electronics** is the strongest category in terms of profit. Customer types and payment methods are also distributed fairly evenly.

The dashboard provides a consolidated view of sales, profitability, customer behavior, regional performance, category performance, and monthly trends.

---

## 🚀 Conclusion

The **DMart Sales Dashboard** demonstrates how Microsoft Excel can be used to transform raw retail transaction data into an interactive business intelligence dashboard.

By combining **data cleaning, Excel formulas, Pivot Tables, Pivot Charts, and Slicers**, the project provides an easy-to-use platform for monitoring business performance and discovering actionable insights.

This project demonstrates practical skills in:

**Data Cleaning → Data Analysis → Excel Formulas → Pivot Tables → Data Visualization → Dashboard Development → Business Insights**

---

## 👨‍💻 Author

**Piyush Londhe**

Aspiring Data Analyst | Data Science Enthusiast

**Skills:** Microsoft Excel • Data Analysis • Tableau • Data Visualization
