# 📊 AtliQ Hardware Sales Analysis Dashboard (Power BI)

## 📌 Project Overview

AtliQ Hardware is a company that supplies computer hardware and
peripherals to clients across India such as Excel Stores and Nomad
Stores. The company has its head office in Delhi and several regional
offices across the country.

As the market grew more competitive, the Sales Director Bhavin Patel
faced difficulty understanding the real performance of the business.

Managers provided verbal updates, but these reports were often
incomplete or biased. When he asked for actual numbers, he received
dozens of Excel files with thousands of rows, making it impossible to
quickly identify problems.

To solve this issue, the Data Analytics Team built a Power BI Dashboard
that transforms raw data into clear and actionable insights.

------------------------------------------------------------------------

# 🎯 Business Problem

The Sales Director needed:

• A single source of truth instead of relying on manager opinions\
• Daily visibility of sales trends\
• Automated reporting instead of manual Excel analysis\
• Clear insights to identify declining regions and improve sales

Goal: "I don't want spreadsheets. I want the truth in one dashboard."

------------------------------------------------------------------------

# 🧠 AIMS Framework

## Purpose

Provide a single Power BI dashboard that shows accurate business
performance.

## Stakeholders

-   Sales Director -- Bhavin Patel
-   Regional Sales Managers
-   IT Team (Falcons)
-   Data Analytics Team (Data Masters)

## End Result

An interactive Power BI dashboard that provides insights into revenue,
customers, and market performance.

## Success Criteria

-   Replace manual Excel reporting
-   Provide clear visual insights
-   Enable data-driven decision making
-   Track business trends daily

------------------------------------------------------------------------

# 🗄 Data Source

The data came from the company's MySQL operational database containing:

-   Sales transactions
-   Customer information
-   Product details
-   Market locations

For this project, the IT team granted direct access to extract data into
Power BI.

------------------------------------------------------------------------

# 🔎 Exploratory Data Analysis (EDA)

Before building the dashboard, SQL-based exploratory analysis was
performed to validate the dataset and confirm the declining sales trend.

This step helped identify:

-   Data inconsistencies
-   Duplicate records
-   Missing product codes
-   Currency formatting issues

SQL was used to cross-check numbers before visualization.

------------------------------------------------------------------------

# ⚠️ Challenges & Roadblocks

## Dirty Data Issues

Currency Duplication\
INR and USD appeared twice due to hidden newline characters.

Duplicate Transactions\
Multiple identical rows inflated revenue numbers.

Zero and Negative Values\
Transactions with 0 or -1 sales amount distorted analysis.

Missing Product Codes\
Blank product codes required filtering or reporting to the IT team.

------------------------------------------------------------------------

# 🛠 Solutions

## Data Cleaning

-   Removed duplicate transactions
-   Filtered invalid sales values
-   Cleaned currency formatting
-   Handled missing product codes

## AI Assisted Debugging

AI tools such as ChatGPT and Gemini helped with:

-   Debugging Power Query errors
-   Writing optimized DAX formulas
-   Fixing transformation logic
-   Improving currency conversion calculations

## SQL Validation

All metrics were verified against the raw MySQL database.

------------------------------------------------------------------------

# 📊 Dashboard Features

## Revenue Trend Analysis

Time-series chart showing revenue performance over time.

## Top Customers

Identifies the customers generating the most revenue.

## Top Products

Shows which products drive the majority of sales.

## Revenue by Market

Breakdown of revenue across different Indian cities.

## Interactive Filters

Users can filter using: - Year slicer - Month slicer - Market filters

------------------------------------------------------------------------

# 📈 Advanced Business Insights

During the final phase, the dashboard was improved with guidance from a
Senior Data Analyst.

The focus shifted from revenue tracking to profitability analysis.

### New Metrics

Profit Margin %\
Profit Contribution %

### Key Insight

Delhi generated the highest revenue, but Mumbai was the most profitable
market, contributing about 23% of total profit.

------------------------------------------------------------------------

# 🚨 Smart Performance Alerts

Conditional formatting highlights:

-   Underperforming markets
-   Markets with profit margin below 2%

These appear as red alerts in the dashboard.

------------------------------------------------------------------------

# 👥 Customer Profitability Analysis

A comparison of:

-   Revenue generated
-   Profit earned

This analysis revealed that some high-volume customers were
unprofitable, indicating a need for price renegotiation.

------------------------------------------------------------------------

# 🧰 Tools & Technologies

-   Power BI
-   SQL (MySQL)
-   Power Query
-   DAX
-   AI Tools (ChatGPT & Gemini)

------------------------------------------------------------------------

# 🎓 Key Learnings

Revenue vs Profit\
High revenue does not always mean high profitability.

Importance of Clean Data\
Real-world data often requires heavy cleaning.

Power of DAX\
Advanced calculations unlock deeper insights.

Senior Analyst Perspective\
Focus on patterns, profitability, and decision-making insights.

AI as a Technical Partner\
AI tools accelerated debugging and development.

------------------------------------------------------------------------

# 📷 Dashboard Preview

(Add screenshot of your dashboard here)

------------------------------------------------------------------------

# 🚀 Project Outcome

The project delivered a single interactive dashboard that allows the
Sales Director to:

-   Monitor business performance instantly
-   Identify declining markets
-   Track profit contribution
-   Make strategic data-driven decisions

The dashboard replaced dozens of Excel reports with one visual system.

------------------------------------------------------------------------

📊 Project Insights (Key Business Findings)

After analyzing the sales and profit data, several important business insights were discovered:

1️⃣ Revenue Is Declining Over Time

The revenue trend chart shows a consistent decline in overall sales, confirming the concern raised by the Sales Director.

This indicates the company needs new sales strategies or promotions to recover growth.

2️⃣ Delhi Generates Highest Revenue

Delhi is the largest revenue-generating market for AtliQ Hardware.

However, revenue alone does not indicate business success.

3️⃣ Mumbai Is the Most Profitable Market

Even though Delhi has the highest revenue, Mumbai contributes the highest share of profit (~23%).

This shows that profitability is more important than raw revenue numbers.

4️⃣ Some High-Volume Customers Are Unprofitable

Customer profitability analysis revealed that some customers generate high sales but low or negative profit margins.

This suggests the company should review pricing or renegotiate contracts with those customers.

5️⃣ Market Performance Varies Significantly

Some regions show strong profit margins, while others are close to the minimum threshold.

This helps management identify which regions require intervention.
