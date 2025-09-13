# Retail Performance Analytics Dashboard  

📊 **Interactive Business Intelligence Dashboard built in Looker Studio**  

This project showcases a **3-page analytics dashboard** designed to track retail performance across **sales, profit, channels, and promotions**. It demonstrates skills in **data modeling, SQL preparation, visualization, and business insights storytelling**.  

![Dashboard Preview](/Images/retail-performance-analytics.gif)

---

## 🚀 Key Highlights  

- Combined **SQL-based data wrangling** with **Looker Studio visualization**  
- Interactive filtering by **country, product, and channel**  
- Comparative analysis of **store vs. online vs. reseller vs. catalog** performance  
- KPI tracking for **profit margin, revenue growth, and cost distribution**  

---

## 🔄 Data Preparation (SQL Stage)  

Before creating the dashboard, the dataset was cleaned and enriched using SQL:  

- **Date Conversion**: Reformatted `Order Date` from text (`DD-MM-YYYY`) into a usable date format  
- **Calculated Fields**:  
  - `Total_Sale = Price × Order_Qty`  
  - `Cost_of_Sale = Unit_Cost × Order_Qty`  
  - `Profit = Total_Sale – Cost_of_Sale`  
- **Running Totals**: Created a cumulative `Running_Total_Sales` metric using a window function  

📷 Example SQL workspace:  

![SQL Data Prep](/Images/sql-data-prep.png)

---

## 📑 Dashboard Pages  

The dashboard provides a **comprehensive view of retail performance** for Contoso, a sample dataset. It is designed to answer key business questions such as:  

- **Business Overview**  
  - Total Sales, Profit Margin, and Cost trends  
  - Top products, categories, brands, and regions

![Business Overview](/Images/business-overview.jpg)


- **Sales Channel Summary**  
  - Performance breakdown across **Store, Online, Reseller, and Catalog** channels  
  - Regional distribution and profitability insights
  
![Sales Channel](/Images/sales-channel.jpg)


- **Sales Promotion Summary**  
  - Effectiveness of discounts and seasonal promotions  
  - Comparative profitability across campaigns and regions  

![Sales Promotion](/Images/sales-promotion.jpg) 

---

## 🔗 Live Report  

The **interactive dashboard** can be accessed here:  
👉 [View Dashboard in Looker Studio](https://lookerstudio.google.com/reporting/8bdff169-cdbf-420d-8c0e-dbc12367771f)  

NOTE: *Make sure you login to your google account to access data properly. Anonymous access will not load the underlying data.*


*Preview the dashboard without login as PDF here*
  
➡️ [Retail_Performance_Analytics.pdf](/Retail_Performance_Analytics.pdf) 

---
---
