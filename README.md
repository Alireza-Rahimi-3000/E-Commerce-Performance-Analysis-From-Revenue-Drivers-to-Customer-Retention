# E-Commerce-Performance-Analysis-From-Revenue-Drivers-to-Customer-Retention

# 📌 Project Overview

This project presents a **comprehensive business intelligence solution** built on the Brazilian Olist e-commerce dataset. The dashboard is designed to simulate a **real-world analytics environment**, delivering actionable insights across four key business domains:

* Executive Performance
* Product & Category Intelligence
* Sales & Revenue Dynamics
* Customer Behavior & Retention

The goal is to move beyond descriptive analytics and provide **decision-oriented insights** that reflect **mid-to-senior level analytical thinking** in a business context.

---

# 🎯 Business Objectives

* Monitor **revenue, orders, and customer growth**
* Identify **top-performing and underperforming product categories**
* Analyze **sales trends and deviations from expected performance**
* Understand **customer lifecycle, retention, and value segmentation**
* Detect **revenue concentration risks and long-tail opportunities**

---

# 🧱 Data Model

The dataset follows a **star schema** design:

* **Fact Table:** `order_items`
* **Dimension Tables:**

  * `orders`
  * `customers`
  * `products`
  * `sellers`
  * `category_translation`
  * `dim_date` (custom DAX calendar)

This structure ensures **scalability, performance optimization, and analytical flexibility**.

---

# 📊 Dashboard Structure

The report is divided into **4 analytical layers**, each representing a business function.

---

## 1️⃣ Executive Overview

### 🎯 Purpose

Provide a **high-level snapshot of business performance** for decision-makers.

### 📌 Key KPIs

* Total Revenue
* Total Orders
* Total Customers
* Average Order Value (AOV)
* Review Score

Each KPI includes:

* Month-over-Month (MoM) comparison
* Trend sparkline
* Performance indicator (↑ ↓)

### 📈 Key Insights

* Revenue shows **steady growth with seasonal spikes (Nov–Dec)**
* Customer growth aligns with revenue, indicating **healthy acquisition**
* AOV remains relatively stable → **growth driven by volume, not pricing**
* Review scores are consistent → **no major customer satisfaction risk**

### 💡 Business Value

Enables executives to quickly assess:

* Growth health
* Market demand
* Operational consistency

---

## 2️⃣ Product Analysis

### 🎯 Purpose

Understand **what drives revenue at product/category level**.

### 📊 Key Components

#### 🔹 Category Performance Matrix

* Revenue
* Volume (items sold)
* Revenue per item

👉 Identifies:

* High-revenue / low-volume (premium categories)
* High-volume / low-revenue (commodities)

---

#### 🔹 Pareto Analysis (Revenue Concentration)

* Top categories vs cumulative revenue %

💡 Insight:

* A small number of categories drive the majority of revenue
  → classic **80/20 rule behavior**

---

#### 🔹 Revenue vs Volume Scatter

* Detects category positioning:

  * High revenue + high volume → **core drivers**
  * Low volume + high revenue → **premium niches**
  * High volume + low revenue → **low-margin segments**

---

#### 🔹 Price Segmentation

* Revenue split by price bands

💡 Insight:

* Mid-to-high price segments dominate revenue
  → pricing strategy is **value-oriented, not discount-driven**

---

### 💡 Business Value

Supports:

* Pricing strategy
* Product portfolio optimization
* Category prioritization

---

## 3️⃣ Sales Analysis

### 🎯 Purpose

Evaluate **how revenue evolves over time and where deviations occur**.

---

### 📊 Key Components

#### 🔹 Revenue vs Orders Trend

* Dual-axis visualization
* Shows relationship between demand and revenue

💡 Insight:

* Revenue growth strongly correlated with order volume
  → confirms **volume-driven business model**

---

#### 🔹 Monthly Performance vs Average (Deviation Chart)

* Highlights over/under performance vs baseline

💡 Insight:

* Clear seasonal uplift in Q4
* Early months underperform baseline

---

#### 🔹 AOV Trend

* Tracks pricing consistency

💡 Insight:

* AOV fluctuations are minimal
  → no aggressive pricing strategy changes

---

#### 🔹 Regional Sales Distribution

* Revenue by region

💡 Insight:

* Strong geographic concentration
  → potential **market expansion opportunity**

---

### 💡 Business Value

Helps stakeholders:

* Detect seasonality
* Evaluate growth sustainability
* Identify regional opportunities

---

## 4️⃣ Customer Analysis

### 🎯 Purpose

Understand **customer behavior, retention, and lifetime value patterns**.

---

### 📊 Key Components

#### 🔹 New vs Returning Customers

💡 Insight:

* Strong dominance of new customers
  → acquisition-heavy strategy

---

#### 🔹 Cohort Retention Analysis

* Tracks customer retention over time

💡 Insight:

* Retention drops sharply after first purchase
  → indicates **low loyalty / repeat rate**

---

#### 🔹 Customer Value Segmentation

* Revenue vs purchase frequency

💡 Insight:

* Majority of customers are low-frequency buyers
* Small segment generates disproportionately high value

---

#### 🔹 Purchase Frequency Distribution

💡 Insight:

* Most customers purchase only once
  → confirms retention issue

---

#### 🔹 Retention Rate Trend

💡 Insight:

* Slight improvement over time, but still low
  → retention strategies are needed

---

### 💡 Business Value

Enables:

* CRM strategy development
* Customer segmentation
* Retention campaign targeting

---

# 🧠 Key Insights (Executive Summary)

* Business growth is **volume-driven**, not price-driven
* Revenue is **highly concentrated** in a few categories
* Strong **seasonality effect (Q4 peak)**
* Customer base is **acquisition-heavy with weak retention**
* Significant opportunity in:

  * Retention improvement
  * Long-tail category expansion
  * Regional diversification

---

# 🛠 Tools & Technologies

* **Power BI**

  * DAX (advanced measures)
  * Data modeling (star schema)
* **Excel (data exploration)**
* **Olist Dataset (Kaggle)**

---

# 📁 Key Features

✔ Advanced KPI design with dynamic MoM
✔ Cohort analysis (retention modeling)
✔ Pareto (80/20) revenue analysis
✔ Deviation analytics vs baseline
✔ Customer segmentation (value & frequency)
✔ Clean UI with executive-level layout

---

# 🚧 Limitations

* No profit/margin data → analysis limited to revenue
* No marketing channel data → acquisition source unknown
* Retention analysis based only on transaction history

---

# 🔮 Future Improvements

* Add **profit & margin modeling**
* Integrate **customer lifetime value (CLV)**
* Include **marketing attribution analysis**
* Implement **forecasting (time series)**
* Add **RFM segmentation**

---

# 📌 Conclusion

This dashboard demonstrates a **full-stack analytical workflow**, from data modeling to business storytelling. It reflects the transition from **descriptive dashboards to decision-support systems**, aligning with real-world expectations for **data analysts in EU markets**.

