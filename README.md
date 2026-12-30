# 🛒 QuickCart: Quick Commerce Business Intelligence Analytics

**Sales, Product, Delivery & Inventory Performance Analysis | July – September 2026**

A portfolio analytics project built with **Power BI · Power Query · DAX · SQL**.

> **Note:** QuickCart is a project name. All data is **synthetic** and does not describe any real company.

## ✨ At a Glance

| 📌 Scope | 📊 Analytics | 🎯 Business Focus |
|---|---|---|
| 3 months of data | 4-page Power BI dashboard | Sales and product demand |
| 55,000 orders, 12 stores, 4 cities | DAX measures and SQL queries | Delivery timeliness |
| 6 tables, 275,624 records | City, store and category comparisons | Stock and expiry |

**Author:** Lavanya

## 🎯 Project Objectives

- Analyze sales by month, city, category and product.
- Measure on-time delivery, delivery time and picking time.
- Identify low-stock positions, stock shortfall and expired units.
- Turn the findings into business recommendations.

## 🗂 Data Source & Scope

**Source:** synthetic dataset generated with a Python script for this project.

| Table | Rows |
|---|---|
| orders | 55,000 |
| order_items | 165,485 |
| delivery | 52,301 |
| inventory (weekly snapshots) | 2,808 |
| products | 18 |
| stores | 12 |

**Quality checks:** no null values, duplicate keys, unmatched IDs or order total mismatches were found.

## 🛠 Tools & Skills

| Tool | Application |
|---|---|
| Python | Generate the data and run quality checks |
| Power Query | Load data and set data types |
| Power BI | Data model, dashboard pages and slicers |
| DAX | Sales, delivery and inventory measures |
| SQL | Analysis queries |
| AI assistant (Claude) | Generated the data and helped build the project files |

## 🔄 Workflow

1. Generate six CSV tables.
2. Check nulls, duplicates, IDs and order totals.
3. Build the data model with a calendar table.
4. Write DAX measures.
5. Design four dashboard pages and interpret the results.

**Modelling rule:** stock is a balance, so inventory measures use the latest snapshot (27 September 2026) and do not add weekly balances together.

## 📸 Dashboard Gallery

*These images are recreated from the project data. They are not Power BI screenshots.*

### 01 · Executive Overview
![Executive Overview](images/executive-overview.png)

### 02 · Sales & Product Analysis
![Sales and Product Analysis](images/sales-and-products.png)

### 03 · Delivery Performance
![Delivery Performance](images/delivery-performance.png)

### 04 · Inventory & Stock Analysis
![Inventory Analysis](images/inventory-analysis.png)

## 📈 Key Metrics

| KPI | Value |
|---|---|
| Delivered sales | ₹2.15 Cr |
| Delivered / cancelled orders | 52,301 / 2,699 |
| Average order value | ₹412 |
| Units sold | 217,279 |
| On-time delivery rate | 84.1% |
| Average delivery time | 11.3 minutes |
| Low-stock positions | 64 of 216 |
| Stock shortfall | 1,535 units |

## 💡 Major Findings

- **Bengaluru** had the highest delivered sales (₹79.08 lakh) and the lowest on-time rate among the four cities.
- **Staples** contributed about 45% of product sales, led by Rice 5kg.
- **August** was the strongest month (₹73.25 lakh).
- **15.9%** of deliveries missed the 15-minute promise.

## 🚀 Business Recommendations

- Keep high-revenue categories, especially Staples, in stock.
- Review rider scheduling and order picking, starting with Bengaluru.
- Investigate why orders are cancelled.
- Use reorder alerts and first-expiry-first-out stock rotation.

## 📁 Repository Files

```
QuickCart-Analytics/
├── README.md
├── data/       six CSV files
├── sql/        quickcart_analysis.sql
├── powerbi/    Power BI file
├── images/     four dashboard images
└── docs/       report and presentation
```

## 📚 Disclaimer

This is an independent educational project. The results show the analysis method and should not be used for real business decisions.
