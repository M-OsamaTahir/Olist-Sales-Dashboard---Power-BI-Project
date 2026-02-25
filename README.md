# 📊 Olist Sales Profitability Dashboard

> An interactive Power BI dashboard analyzing sales performance, revenue trends, and customer behavior across the Brazilian e-commerce platform **Olist** (2016–2018).

![Dashboard Preview](list_Sales_Dashboard.png)

---

## 🔍 Overview

This project delivers a comprehensive business intelligence dashboard built on Olist's public e-commerce dataset. It enables stakeholders to monitor KPIs, identify top-performing regions and product categories, and understand customer distribution — all in a single, filterable view.

---

## 📌 Key Metrics (All-Time)

| Metric | Value |
|---|---|
| 👥 Customer Footfall | 95.56K |
| 🛒 Total Orders | 98.816K |
| 💰 Total Sales | 13.59M |
| 💵 Total Revenue | 15.84M |
| 📈 Gross Profit | 2.25M |

> All metrics show strong year-over-year growth (↑ ~140%) and month-over-month gains (~2–3%).

---

## 📊 Dashboard Sections

### 1. Sales & Revenue Trend
A dual-line time series chart tracking **Revenue** and **Sales** from October 2016 through October 2018, revealing consistent growth with a peak in early 2018.

### 2. Revenue and Gross Profit by Product Category
A combined bar + line chart showing revenue and gross profit across 10 product categories:
- 🏆 **Top category:** Health & Beauty (1.44M revenue)
- Other leading categories: Watches & Gifts, Bed Bath & Table, Sports & Leisure, Computers & Accessories

### 3. Top 5 States by Revenue
A waterfall/area chart highlighting the highest-revenue Brazilian states:
- **SP** — R$ 5.92M (dominant market)
- **RJ** — R$ 2.13M
- **MG** — R$ 1.86M
- **RS** — R$ 888K
- **PR** — R$ 798K

### 4. Top 5 Cities with Most Customers
A donut chart showing customer distribution by city:
- São Paulo: **55.09%** (15.34K)
- Rio de Janeiro: **24.54%** (6.83K)
- Belo Horizonte, Curitiba, Porto Alegre make up the rest

### 5. Customer Reviews by Category
A bar chart of review scores showing that **"Excellent"** ratings dominate (57K), followed by **"Good"** (19K), with negative reviews (Very Bad, Bad) at 11K and 3K respectively.

---

## 🗂️ Dataset

This dashboard uses the [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) available on Kaggle.

| File | Description |
|---|---|
| `olist_orders_dataset.csv` | Order metadata |
| `olist_order_items_dataset.csv` | Items per order |
| `olist_customers_dataset.csv` | Customer locations |
| `olist_products_dataset.csv` | Product categories |
| `olist_order_reviews_dataset.csv` | Customer reviews |
| `olist_sellers_dataset.csv` | Seller data |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Dashboard development & visualization |
| **DAX** | KPI calculations, YoY/MoM metrics |
| **Power Query (M)** | Data cleaning & transformation |

---

## 💡 Key Insights

- **São Paulo** generates nearly **3x the revenue** of the next closest state (Rio de Janeiro), making it the primary market for growth initiatives.
- **Health & Beauty** is the top-grossing category, outperforming the second category (Watches & Gifts) by ~10%.
- **Year-over-year growth exceeded 140%** across all major KPIs, indicating strong platform adoption through 2018.
- Customer satisfaction skews very positive — over **73% of reviews** are rated "Excellent" or "Good."
- Sales peaked in **early 2018**, followed by a significant drop in Q3–Q4 2018, worth further investigation.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙌 Acknowledgements

- [Olist](https://olist.com/) for making the dataset publicly available
- Kaggle community for dataset documentation
- Microsoft Power BI for the visualization platform

---

*Built with ❤️ for data storytelling and business analytics.*
