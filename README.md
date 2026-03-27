# AtliQ Hotels — Revenue Leakage & Performance Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.x-darkblue?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-orange?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)

---

## The Business Problem

AtliQ Hotels is a hospitality chain operating **25 properties** across Mumbai, Delhi, Bangalore, and Hyderabad. Despite strong brand presence, the Revenue Management Team flagged a concerning trend — **revenue targets were being missed quarter after quarter.**

The data team was brought in to answer one core question:

> *"Where is our money going — and what can we do about it?"*

With **1,34,590 booking records** spanning May to July 2022, this analysis uncovers the revenue leakage, occupancy gaps, and platform inefficiencies that are costing AtliQ crores every month.

---

## What the Data Revealed

| # | Finding | Impact |
|---|---------|--------|
| 1 | Mumbai alone generates **39% of total revenue** (₹66.86 Cr) | Revenue heavily concentrated in one city |
| 2 | Cancellation rate is **~25% across every booking platform** | ₹29.87 Cr lost — a company-wide policy failure, not platform-specific |
| 3 | Weekend occupancy **(72.34%)** vs Weekday **(50.88%)** | Nearly half the week is underutilized |
| 4 | Elite rooms drive **₹56.02 Cr** — highest of all room types | High-value inventory not being maximized |
| 5 | Delhi is the **lowest revenue city** despite 5 properties | Structural underperformance needs investigation |
| 6 | Total revenue loss from cancellations: **₹29.87 Crore** | Directly addressable with policy changes |
| 7 | Revenue **dipped in June (₹55.39 Cr)** vs May (₹58.18 Cr) | Seasonal pattern — needs targeted intervention |
| 8 | Luxury hotels earn **₹105.26 Cr vs Business ₹65.60 Cr** at same occupancy | Luxury drives revenue through higher room rates |

---

## Key Visual Insights

###  City-wise Revenue
![City Revenue](chart1_city_revenue.png)

###  Cancellation by Platform
![Platform Cancellation](chart2_platform_cancellation.png)

###  Weekend vs Weekday Occupancy
![Weekend vs Weekday](chart3_weekend_weekday.png)

###  Revenue by Room Type
![Room Revenue](chart4_room_revenue.png)

###  Rating vs Occupancy
![Rating vs Occupancy](chart5_rating_vs_occupancy.png)

###  Revenue Loss due to Cancellations
![Revenue Loss](chart6_revenue_loss.png)

###  Monthly Revenue Trend
![Monthly Trend](chart7_monthly_trend.png)

###  Luxury vs Business Hotels
![Luxury vs Business](chart8_luxury_vs_business.png)

---

## Key Recommendations

**1. Fix the Cancellation Problem First**
A uniform 25% cancellation rate across all platforms signals a policy issue, not a platform issue. Introducing non-refundable discount tiers and partial cancellation fees could recover an estimated ₹8–10 Cr annually.

**2. Monetize Weekdays**
With weekday occupancy at just 50.88%, targeted corporate packages, extended-stay discounts, and B2B tie-ups could significantly improve mid-week utilization without additional marketing spend.

**3. Double Down on Mumbai, Fix Delhi**
Mumbai's dominance (39% revenue share) suggests room for premium pricing. Delhi's underperformance with 5 properties warrants a pricing and visibility audit on all booking platforms.

**4. Upsell Standard → Elite**
Elite rooms generate ₹25 Cr more than Standard rooms. A structured upsell program at check-in or during booking confirmation could shift the revenue mix meaningfully.

**5. Address the June Revenue Dip**
Revenue consistently dips in June — a targeted promotional campaign (early bird discounts, festive packages) could stabilize this seasonal pattern.

**6. Invest in Luxury, Improve Business ADR**
Luxury hotels generate 61% of revenue at nearly identical occupancy. Expanding Luxury properties in high-demand cities and increasing Average Daily Rate (ADR) for Business hotels are the two highest-leverage growth levers.

---

## Priority Action Plan

**Immediate (0–3 months)**
- Revise cancellation policy — non-refundable tiers with discount incentives
- Launch weekday corporate packages in all 4 cities

**Short Term (3–6 months)**
- Investigate June revenue dip — seasonal pattern or fixable issue?
- Upsell program for Standard → Elite room upgrades at check-in

**Long Term (6–12 months)**
- Expand Luxury properties in Mumbai and Bangalore
- Increase Average Daily Rate (ADR) for Business hotels through premium services

---

## Analysis Approach

```
Raw Data (5 CSV files, 1.34L rows)
        ↓
Data Cleaning       — Removed invalid guests, revenue outliers, impossible occupancy records
        ↓
Feature Engineering — Created occupancy %, revenue loss, booking lead time
        ↓
Business Analysis   — 8 targeted questions answered with visualizations
        ↓
Recommendations     — Actionable, revenue-focused, prioritized
```

---

## Project Structure

```
hotels-revenue-analysis/
│
├── atliq_hotels_analysis.ipynb       ← Main analysis notebook (33 cells)
│
├── datasets/
│   ├── fact_bookings.csv           ← 1,34,590 individual booking records
│   ├── fact_aggregated_bookings.csv
│   ├── dim_hotels.csv
│   ├── dim_rooms.csv
│   └── dim_date.csv
│
├── chart1_city_revenue.png
├── chart2_platform_cancellation.png
├── chart3_weekend_weekday.png
├── chart4_room_revenue.png
├── chart5_rating_vs_occupancy.png
├── chart6_revenue_loss.png
├── chart7_monthly_trend.png          ← Bonus: Monthly revenue trend
├── chart8_luxury_vs_business.png     ← Bonus: Luxury vs Business comparison
│
└── README.md
```

---

## Dataset

Hospitality domain dataset from the
[Codebasics Data Analytics Bootcamp](https://codebasics.io/) —
covers 3 months of real-world style booking data across a multi-city hotel chain.

**Scale:** 1,34,590 bookings | 25 hotels | 4 cities | May–July 2022

---

## Tools & Skills

`Python` `Pandas` `NumPy` `Matplotlib` `Seaborn`
`Data Cleaning` `Feature Engineering` `Exploratory Data Analysis` `Business Insights`

---

*Analysis by: Priyanka Chaudhary*
