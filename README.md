# Mutual Fund Flow Intelligence (AMFI)
**32 months of Indian mutual fund flows and AUM, April 2024 – November 2026**
 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AdityaPrakashvs/amfi-mutual-fund-flow-intelligence/blob/main/MF_Flow_AMFI_Capstone_Lifecycle.ipynb)
[![Google Docs](https://img.shields.io/badge/Live_Capstone-Google_Docs-00a887?style=flat&logo=googledocs)](https://docs.google.com/document/d/1_dSxirbVM3JKSVaS0ovxYmEukjz-p7OwXREaEgYc_so/edit?usp=sharing)
[![NotebookLM](https://notebook.google.com/assets/notebooklm.svg)](https://notebook.google.com/notebook/34f54923-0c86-46ad-9140-67441375d341)
[![NotebookLM](https://shields.io<USER>%2F<REPO>%2F<BRANCH>%2Fassets%2Fnotebooklm.svg&logoColor=white)](https://notebook.google.com/notebook/34f54923-0c86-46ad-9140-67441375d341)
[![Google Sheets Dashboard](https://img.shields.io/badge/Live_Dashboard-Google_Sheets-00a887?style=flat&logo=googlesheets)](https://docs.google.com/spreadsheets/d/1zg2HtNz0uBQlMDYgACRFe0vgEBIu5hQm8SYmypLuZJ8/edit?usp=sharing) 
## Objectives
1. Find where investor money moved across asset classes and categories.
2. Split the change in Assets Under Management (AUM) into investor net flows and other changes.
3. Build a repeatable pipeline that handles AMFI's category changes and reconciles with its printed totals.
 
## Data
AMFI monthly reports, open-ended schemes only, in ₹ crore. The 32 files are in `data/`, grouped by financial year.
 
## Methodology
1. **Extract:** read each report's category rows and printed open-ended total.
2. **Audit:** check missing values, duplicates, inflow − redemption = net flow, and category sums against AMFI totals.
3. **Align:** map old and new category names to standard groups and categories.
4. **AUM bridge:** Other change = change in AUM − net flow.
5. **Analyse:** dashboard charts and summary questions.
 
All 32 months reconcile with the printed totals (differences round to zero). In the August 2025 file, the Credit Risk Fund row has a text label instead of its serial number, so the code also matches it by name.
 
## Findings
**AUM** rose 55.67%, from ₹56.99 lakh crore (end April 2024) to ₹88.72 lakh crore (end November 2026). Of the ₹31.73 lakh crore increase from May 2024, net flows account for ₹18.45 lakh crore (58%) and other changes for ₹13.28 lakh crore (42%).
 
**Net flows by group (32 months)**
 
| Group | Net flow (₹ lakh crore) |
|---|---|
| Equity | 9.86 |
| Index, ETF and FoF | 4.61 |
| Hybrid | 3.45 |
| Debt | 2.83 |
| Solution | 0.09 |
 
**Mix shift:** equity rose from 43.4% to 46.2% of AUM, while debt fell from 25.6% to 21.0%.
 
**Largest category inflows:** Liquid Fund (₹2.65 lakh crore), Other ETFs incl. silver (₹2.56 lakh crore), Sectoral and Thematic (₹1.86 lakh crore).
 
**Largest category outflows:** Banking and PSU Debt (₹25,401 crore), Short Term (₹18,693 crore), Corporate Bond (₹15,590 crore).
 
**Latest month:** equity net inflow fell to ₹6,929 crore in November 2026 from ₹32,994 crore in October. Inflows fell and redemptions rose. Large Cap and Sectoral and Thematic saw net outflows.
 
![Dashboard](portfolio_dashboard_seaborn.png)

![Dashboard](finance_dashboard.png)
## How to run
Open the notebook in Colab and choose **Runtime → Run all**. To run locally, install `pandas numpy matplotlib seaborn xlrd openpyxl jupyter`. To add a month, place its report in the matching `data/` folder using the same file name pattern, and update the written month references.
 
## Limitations
- "Other change" is a residual. It includes market movement, reclassifications and other adjustments, so it is not a pure market return.
- Category mapping across the August 2026 changes relies on name rules; new categories have only four months of history.
- Net flows do not show why investors moved money, or separate retail from institutional investors.
 
## Team
Group 3, MBA Finance, Chitkara Business School:
* **[Aditya Prakash](https://linkedin.com/in/iamadityaprakash)**
* **[Amit Narayan Dubey](https://linkedin.com/in/amit-dubey-8339233a0)**
* **[Ayush Tripathi](https://www.linkedin.com/in/ayushhtripathi)**
* **[Aashna Sangal Pal](https://linkedin.com/in/aashnasangalpal10)**
* **[Jiya]()**
* **[Manya Vig](https://linkedin.com/in/manyavig)**
 
## AI assistance
Gemini was used in Google Colab and Google Sheets for scripting and formulas. Claude was used for documentation and to identify and fix the August 2025 extraction gap.
 
