# End-to-End E-Commerce Data Project
### Python + Power BI | Student Project Guide

---

## Overview

**What you'll build:**  
A full data pipeline that goes from raw, messy e-commerce data → cleaned data → EDA insights → Power BI dashboard with business answers.

**Dataset:** UCI Online Retail Dataset  
Real transactions from a UK-based online store (2010–2011). ~541,000 rows. Free to download. Genuinely messy.

**Download link:**  
https://archive.ics.uci.edu/ml/machine-learning-databases/00352/Online%20Retail.xlsx

Save it as `online_retail.xlsx` in your project folder.

---

## Project Folder Structure

```
ecommerce_project/
│
├── online_retail.xlsx         ← raw dataset (download this)
├── 01_clean_data.py           ← cleaning script
├── 02_eda.py                  ← EDA script
└── cleaned_data.csv           ← output (created by clean script)
```

---

## What Makes This Dataset Messy?

Before writing any code, your student should manually open the file and see:

| Problem | What it looks like |
|---|---|
| Missing CustomerID | Blank cells in CustomerID column |
| Negative Quantity | Returns recorded as negative numbers |
| Negative UnitPrice | Data entry errors |
| Duplicate rows | Same order recorded twice |
| Blank Description | Product name is missing |
| Mixed countries | Some are wrong or inconsistent |

---

## Script 1 — Data Cleaning (`01_clean_data.py`)

```python
# ============================================================
# Script 1: Data Cleaning
# Dataset: UCI Online Retail
# ============================================================

import pandas as pd

# ----------------------------------
# STEP 1: Load the raw data
# ----------------------------------
print("Loading data...")
df = pd.read_excel("online_retail.xlsx")

print("Shape of raw data:", df.shape)
print("\nFirst 5 rows:")
print(df.head())

# ----------------------------------
# STEP 2: Check what's wrong
# ----------------------------------
print("\n--- Missing Values ---")
print(df.isnull().sum())

print("\n--- Data Types ---")
print(df.dtypes)

print("\n--- Basic Stats ---")
print(df.describe())

# ----------------------------------
# STEP 3: Remove rows with missing CustomerID
# We can't analyze customer behavior without this
# ----------------------------------
print("\nRows before removing missing CustomerID:", len(df))
df = df.dropna(subset=["CustomerID"])
print("Rows after removing missing CustomerID:", len(df))

# ----------------------------------
# STEP 4: Remove rows where Quantity is 0 or negative
# Negative = returns. We'll keep only actual purchases.
# ----------------------------------
df = df[df["Quantity"] > 0]
print("Rows after removing returns/zero quantity:", len(df))

# ----------------------------------
# STEP 5: Remove rows where UnitPrice is 0 or negative
# ----------------------------------
df = df[df["UnitPrice"] > 0]
print("Rows after removing invalid prices:", len(df))

# ----------------------------------
# STEP 6: Remove duplicate rows
# ----------------------------------
print("\nDuplicate rows:", df.duplicated().sum())
df = df.drop_duplicates()
print("Rows after removing duplicates:", len(df))

# ----------------------------------
# STEP 7: Remove rows with blank Description
# ----------------------------------
df = df.dropna(subset=["Description"])
print("Rows after removing blank descriptions:", len(df))

# ----------------------------------
# STEP 8: Fix data types
# CustomerID should be a string (it's an ID, not a number)
# InvoiceDate should be a date
# ----------------------------------
df["CustomerID"] = df["CustomerID"].astype(int).astype(str)
df["InvoiceDate"] = pd.to_datetime(df["InvoiceDate"])

# ----------------------------------
# STEP 9: Create new useful columns
# ----------------------------------

# Total Revenue per row
df["TotalRevenue"] = df["Quantity"] * df["UnitPrice"]

# Extract month and year from date (useful for Power BI too)
df["Year"] = df["InvoiceDate"].dt.year
df["Month"] = df["InvoiceDate"].dt.month
df["MonthName"] = df["InvoiceDate"].dt.strftime("%B")  # e.g., January
df["DayOfWeek"] = df["InvoiceDate"].dt.day_name()      # e.g., Monday

# ----------------------------------
# STEP 10: Save the cleaned data
# ----------------------------------
df.to_csv("cleaned_data.csv", index=False)
print("\nCleaned data saved as cleaned_data.csv")
print("Final shape:", df.shape)
```

---

## Script 2 — Exploratory Data Analysis (`02_eda.py`)

```python
# ============================================================
# Script 2: Exploratory Data Analysis (EDA)
# ============================================================

import pandas as pd
import matplotlib.pyplot as plt

# ----------------------------------
# STEP 1: Load cleaned data
# ----------------------------------
df = pd.read_csv("cleaned_data.csv")

print("Shape:", df.shape)
print(df.head())

# ----------------------------------
# STEP 2: Overall Summary
# ----------------------------------
print("\n--- Key Numbers ---")
print("Total Revenue:        £", round(df["TotalRevenue"].sum(), 2))
print("Total Orders:          ", df["InvoiceNo"].nunique())
print("Total Customers:       ", df["CustomerID"].nunique())
print("Total Products:        ", df["StockCode"].nunique())
print("Countries covered:     ", df["Country"].nunique())

# ----------------------------------
# STEP 3: Revenue by Country
# (Find the top 10 countries)
# ----------------------------------
revenue_by_country = (
    df.groupby("Country")["TotalRevenue"]
    .sum()
    .sort_values(ascending=False)
    .head(10)
)

plt.figure(figsize=(10, 5))
revenue_by_country.plot(kind="bar", color="steelblue")
plt.title("Top 10 Countries by Revenue")
plt.ylabel("Total Revenue (£)")
plt.xlabel("Country")
plt.xticks(rotation=45)
plt.tight_layout()
plt.savefig("chart_revenue_by_country.png")
plt.show()
print("\nTop 10 Countries:")
print(revenue_by_country)

# ----------------------------------
# STEP 4: Monthly Revenue Trend
# (Is revenue growing or declining?)
# ----------------------------------
monthly_revenue = (
    df.groupby(["Year", "Month"])["TotalRevenue"]
    .sum()
    .reset_index()
    .sort_values(["Year", "Month"])
)

monthly_revenue["Period"] = (
    monthly_revenue["Year"].astype(str) + "-" +
    monthly_revenue["Month"].astype(str).str.zfill(2)
)

plt.figure(figsize=(12, 5))
plt.plot(monthly_revenue["Period"], monthly_revenue["TotalRevenue"], marker="o", color="darkorange")
plt.title("Monthly Revenue Trend")
plt.ylabel("Total Revenue (£)")
plt.xlabel("Month")
plt.xticks(rotation=45)
plt.tight_layout()
plt.savefig("chart_monthly_trend.png")
plt.show()

# ----------------------------------
# STEP 5: Top 10 Best-Selling Products (by quantity)
# ----------------------------------
top_products = (
    df.groupby("Description")["Quantity"]
    .sum()
    .sort_values(ascending=False)
    .head(10)
)

plt.figure(figsize=(10, 5))
top_products.plot(kind="barh", color="seagreen")
plt.title("Top 10 Best-Selling Products (by Quantity)")
plt.xlabel("Total Quantity Sold")
plt.tight_layout()
plt.savefig("chart_top_products.png")
plt.show()

print("\nTop 10 Products:")
print(top_products)

# ----------------------------------
# STEP 6: Revenue by Day of Week
# (What day do people buy most?)
# ----------------------------------
day_order = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]

revenue_by_day = (
    df.groupby("DayOfWeek")["TotalRevenue"]
    .sum()
    .reindex(day_order)
)

plt.figure(figsize=(8, 4))
revenue_by_day.plot(kind="bar", color="mediumpurple")
plt.title("Revenue by Day of Week")
plt.ylabel("Total Revenue (£)")
plt.xlabel("Day")
plt.xticks(rotation=30)
plt.tight_layout()
plt.savefig("chart_revenue_by_day.png")
plt.show()

# ----------------------------------
# STEP 7: Distribution of Order Value
# (Are most orders small or large?)
# ----------------------------------
order_value = df.groupby("InvoiceNo")["TotalRevenue"].sum()

plt.figure(figsize=(8, 4))
order_value[order_value < 500].hist(bins=50, color="coral", edgecolor="white")
plt.title("Distribution of Order Value (orders under £500)")
plt.xlabel("Order Value (£)")
plt.ylabel("Number of Orders")
plt.tight_layout()
plt.savefig("chart_order_distribution.png")
plt.show()

print("\nOrder Value Summary:")
print(order_value.describe())

print("\nEDA complete. Charts saved as PNG files.")
```

---

## What Problems the EDA Reveals

After running the EDA, your student should discover these problems:

| Finding | Business Problem |
|---|---|
| 90%+ revenue comes from UK | Over-dependence on one market |
| Revenue dips in certain months | Seasonality — no strategy for slow periods |
| A few products drive most sales | Inventory risk if those products go out of stock |
| Thursday is highest revenue day | Marketing not aligned with buying behavior |
| Most orders are low value | Upsell opportunity being missed |

These are the problems the Power BI dashboard will solve.

---

## Power BI Dashboard — Step-by-Step Guide

### Step 1: Import Data

1. Open Power BI Desktop
2. Click **Home → Get Data → Text/CSV**
3. Select `cleaned_data.csv`
4. Click **Load**

---

### Step 2: Check the Data Model

Go to **Model view** (left sidebar).  
You only have one table. That's fine for this project.

Make sure these column types are correct:

| Column | Type |
|---|---|
| InvoiceDate | Date/Time |
| TotalRevenue | Decimal Number |
| Quantity | Whole Number |
| UnitPrice | Decimal Number |
| CustomerID | Text |

---

### Step 3: Create These Measures (DAX)

Go to **Table view**, click on your table, then **New Measure**.

```
Total Revenue = SUM(cleaned_data[TotalRevenue])

Total Orders = DISTINCTCOUNT(cleaned_data[InvoiceNo])

Total Customers = DISTINCTCOUNT(cleaned_data[CustomerID])

Avg Order Value = DIVIDE([Total Revenue], [Total Orders])

Total Quantity = SUM(cleaned_data[Quantity])
```

---

### Step 4: Build the Dashboard — 3 Pages

---

#### Page 1: Sales Overview

**Purpose:** Give a quick snapshot of the entire business.

| Visual | Fields | Where to put it |
|---|---|---|
| Card | Total Revenue | Top row |
| Card | Total Orders | Top row |
| Card | Total Customers | Top row |
| Card | Avg Order Value | Top row |
| Line Chart | Revenue by Month (X = MonthName, Y = Total Revenue) | Middle |
| Bar Chart | Revenue by Country (top 10) | Bottom left |
| Bar Chart | Revenue by Day of Week | Bottom right |

**Slicer to add:** Year (so user can filter 2010 vs 2011)

---

#### Page 2: Product Analysis

**Purpose:** Identify which products are driving the business.

| Visual | Fields | Purpose |
|---|---|---|
| Bar Chart | Top 10 Products by Quantity | Best sellers |
| Bar Chart | Top 10 Products by Revenue | Most valuable products |
| Treemap | Revenue by Description | Visual comparison of product share |
| Table | Description, Quantity, TotalRevenue | Full detail view |

**Slicer to add:** Country

---

#### Page 3: Customer & Country Insights

**Purpose:** Understand who is buying and where.

| Visual | Fields | Purpose |
|---|---|---|
| Map | Country, Total Revenue (bubble size) | Geographic spread |
| Donut Chart | Revenue by Country (top 5 + Other) | Market share |
| Bar Chart | Top 20 Customers by Revenue | High-value customers |
| KPI Card | Total Customers | Headline number |

**Slicer to add:** Month, Year

---

### Step 5: Formatting Tips

- Use a dark or white background consistently across all pages
- Use the same font throughout (Segoe UI works well in Power BI)
- Give each page a clear title using a Text Box
- Use conditional formatting on the table: color-code revenue high to low
- Group your slicers on the right side or top of each page

---

## Questions the Dashboard Should Answer

By the end, your student should be able to answer:

1. What was the total revenue in 2011 vs 2010?
2. Which month had the highest sales?
3. Which country (outside UK) has the highest potential?
4. What are the top 5 products by revenue?
5. What day of the week should we run promotions?
6. Who are the top 10 customers we should retain?
7. What is the average order value and how can we improve it?

---

## Libraries to Install

Run this in terminal before starting:

```
pip install pandas matplotlib openpyxl
```

---

## Summary

| Phase | Tool | Output |
|---|---|---|
| Load & explore | Python (pandas) | Understanding of raw data |
| Clean | Python (pandas) | `cleaned_data.csv` |
| EDA | Python (matplotlib) | Charts + problem discovery |
| Dashboard | Power BI | Business answers |
