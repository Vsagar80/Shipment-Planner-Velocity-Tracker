# Shipment Planner & Forecasted Sales Velocity Tracker
### Google Sheets | Python (pandas) | Looker Studio | Procurement Planning

---

## Overview

Built an end-to-end shipment planning and sales velocity forecasting tool integrating historical sales data across **13 quarterly buckets** (Week 1–4 through Week 49–52) to compute per-SKU velocity metrics across the full year for **50+ SKUs**.

Replaced manual procurement guesswork with data-driven reorder decisions based on real consumption velocity.

---

## Problem Statement

- Procurement team had no visibility into per-SKU daily consumption rates
- Reorder decisions were based on gut feel — leading to stockouts and overstock
- No forward-looking coverage analysis to flag at-risk SKUs before stockout
- Manual weekly sales consolidation took hours with no standardised output

---

## Solution Built

A fully automated velocity engine in Google Sheets with Python (pandas) for data preparation and Looker Studio for visual reporting.

### System Components

| Component | What It Does |
|---|---|
| 13-Bucket Sales Engine | Week 1–4 through Week 49–52 quarterly sales breakdown |
| Velocity Calculator | Avg Monthly Velocity + Avg Daily Consumption per SKU |
| Forecast Multiplier | Dynamic multiplier based on trend direction per SKU |
| Q1–Q4 Weighted Sales | Quarterly weighted breakdown with % change tracking |
| Coverage-Until Engine | Calculates how many days of stock remain per SKU |
| SKU Status Flags | Active / At-Risk / Overstock classification |
| Sparkline Visuals | Single-row trend view for quick reorder decisions |

---

## Key Features

- **13 Quarterly Sales Buckets** — Week 1–4 through Week 49–52 for full-year velocity
- **Avg Daily Consumption** — computed per SKU from real sales history
- **Dynamic Forecast Multipliers** — trend-adjusted multiplier per SKU
- **Q1–Q4 Weighted Sales** — quarterly breakdowns with QoQ % change
- **Total Forecast Qty & Value** — forward-looking procurement layer
- **SKU Status Flags** — Active, At-Risk, Overstock per SKU
- **Lead Time Integration** — reorder trigger based on coverage vs lead time
- **Sparkline Visuals** — single-row trend for instant decision-making
- **Coverage-Until Dates** — exact date stock runs out per SKU

---

## Tools & Skills

| Category | Details |
|---|---|
| Primary Tool | Google Sheets (SUMPRODUCT, MAP/LAMBDA, ARRAYFORMULA) |
| Visualisation | Looker Studio, Sparklines |
| Concepts | Velocity forecasting, Safety stock, Lead time planning |
| Business | Procurement planning, Inventory optimisation, Stockout prevention |

---

## Impact

| Metric | Result |
|---|---|
| SKUs tracked | 50+ active SKUs |
| Manual effort eliminated | Weekly sales consolidation fully automated |
| Stockout prevention | Coverage-Until dates flag at-risk SKUs 30–60 days early |
| Decision speed | Single-row view enables instant reorder decisions |
| Forecast accuracy | Trend-adjusted multipliers replace flat average assumptions |

---

## Key Learnings

- Avg Daily Consumption is more reliable than monthly averages for short lead-time SKUs
- Sparklines in a single row eliminate the need for separate charts for 50+ SKUs
- Coverage-Until dates are more actionable than Days of Inventory percentages
- Quarterly weighting catches seasonal velocity shifts that annual averages miss

---

*Part of the [Vidhya Sagar MIS & BI Portfolio](https://github.com/Vsagar80)*
