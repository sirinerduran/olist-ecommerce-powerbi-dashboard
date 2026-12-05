# Olist E-Commerce Sales & Operations Dashboard

An interactive Power BI dashboard analyzing **96,000+ orders** and **14M in product revenue** across the Brazilian e-commerce marketplace Olist (2016–2018). This project visualizes core sales drivers, customer payment preferences, regional demand, and delivery performance.

> 🔗 **Related SQL Project:** Looking for the exploratory data analysis and SQL queries behind this dataset? Check out my [Olist E-Commerce SQL Analysis Repository](https://github.com/sirinerduran/olist_sales_analysis).

---

## Dashboard Preview

![Olist E-Commerce Sales & Operations Dashboard](assets/dashboard_preview.png.jpg)

---

## Key Business Insights

- **Revenue & Operational Baseline:** Generated **14M** in product revenue across **96K** orders, maintaining an **Average Order Value (AOV) of 140.88** and an **Average Delivery Time of 12.50 days**.
- **Top Revenue-Generating Categories:** *Health & Beauty*, *Watches & Gifts*, and *Bed, Bath & Table* lead the top 10 categories, each exceeding **1M** in total sales.
- **Geographic Concentration:** Demand is heavily concentrated in Southeast Brazil, led by **São Paulo (SP)** at over **5M**, followed by **Rio de Janeiro (RJ)** and **Minas Gerais (MG)**.
- **Payment Behavior:** Total payment volume reached **16M** (accounting for freight and installment values alongside product prices), dominated by **credit cards (78.34%)** and **boleto (17.92%)**.
- **Growth Trajectory:** Monthly revenue grew steadily throughout 2017, reaching a **1M** peak during the November Black Friday surge and stabilizing between **850K and 1M** per month in 2018.

---

## Key DAX Measures

Below are the core DAX calculations used to power the KPI cards and visuals:

```dax
Total Revenue = 
SUM(olist_order_items_dataset[price])

Total Orders = 
DISTINCTCOUNT(olist_orders_dataset[order_id])

Average Order Value = 
DIVIDE([Total Revenue], [Total Orders], 0)

Average Delivery Days = 
AVERAGEX(
    olist_orders_dataset,
    DATEDIFF(
        olist_orders_dataset[order_purchase_timestamp],
        olist_orders_dataset[order_delivered_customer_date],
        DAY
    )
)

Total Payment Volume = 
SUM(olist_order_payments_dataset[payment_value])
```

---

## Repository Structure

```text
olist-ecommerce-powerbi-dashboard/
├── assets/
│   └── dashboard_preview.png
├── dashboard/
│   └── olist_sales_dashboard.pbix
└── README.md
```

---

## Interactive Features & Tools

- **Tools Used:** Power BI Desktop, DAX, Power Query
- **Dynamic Filtering:** Cross-filter all visuals by **Customer State** (dropdown) and **Order Year** (`2016–2018`) to inspect regional trends and year-over-year performance.

## How to Use

1. Clone this repository or download `dashboard/olist_sales_dashboard.pbix`.
2. Open the `.pbix` file in **Power BI Desktop** to explore the data model, DAX measures, and interactive slicers.
