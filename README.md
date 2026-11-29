# 📱 Mobile Sales Analysis Dashboard (Power BI)

An interactive Power BI dashboard that analyzes mobile phone sales across India by city, brand, model, payment method, customer ratings, and time period.

![Dashboard Preview](images/dashboard.png)

---

## 📌 Project Overview

This project turns raw mobile phone sales transactions into a single, easy-to-read dashboard. It helps answer questions like:

- Which brands and mobile models generate the most revenue?
- Which cities contribute the most to sales?
- How does the quantity sold change month by month?
- Which payment methods do customers prefer?
- How satisfied are customers (ratings)?
- Which days of the week perform best?

## 📊 Key Metrics (KPIs)

| Metric | Value |
|---|---|
| Total Sales | **769M** |
| Total Transactions | **~4K** (3,835) |
| Total Quantity Sold | **~19K** units |
| Average | **~40K** |

## 🗂️ Dataset

**File:** [`data/Mobile_Sales_Data.xlsx`](data/Mobile_Sales_Data.xlsx)

- **Records:** 3,835 transactions
- **Period covered:** October 2021 to October 2024
- **Brands:** Apple, Samsung, OnePlus, Vivo, Xiaomi
- **Coverage:** 15 mobile models across 19 Indian cities

| Column | Description |
|---|---|
| Transaction ID | Unique ID for each sale |
| Day, Month, Year | Date of the transaction |
| Day Name | Day of the week |
| Brand | Phone brand |
| Mobile Model | Specific phone model |
| Units Sold | Quantity sold in the transaction |
| Price Per Unit | Price of one unit |
| Customer Name, Customer Age | Customer details |
| City | City where the sale happened |
| Payment Method | UPI, Credit Card, Debit Card, or Cash |
| Customer Ratings | Rating from 1 to 5 |

> **Total Sales** is calculated as `Units Sold × Price Per Unit`.

## 🧹 Data Preparation

- Standardized the **Day Name** column (values like `Sat` / `Saturday` were unified into full day names)
- Checked for missing values and duplicates
- Created a **Total Sales** measure using DAX
- Built month slicers and filters for model, payment method, brand, and day

## 📈 Dashboard Visuals

| Visual | Purpose |
|---|---|
| **KPI Cards** | Show Total Sales, Transactions, Average, and Total Quantity at a glance |
| **Map: Total Sales by City** | Shows the geographic spread of sales across India |
| **Line Chart: Total Quantity by Month** | Tracks monthly sales volume and seasonality |
| **Funnel: Customer Ratings** | Shows the distribution of ratings from 1 to 5 |
| **Pie Chart: Transactions by Payment Method** | Compares UPI, Debit Card, Cash, and Credit Card usage |
| **Table: Brand Performance** | Total sales and quantity for each brand |
| **Bar Chart: Total Sales by Mobile Model** | Highlights top-selling models |
| **Area Chart: Total Sales by Day Name** | Shows which weekdays drive the most revenue |
| **Slicers** | Filter by month, mobile model, payment method, brand, and day |

## 🔍 Key Insights

- **Apple leads in revenue** (about 161.6M), closely followed by **Samsung** (about 160.0M). The gap between all five brands is small, so no single brand dominates.
- **iPhone SE, OnePlus Nord, and Galaxy Note 20** are among the top-selling models by revenue.
- **Quantity peaks in July and March** and dips in February, suggesting some seasonality.
- **Payment methods are evenly split**, with UPI slightly ahead (about 26%), followed closely by Debit Card, Cash, and Credit Card.
- **Saturday is the strongest sales day**, and sales gradually decline through the week.
- Sales are spread across **major metros and tier-2 cities**, including Delhi, Mumbai, Bangalore, Hyderabad, Chennai, Kolkata, and Indore.

## 🛠️ Tools & Technologies

- **Power BI Desktop**: dashboard design and interactivity
- **DAX**: calculated measures
- **Power Query**: data cleaning and transformation
- **Microsoft Excel**: data source

## 📁 Repository Structure

```
├── README.md
├── data/
│   └── Mobile_Sales_Data.xlsx      # Dataset
└── images/
    └── dashboard.png               # Dashboard screenshot
```

## 👤 Author

**Mrunaleeni Bhilare**
- GitHub: [@Mrunaleeni](https://github.com/Mrunaleeni)

> *This project is for learning and portfolio purposes. The data is sample data and does not represent real company performance.*
