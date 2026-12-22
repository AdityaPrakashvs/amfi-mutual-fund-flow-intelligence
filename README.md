# Mutual Fund Flow Intelligence (AMFI) 📈
### Advanced Financial Data Analytics & Reconciliation Portfolio Project (April 2024 – November 2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AdityaPrakashvs/amfi-mutual-fund-flow-intelligence/blob/main/MF_Flow_AMFI_Apr2024_Nov2026.ipynb)
[![Google Sheets Dashboard](https://docs.google.com/spreadsheets/d/1ZE8aDWcy0LQfMg9fsrbsjLQMJlPNJXAoE3ZvuzPEgYc/edit?usp=sharing)](https://docs.google.com/spreadsheets/d/1ZE8aDWcy0LQfMg9fsrbsjLQMJlPNJXAoE3ZvuzPEgYc/edit?usp=sharing)

An end-to-end Mutual Fund Flow Intelligence dashboard and Python pipeline using AMFI monthly reports. This project normalizes, maps, and reconciles 32 months of category-wise inflows, redemptions, net flows, and AUM to decode where investor capital shifted and how much of the total AUM fluctuation was driven by actual capital inflows versus market appreciation/depreciation.

---

## 🎯 Project Overview & Business Problem
In retail asset management, tracking fund category performance, capital stickiness, and managing liquidity is a major operational challenge. AMFI publishes monthly spreadsheets, but changes to category schemas over time make long-term chronological analysis difficult.

This project solves this by:
1. **Automated Schema Mapping:** Aligning changing categories across 32 months programmatically.
2. **Double-Entry Reconciliation:** Reconciling extracted categories against printed AMFI aggregates to ensure 100% data integrity.
3. **AUM Attribution (The Bridge):** Decoupling active investor net flows from passive market valuation changes ("Other Changes").

---

## 📊 Interactive Live Dashboard
The project features a high-fidelity **interactive dashboard** mapped to a professional executive wireframe layout:

👉 **[Open Live Google Sheets Dashboard (View-only)](https://docs.google.com/spreadsheets/d/1ZE8aDWcy0LQfMg9fsrbsjLQMJlPNJXAoE3ZvuzPEgYc/edit?usp=sharing)**

### Key Visual Dashboards Built:
* **Retail Appetite:** Top 5 and Bottom 5 Equity Categories to highlight where active retail conviction lies.
* **Core Asset Duel:** Debt vs. Equity Monthly Net Flows tracking volatile vs. stable structural capital over 32 months.
* **The AUM Growth Bridge:** Comparing Cumulative Investor Net Flows against passive Market/Other changes.
* **Capital Stickiness:** Analysis of categories with the lowest **Redemption-to-Inflow %** (investor hold discipline).

---

## 📈 Python Seaborn Dashboard Visualizations
Running the optimized, future-proofed Seaborn script generates a unified 4-pane visual analytics dashboard:

![Mutual Fund Flow Dashboard](portfolio_dashboard_seaborn.png)

---

## 🛠️ Data-Quality Auditing & Schema Alignment
Our primary technical achievement is building a robust mapping pipeline that resolves critical schema changes introduced by AMFI (such as the major restructuring in August 2026).

| Issue | Observation | Business Consequence | Resolution |
| :--- | :--- | :--- | :--- |
| **Schema Changes** | Category names altered and nested differently over 32 months | Breaks chronological line charts & historical aggregates | Custom regex parsing dynamically maps old names |
| **Exact Duplicates** | Duplicated initial rows in raw reports | Double-counts inflows and inflates AUM totals | Programmatic `.drop_duplicates()` filter |
| **Missing Net Flows** | Blank fields for certain Debt categories | Understates true net subscriptions | Re-calculated net flow as $Inflow - Redemption$ |

---

## 🚀 Future-Proofed Architecture
The pipeline is designed to be **fully dynamic** and **scale-invariant**:
* **Recursive Search:** Automatically scans folders (e.g., `data/2024-2025/`, `data/2025-2026/`) for new files.
* **Auto-adjusting Timelines:** Automatically detects the earliest and latest months in the dataset, dynamically renaming titles and smoothing horizontal chart ticks to prevent overlapping labels.

---

## 👥 Team & Collaboration
This project was executed collaboratively by the **Group of MBA Finance candidates, Chitkara Business School**:
* **[Aditya Prakash](https://linkedin.com/in/iamadityaprakash)**
* **[Amit Narayan Dubey](https://linkedin.com/in/amit-dubey-8339233a0)**
* **Ayush Tripathi**
* **Aashna Sangal Pal**
* **Jya**
* **[Manya Vig](https://linkedin.com/in/manyavig)**

---

## 🤖 Tooling & AI-Assistance
In alignment with modern financial analytics workflows, **Gemini** was utilized within Google Colab and Google Sheets to accelerate Python pipeline scripting, regex schema-mapping, and dashboard formula structuring. All financial outputs and category reconciliations were independently verified and audited against official AMFI monthly reports.
# Mutual Fund Flow Intelligence (AMFI) 📈
**Advanced Financial Data Analytics & Reconciliation Portfolio Project (April–November 2026)**
