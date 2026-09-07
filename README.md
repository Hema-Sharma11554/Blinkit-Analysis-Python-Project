# Blinkit E-Commerce Analysis Dashboard

> **Blinkit - India's Last Minute App** - Sales & Performance Analytics Dashboard

This repository contains a Power BI / Tableau style dashboard analyzing Blinkit's outlet performance, item sales, and customer ratings.

![Dashboard Preview](Blinkit-E-commerce-Analysis.png)

---

### 📊 Overview
The dashboard provides a 360-degree view of Blinkit's e-commerce operations, tracking sales across different outlet types, sizes, locations, and item categories. It helps identify top-performing products, outlet establishments trends, and customer preferences based on fat content.
<img width="962" height="565" alt="Image" src="https://github.com/user-attachments/assets/9de01c32-9952-419c-8731-64843bea9950" />


### 🔑 Key KPIs

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total Sales** | **$1.20M** | Total revenue generated across all outlets |
| **Avg Sales** | **$141** | Average sales per item / transaction |
| **No Of Items** | **8523** | Total number of unique items tracked |
| **Avg Rating** | **3.9** | Average customer rating across products |

### 🎛️ Dashboard Filters
The left sidebar allows dynamic slicing:

*   **Outlet Location Type:** Tier 1, Tier 2, Tier 3
*   **Outlet Size:** Small, Medium, High
*   **Item Type:** Fruits & Vegetables, Snack Foods, Household, etc.

### 📈 Visuals Breakdown

#### 1. Outlet Establishment (Area/Line Chart)
Tracks total sales by year of outlet establishment (2011-2022).
*   **Insight:** Peak in 2018 at $205K, with a sharp drop in 2020 to $129K, likely due to external factors. Sales recovered to $131K in 2022.

#### 2. Fat Content Analysis (Donut Chart)
Shows sales split by fat content.
*   **Low Fat:** $425.36K
*   **Regular:** $776.32K
*   **Insight:** Regular fat content products drive ~65% of total sales.

#### 3. Fat by Outlet - Location Type (Stacked Bar)
*   Tier 3 leads in both Low Fat ($0.17M) and Regular ($0.31M) sales.
*   Tier 1 has the lowest contribution.

#### 4. Item Type (Horizontal Bar Chart)
Top selling categories by sales:
*   **Fruits and Vegetables:** $0.18M
*   **Snack Foods:** $0.18M
*   **Household:** $0.14M
*   Lowest: Seafood $0.01M

#### 5. Outlet Size (Donut Chart)
*   **Medium:** $444.79K (Majority)
*   **Small:** $248.99K
*   **High:** $507.90K (Label appears cut, likely $507.90K is total? Chart shows High as yellow slice)

#### 6. Outlet Location (Bar Chart)
Sales by Tier:
*   **Tier 3:** 472.13K (71.3% of outlet share)
*   **Tier 2:** 393.15K
*   **Tier 1:** 336.40K

#### 7. Outlet Type Performance (Table)
| Outlet Type | Total Sales | No Of Items | Avg Sales | Avg Rating | Item Visibility |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Grocery Store | $151.94K | 1083 | $140 | 4.0 | 0.10 |
| Supermarket Type2 | $131.48K | 928 | $142 | 4.0 | 0.06 |
| Supermarket Type1 | $787.55K | 5577 | $141 | 4.0 | 0.06 |
| Supermarket Type3 | $130.71K | 935 | $140 | 4.0 | 0.06 |

**Key Insight:** Supermarket Type1 is the dominant outlet type, contributing over $787K with 5577 items.

### 💡 Key Business Insights
1.  **Tier 3 locations are most profitable** for both sales volume and fat-content products.
2.  **Regular fat products** outperform low-fat variants significantly.
3.  **Supermarket Type1** outlets are the core revenue driver (65% of total sales).
4.  **Fruits & Snack categories** are top sellers - focus inventory here.
5.  **Item visibility is highest in Grocery Stores (0.10)** - optimization opportunity for other outlets.
6.  **Outlet growth peaked in 2018** - expansion strategy should be analyzed for that period.

### 🛠️ Tech Stack
*   **BI Tool:** Power BI / Tableau (based on visuals)
*   **Data Source:** Blinkit Sales Dataset (Excel/CSV)
*   **Data Cleaning:** DAX, Power Query, Excel
*   **Visuals:** Donut Chart, Bar Chart, Area Chart, KPI Cards

### 📁 Project Structure
```
/blinkit-analysis
├── /data
│   └── blinkit_data.csv
├── /dashboard
│   ├── Blinkit Dashboard.pbix
│   └── Blinkit-E-commerce-Analysis.png
└── README.md
```

📌 Future Improvements
- Add YoY growth calculation
- Include profitability margin analysis
- Integrate customer demographics
- Add forecast for 2023-2024

---
Author: Hemlata Sharma - Business Analyst Consultant
Dataset: Blinkit Grocery Sales Data
Year: 2026
