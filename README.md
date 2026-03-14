# Zepto Data Analytics - Power BI Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Power BI-F2C811?style=for-the-badge&logo=power-bi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/MS Elevate-AICTE Internship-blue?style=for-the-badge" alt="MS Elevate">
  <img src="https://img.shields.io/badge/Data Analytics-Quick Commerce-green?style=for-the-badge" alt="Data Analytics">
</p>

> An interactive Power BI dashboard analyzing Zepto's quick commerce data to derive actionable business insights.

---

## 📊 Project Overview

This project was developed as part of the **MS Elevate AICTE Internship** program. It transforms raw Zepto data into meaningful, visual insights through an interactive Power BI dashboard, enabling stakeholders to make data-driven decisions efficiently.

---

## 🎯 Problem Statement

Zepto, as a leading quick commerce platform, generates massive amounts of data daily — including customer information, order details, product performance, and delivery metrics. However, this data exists in raw, unstructured formats across multiple Excel files, making it difficult for business stakeholders to analyze sales patterns, track customer metrics, evaluate store performance, and make data-driven decisions efficiently.

---

## 💡 Proposed Solution

A comprehensive **Power BI Dashboard** that transforms fragmented Zepto data into a unified, interactive analytics platform.

### Key Features

- ✅ **Centralized Data View** - Integrate data from multiple Excel sources
- ✅ **Interactive Visualizations** - Dynamic charts with drill-down capabilities
- ✅ **KPI Dashboard** - Real-time monitoring of business metrics
- ✅ **Sales Analytics** - Revenue analysis across cities
- ✅ **Customer Insights** - User behavior and order pattern analysis
- ✅ **Store Performance Tracking** - Comparative store metrics
- ✅ **Product Analytics** - Popular products and profitability analysis

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| **Power BI Desktop** | Data visualization and dashboard creation |
| **Power Query** | ETL (Extract, Transform, Load) |
| **DAX Expressions** | Calculated measures and KPIs |
| **Microsoft Excel** | Data sources |

---

## 📁 Data Sources

The project uses five interconnected Excel files:

| Table | Description |
|-------|-------------|
| `users` | Customer information and demographics |
| `restaurant` | Store details and location |
| `menu` | Product catalog with pricing |
| `orders` | Transaction data (sales amount, quantity) |
| `orders_type` | Order type categorization |

---

## 📐 Data Model

The project implements a **Star Schema** design:

```
Excel Files → Power Query (ETL) → Data Model (Star Schema) → DAX Measures → Power BI Dashboard
```

---

## 📈 Key Metrics (DAX Measures)

### 1. Average Order Value (AOV)
```DAX
Avg_Order_Value = 
DIVIDE(
    SUM('orders'[sales_amount]), 
    SUM('orders'[sales_qty]), 
    0
)
```

### 2. Distinct Users Count
```DAX
Distinct Users Count = DISTINCTCOUNT('orders'[user_id])
```

### 3. Total Sales Amount
```DAX
Total_sales_amount = SUM(orders[sales_amount])
```

### 4. Top Sales by City
```DAX
Top Sales = 
VAR RankValue = RANKX(ALL(restaurant[city]), [Total_sales_amount], , DESC)
VAR SelectedRank = SELECTEDVALUE(RankTable[No]) 
RETURN
IF(
    RankValue <= SelectedRank, 
    [Total_sales_amount], 
    BLANK()
)
```

### 5. Restaurant Ratings
```DAX
Rating = COUNT(restaurant[rating])
```

---

## 🖥️ Dashboard Highlights

The Power BI dashboard provides:

1. **Sales Overview** - Total revenue, AOV, and sales trends
2. **Geographic Analysis** - City-wise sales performance
3. **Customer Metrics** - Unique user count and order patterns
4. **Store Analytics** - Performance comparison and delivery metrics
5. **Product Insights** - Popular items and profitability analysis

---

## 🏆 Key Achievements

- Built a comprehensive Power BI dashboard with 5+ key metrics
- Enabled city-wise sales performance tracking
- Provided customer behavior insights through distinct user counting
- Created interactive visualizations for stakeholder decision-making
- Demonstrated proficiency in Power BI, DAX, and data modeling

---

## 🔮 Future Scope

- Integration with live databases for real-time data updates
- Advanced DAX calculations for complex business metrics
- Geographic heatmaps and enhanced visualizations
- RFM (Recency, Frequency, Monetary) customer segmentation
- Mobile-optimized responsive dashboards
- Automated scheduled data refresh

---

## 📚 References

- [Microsoft Power BI Documentation](https://docs.microsoft.com/power-bi/)
- [DAX Guide - Data Analysis Expressions](https://dax.guide/)
- [Power Query M Language](https://docs.microsoft.com/power-query/)

---

## 👤 Author

**Harshil Patel**

- 📊 Domain: Power BI Data Analytics Dashboard with dataset of Zepto 


---

<p align="center">
  <strong>Made with ❤️ during Project Work</strong>
</p>
