# 🏦 Bank Sales & Finance Performance Dashboard  
### Tools Used: SQL | Excel | Power BI

---

## 📘 Project Overview  
This project analyzes and visualizes the sales and financial performance of a bank’s products, including **Loans, Credit Cards, Insurance, Fixed Deposits, and Mutual Funds**.  

The goal is to help management monitor **sales targets, revenue trends, product profitability, and branch performance** across regions.  
Data was **cleaned using SQL & Excel**, and an **interactive dashboard** was created in **Power BI**.

---

## 🎯 Business Problem  
Bank management needed a consolidated view to answer key questions:
- How are product sales performing against targets?
- Which branches and regions are driving the highest revenue?
- Which customer segments (Retail, HNI, Corporate) contribute most to profits?
- What are the month-on-month growth trends?

---

## 🔧 Data & Workflow  

### 1️⃣ Data Sources  
Sample dataset includes:
| Column | Description |
|---------|-------------|
| Customer_ID | Unique customer code |
| Region | North, South, East, West |
| Branch | Branch name or code |
| Product_Type | Loan, Credit Card, Insurance, FD, Mutual Fund |
| Sale_Date | Transaction date |
| Sales_Target | Target for the period |
| Sales_Achieved | Actual sales |
| Revenue | Total revenue generated |
| Profit | Profit earned |
| Customer_Segment | Retail / HNI / Corporate |

---

### 2️⃣ Data Cleaning & Preparation  

#### **SQL Cleaning**
- Removed duplicates using `ROW_NUMBER()` and `DISTINCT`.  
- Replaced NULL values in key fields using `COALESCE()` or default values.  
- Converted date formats with `CAST(Sale_Date AS DATE)`.  
- Created new KPIs such as:
  ```sql
  SELECT *,
         (Sales_Achieved / Sales_Target) * 100 AS Achievement_Percent,
         (Profit / Revenue) * 100 AS Profit_Margin
  FROM bank_sales;
