# Samsung-Study
Samsung Retail Chain Analysis through Power BI Dashboards
````markdown
# 📦 Samsung Supply Chain Analytics Dashboard

### End-to-end Power BI report covering supplier performance, inventory and production quality, shipment delivery and sales results

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

![DAX](https://img.shields.io/badge/DAX-Measures-1428A0?style=for-the-badge)

![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)


## 📑 Table of Contents

1. [Overview](#-overview)
2. [Business Problem](#-business-problem)
3. [Objectives](#-objectives)
4. [Tech Stack](#-tech-stack)
5. [Data Source](#-data-source)
6. [Dashboard Pages](#-dashboard-pages)
7. [Measures Used](#-measures-used)
8. [Key Findings](#-key-findings)
9. [Recommendations](#-recommendations)
10. [Screenshots](#-screenshots)
11. [How to Use](#-how-to-use)

## 🔎 Overview

The Samsung Supply Chain Analytics Dashboard is a five-page Power BI report that follows the full chain: Supplier, Manufacture, Shipment and Customer. It gives operations and business teams one place to identify slow suppliers, low stock levels, product defects, shipment delays and changes in revenue, so that problems can be addressed early.

Intended users: supply chain managers, procurement and logistics teams, inventory planners, sales analysts and executives.

### Headline Figures

| Metric |                        | Value |

| Total order quantity            | 129K |
| Inventory quantity              | 160K |
| Shipment quantity               | 3M |
| Shipments delivered             | 75.29% |
| Average supplier lead time      | About 11.5 |
| Average supplier quality score  | About 96.6 |
| Number of suppliers             | 7 |

## ❓ Business Problem

Supply chain data is often spread across separate tables and files, which makes it difficult to answer questions such as:

- Which suppliers deliver fastest and with the best quality?
- Which products are close to running out of stock, and which have the most defects?
- What causes shipment delays, and how much does shipping cost?
- Which sales channels generate the most revenue and profit?

## 🎯 Objectives

- Provide one interactive view of the whole supply chain
- Support supplier selection, stock replenishment and logistics decisions
- Show monthly trends in orders, defects, inventory value, shipment cost and revenue

## 🛠️ Tech Stack

| Tool |           |Purpose |

| Power BI Desktop | Report design and visualization |
| Power Query      | Data cleaning and transformation |
| DAX              | Calculated measures such as lead time, defect rate, delivery rate and revenue growth |
| Data Modeling    | Relationships between supplier, product, inventory, shipment and sales tables |
| .pbix and .png   | Report file and dashboard previews |

## 🗂️ Data Source

The data covers suppliers, products, inventory, production quality, shipments and sales over twelve months (January to December). Main fields include order quantity, lead time, unit cost, quality score, current stock, safety stock, reorder point, defective units, delay reason, shipment cost, shipment status, revenue, profit and discount.

## 📊 Dashboard Pages

### 1. Executive Overview
- Headline KPIs and navigation tiles for Supplier, Manufacture, Shipment and Customer
- Summary charts for supplier lead time, stock by product, shipment cost by category and total revenue

### 2. Supplier
- Order quantity by month, with a toggle between unit cost and order quantity
- Lead time, order quantity and total unit cost by supplier
- Average quality score by supplier

### 3. Inventory and Production
- Average defective units and inventory value by month
- Defect rate by product
- Current stock compared with safety stock and reorder point for each product

### 4. Shipment
- Total delay by delay reason, with a slicer for carrier capacity, customs clearance, port congestion, weather disruption and others
- Delivered shipments and delay by carrier
- Shipment cost by category and by month, and shipment status split

### 5. Customer
- Revenue and profit by channel type
- Total revenue by retailer
- Revenue, profit and growth by month
- Discount rate compared with quantity sold and revenue by category

## 📐 Measures Used

| Page |    | Measures |

| Supplier  | Order_Quantity, Average Lead Time, Total Unit Cost, Average Quality Score |
| Inventory | Inventory_Value, Average defective_units, Defect Rate, Current_Stock, Safety_Stock, Reorder_Point |
| Shipment  | Total_Delay, Total_Delivered_Shipment, Total_Shipment_Cost, Delivered Rate |
| Customer  | Total_Revenue, Profit, Growth_Revenue, Discount_Rate, Quantity Sold |


## 📈 Key Findings

- About a quarter of shipments are not yet delivered. The main delay reasons are carrier capacity, customs clearance and port congestion.
- Supplier quality scores are consistently high, and lead times range from 9 to 12.
- Order volume, defects, inventory value and shipment cost all rise toward the end of the year.
- Revenue and profit are split across three channel types in nearly the same proportions.

## ✅ Recommendations

1. Reduce delays by diversifying carriers and preparing customs documents earlier.
2. Shorten lead times by prioritizing suppliers that combine speed with high quality.
3. Reorder before stock reaches the reorder point.
4. Investigate the products with the highest defect counts.
5. Plan capacity and discount strategy ahead of the year-end peak.

## 🖼️ Screenshots/Overview of Dashboards

![Overview](https://github.com/ShivaniSingh33/Samsung-Study/blob/main/Snapshot%20of%20dashboards.png
)

## 🚀 How to Use

1. Clone this repository.
2. Open the .pbix file in Power BI Desktop.
3. Refresh the data and use the slicers and navigation tiles to explore each page.

## 👤 Author
[Shivani Singh]
