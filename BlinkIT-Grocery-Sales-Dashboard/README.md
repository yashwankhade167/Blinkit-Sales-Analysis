# 🛒 BlinkIT Grocery Sales Dashboard

An interactive Power BI dashboard built on BlinkIT's grocery sales dataset, analyzing sales performance across outlets, item categories, and store attributes to surface actionable business insights.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

---

## 📌 Project Overview

This project analyzes sales data from BlinkIT (a grocery delivery platform) to understand what drives sales performance — item characteristics, outlet type, location tier, and store size — and presents the findings as an interactive Power BI dashboard.

**Goal:** Help stakeholders quickly identify top-performing outlets and item categories, spot underperforming segments, and make data-informed decisions on inventory and outlet strategy.

---

## 📂 Repository Structure

```
BlinkIT-Grocery-Sales-Dashboard/
├── data/
│   └── BlinkIT_Grocery_Data_Excel.xlsx   # Raw dataset (source of truth)
├── powerbi/
│   └── blinkit.pbix                      # Power BI dashboard file
├── assets/
│   └── (dashboard screenshots go here)
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🧾 Dataset

The dataset contains **8,523 records** across **12 columns**, covering item-level and outlet-level attributes:

| Column | Description |
|---|---|
| Item Identifier | Unique product ID |
| Item Type | Product category (16 unique types — e.g. Fruits & Vegetables, Snack Foods, Dairy) |
| Item Fat Content | Low Fat / Regular |
| Item Weight | Weight of the item |
| Item Visibility | Display/shelf visibility percentage |
| Sales | Sales amount generated |
| Rating | Customer rating |
| Outlet Identifier | Unique outlet ID (10 outlets) |
| Outlet Establishment Year | Year the outlet was set up (2011–2022) |
| Outlet Size | Small / Medium / High |
| Outlet Location Type | Tier 1 / Tier 2 / Tier 3 city |
| Outlet Type | Grocery Store / Supermarket Type 1, 2, 3 |

**Total Sales (dataset):** ≈ ₹12,01,681

---

## 📊 Dashboard Highlights

The Power BI report (`powerbi/blinkit.pbix`) includes:

- **KPI cards** — Total Sales, Average Sales, Number of Items, Average Rating
- **Sales by Outlet** — comparison across all 10 outlets
- **Sales by Item Type** — top and bottom performing categories
- **Sales by Outlet Type & Location Tier** — Tier 1/2/3 and store-format performance
- **Sales by Outlet Size** — Small vs Medium vs High outlets
- **Fat Content vs Sales** trend
- **Outlet Establishment Year** trend analysis

> 📸 Add dashboard screenshots to the `assets/` folder and reference them here, e.g.:
> `![Dashboard Overview](assets/dashboard-overview.png)`

---

## 🛠️ Tools & Tech Stack

- **Power BI Desktop** — dashboard design, DAX measures, data modeling
- **Microsoft Excel** — raw data storage and preprocessing
- **DAX** — calculated measures and KPIs

---

## 🚀 How to Use

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/BlinkIT-Grocery-Sales-Dashboard.git
   ```
2. Open `powerbi/blinkit.pbix` in **Power BI Desktop**.
3. If prompted, point the data source to `data/BlinkIT_Grocery_Data_Excel.xlsx`.
4. Explore the report pages and slicers to filter by outlet, item type, or location tier.

---

## 🔍 Key Insights

- Sales are concentrated in a handful of item categories, with Fruits & Vegetables and Snack Foods among the top contributors.
- Supermarket Type 1 outlets outperform standalone Grocery Stores in total sales volume.
- Tier 3 locations contribute a disproportionately high share of sales despite smaller city size.
- Outlet size (Medium) correlates with higher average sales per outlet.

*(Update this section with the exact numbers/insights from your dashboard once finalized.)*

---

## 👤 Author

**Yash Wankhade**
B.Tech in Artificial Intelligence | Data Science & Analytics
📧 wankhadeyash72@gmail.com
🔗 [GitHub](https://github.com/YashWankhade-ai) • [LinkedIn](https://www.linkedin.com/in/yash-wankhade-33535828b) • [Portfolio](https://portfolio-git-main-dev-272f.vercel.app/)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
