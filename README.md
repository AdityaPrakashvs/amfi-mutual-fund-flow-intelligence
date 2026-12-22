# Mutual Fund Flow Intelligence (AMFI) 📈
**Advanced Financial Data Analytics & Reconciliation Portfolio Project (April–November 2026)**

---

## 🎯 Project Overview & Business Problem
In retail asset management, predicting fund category performance and managing fund liquidity is a major operational challenge. This project normalizes and reconciles monthly open-ended scheme data directly from the **Association of Mutual Funds in India (AMFI)**. 

### Core Objectives:
1. **Reconciliation**: Audit and align category-level gross inflows, redemptions, and net flows.
2. **AUM Attribution**: Build a multi-period AUM Bridge to decouple active investor net flows from passive market valuation changes ("Other Changes").
3. **Trend Diagnostics**: Analyze the impact of systemic shifts in investor sentiment (e.g., November's equity slowdown).

---

## 📊 Key Verified Insights
Using our automated data extraction and parsing pipeline, we audited **340 category entries** over an 8-month period with $100\%$ mathematical reconciliation to AMFI printed aggregates:

* **Ending Industry AUM (November 2026)**: **₹88.72 Lakh Crore** (representing an **8.58% growth** from ₹81.72 Lakh Crore in April).
* **The AUM Bridge Decoupling**:
  * **29% (₹2.02 Lakh Crore)** of the ₹7.01 Lakh Crore AUM expansion came from active **Net Inflows**.
  * **71% (₹4.99 Lakh Crore)** came from **Market Appreciation / Valuation Adjustments** ("Other Changes").
* **Systemic Outflows**: Short-duration debt saw severe liquidations, led by **Money Market Funds (-₹48,307.63 Cr)**.
* **The November Slowdown**: Net Equity inflows dropped sharply by **79% Month-on-Month** from ₹32,993.64 Cr in October to **₹6,929.26 Cr** in November.

---

## 🛠️ Data-Quality Auditing & Schema Alignment
Our primary technical achievement is building a robust mapping pipeline that resolves a critical schema change introduced by AMFI in August 2026. 

| Row Issue | Observation | Business & Metric Consequence | Resolution |
|:---|:---|:---|:---|
| Schema Change (Aug '26) | Category names altered and nested differently | Breaks chronological line charts & aggregations | Custom regex parsing maps old names dynamically |
| Exact Duplicates | Duplicated initial rows in raw reports | Double-counts inflows and inflates AUM totals | Programmatic `.drop_duplicates()` filter |
| Missing Net Flows | Blank fields for certain Debt categories | Understates true net subscriptions | Re-calculated net flow as $Inflow - Redemption$ |

---

## 📊 Dashboard Visualizations
Our analysis generated a 3-part financial dashboard automatically using Matplotlib:

![Mutual Fund Flow Intelligence Dashboard](dashboard.png)

### Key Visual Areas Analyzed:

1. **Net Fund Flows by Category (April - Nov)**: Visualizes the shifting behavior of retail investors away from high-volatility debt schemes.
2. **AUM Bridge Components**: Highlights that market appreciation is the primary driver of AUM expansion.
3. **November Equity Flow Deep-Dive**: Isolates the category-specific impact of November's retail equity slowdown.

### 🔗 Live Interactive Dashboard
Explore the full interactive dashboard with **3 dynamic slicers** (`Month`, `Group`, `Category`), **4 KPI scorecards**, and **6 financial charts** (including the AUM Bridge):

👉 **[Open Live Google Sheets Dashboard](https://docs.google.com/spreadsheets/d/1Ql5xhrRnuTcqdoXp9yyQHUpebRXSUE660mhOyxwKBmc/edit?usp=sharing)** *(View-only)*

---

## 🧑‍💻 How to Run the Code
You can run this notebook directly in your browser without uploading files manually:

[![Open In Colab](https://colab.research.google.com/drive/1IwirN6BluD0vVFfGd7NBKM7vq5tjLFy5?usp=sharing)](https://colab.research.google.com/drive/1IwirN6BluD0vVFfGd7NBKM7vq5tjLFy5?usp=sharing)

---

## 👥 Team
This project was executed collaboratively by **Group of MBA Finance, Chitkara Business School**, with all six members contributing equally across data extraction, Python schema mapping, AUM bridge reconciliation, dashboard design, and financial analysis:
* **[Aditya Prakash](https://linkedin.com/in/iamadityaprakash)**
* **[Amit Narayan Dubey](https://linkedin.com/in/amit-dubey-8339233a0)**
* **Ayush Tripathi**
* **Aashna Sangal Pal** 
* **Jiya** 
* **[Manya Vig](https://linkedin.com/in/manyavig)**


---

## 🤖 AI Assistance & Methodology Acknowledgement

In alignment with modern financial analytics workflows, **Gemini** was utilized within **Google Colab** and **Google Sheets** to accelerate Python pipeline scripting, regex schema-mapping, and dashboard formula structuring. All financial outputs, category reconciliations, and AUM bridge calculations were independently verified and audited by our group against official AMFI monthly reports.

