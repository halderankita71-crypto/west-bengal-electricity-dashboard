<img width="81" height="25" alt="image" src="https://github.com/user-attachments/assets/624b8b2a-8781-4839-8adc-d4fde8024500" /># West Bengal Electricity Dashboard

An interactive Excel dashboard that analyses electricity bills and energy consumption for **1,000 households across 23 West Bengal districts**, served by **CESC** and **WBSEDCL**. All money values are in ₹ (INR).

## Highlights

<img width="907" height="840" alt="image" src="https://github.com/user-attachments/assets/865be5d4-7ad9-44f9-b50f-6aef1a36f064" />

<img width="916" height="499" alt="image" src="https://github.com/user-attachments/assets/a3df14f0-b466-4669-a4bf-6f3d3e4dc5da" />


| Metric | Value |
|---|---|
| Total bills | ₹11,20,512 |
| Average bill per customer | ₹1,120.51 |
| Average units per household per month | 174.0 kWh |
| AC penetration | 18.7% |
| Average units with AC vs without AC | 379.2 kWh vs 126.8 kWh (+252.4 kWh) |
| High consumers (above 300 units) | 16.3% of households |
| Customer share | WBSEDCL 85.7%, CESC 14.3% |
| Forecast (Apr-26 to Jun-26) | about 160 to 164 kWh per month |

# ⚡ Electricity Bills & Energy Consumption Analytics Dashboard
### West Bengal households · CESC & WBSEDCL · ₹ INR · Excel (Power Query, Pivot Tables, Slicers, FORECAST.ETS)

An interactive Excel analytics project that turns household electricity meter readings and bills into usage insights, a 17-KPI executive dashboard, and a 3-month units forecast. It covers **1,000 households across 23 districts**, served by two utilities (**CESC**, mostly urban Kolkata, and **WBSEDCL**, the rest of the state).

> **Main file:** `Electricity_Dasboard_Updated.xlsx`
> **Presentation:** `Electricity_Analytics_Consulting_Deck.pptx` (15-slide consulting-style deck)

![Dashboard preview](docs/screenshots/executive-dashboard.png)

---

## 📑 Table of contents
1. [Project overview](#1-project-overview)
2. [Business problem and objectives](#2-business-problem-and-objectives)
3. [Key results at a glance](#3-key-results-at-a-glance)
4. [Dashboard walkthrough](#4-dashboard-walkthrough)
5. [Dataset](#5-dataset)
6. [Workbook structure](#6-workbook-structure)
7. [Methodology](#7-methodology)
8. [Key insights](#8-key-insights)
9. [Forecast: method, results, statistics](#9-forecast-method-results-statistics)
10. [Recommendations](#10-recommendations)
11. [Ask the dashboard (Q&A)](#11-ask-the-dashboard-qa)
12. [Optional: Gemini forecast chatbot](#12-optional-gemini-forecast-chatbot)
13. [How to use](#13-how-to-use)
14. [Repository structure](#14-repository-structure)
15. [Excel skills demonstrated](#15-excel-skills-demonstrated)
16. [Assumptions and limitations](#16-assumptions-and-limitations)
17. [Future improvements](#17-future-improvements)
18. [Author and licence](#18-author-and-licence)

---

## 1. Project overview
Household electricity bills in West Bengal are slab-based, so a household's bill depends directly on how many units it uses. This project:

- Cleans and joins customer, appliance, meter-reading and bill data (Power Query and lookup formulas).
- Calculates bills using slab tariffs for CESC and WBSEDCL.
- Segments households by district, provider, usage band, AC ownership and urban/rural.
- Builds an executive dashboard with **17 KPI cards**, **8 chart panels** and **3 slicers**.
- Forecasts average monthly usage for **Apr–Jun 2026** with Excel's `FORECAST.ETS` and a 95% confidence band.
- Includes a plain-language **Ask Dashboard** Q&A sheet, and an optional Gemini-powered forecast chatbot.

## 2. Business problem and objectives
**Problem:** Where is electricity demand concentrated, who drives the bills, and where is usage heading?

| # | Objective | Answered by |
|---|-----------|-------------|
| 1 | Understand consumption and billing across districts and utilities | District and provider pivots and charts |
| 2 | Identify high-use segments and the effect of air conditioning | Usage bands, AC KPIs |
| 3 | Track the usage trajectory over 12 months | Monthly trend chart, `SLOPE`, `RSQ` |
| 4 | Forecast the next three months with uncertainty | `FORECAST.ETS` and `FORECAST.ETS.CONFINT` |
| 5 | Suggest practical actions | Section 10 |

## 3. Key results at a glance

| KPI | Value |
|---|---|
| Households / districts / utilities | 1,000 / 23 / 2 |
| Total billed | ₹11,20,512 (≈ ₹11.2 lakh) |
| Average bill per household | ₹1,120.51 |
| Total units consumed | 173,960 kWh |
| Average units per household per month | 173.96 kWh (median 138, so a few heavy users pull the mean up) |
| AC penetration | 18.7% (187 households) |
| Avg units with AC vs without AC | 379.2 vs 126.8 kWh, so **+252.4 kWh** |
| High consumers (> 300 kWh) | 16.3% (163 households) |
| Top-10% usage threshold | 359 kWh |
| CESC vs WBSEDCL customers | 14.3% (143) vs 85.7% (857) |
| Customers in Kolkata / CESC customers above 300 units | 51 / 44 |
| Top-5 districts, total units | 67,122 kWh (≈ 39% of all units) |
| Monthly trend (slope) | **−1.65 kWh per month** |
| Next-month forecast (Apr 2026) | **163.9 kWh** (95% range 136.8 to 191.1) |

## 4. Dashboard walkthrough
The **Executive Dashboard** sheet is organised into sections:

1. **Consumption and billing:** total bills, average bill, total units, average units per household, next-month forecast, monthly trend.
2. **Air conditioning and usage intensity:** AC penetration, average units with and without AC, AC impact, high consumers, top-10% threshold.
3. **Customers and providers:** CESC and WBSEDCL share, Kolkata customers, high users on CESC, top-5 district units.
4. **District consumption:** units by district and share of total units (District slicer).
5. **Bills and units by district:** average total bill and average units by district.
6. **Providers and top districts:** usage band by provider (Provider slicer), revenue share by provider, top 5 districts.
7. **Forecast:** monthly units with trend line and forecast.
8. **Ask your dashboard:** plain-language Q&A with 12 suggested questions.

**Slicers:** *District · unit charts*, *District · bills and unit averages*, *Electricity Provider · usage bands*.

## 5. Dataset
Synthetic/sample data for **1,000 households** (`WB-0001` to `WB-1000`).

| Table | Rows | Key columns |
|---|---|---|
| `Customer_Master` | 1,000 | Customer ID, District, Urban/Rural, Household Size, Distribution Provider |
| `Appliance_Consumption` | 1,000 | Customer ID, Appliance, Quantity, Wattage, Hours/day, Days/month, Monthly kWh |
| `Electricity_Bills` | 1,000 | Bill ID, Customer ID, District, Provider, Month, Units, Energy / Fixed / Surcharge / Duty charges, Total Bill |
| `Prediction_3_months` | 1,000 | Customer ID, Provider, Month, Previous and Current Reading, Units Consumed |
| `District_Summary` | 23 districts + total | Households, urban/rural, CESC/WBSEDCL households, avg units, avg bill, annual units, % with AC / refrigerator / geyser |
| `merged_energy_consumption_data` | 1,000 | Joined table with counts of 10 appliance types (fans, lights, AC, fridge, TV, washing machine, geyser, pump, mixer-grinder, computer) and the KPI calculation cells |
| `Tariff_Reference` | 2 slab tables + parameters | Slab starts, rates, fixed charge, surcharge, duty % |

## 6. Workbook structure
| Sheet | Visibility | Purpose |
|---|---|---|
| **Executive Dashboard** | Visible | KPI cards, charts, slicers, Q&A block |
| **merged_energy_consumption_data** | Visible | Joined household table and KPI calculation cells (column X) |
| **Forecast** | Visible | 12-month series, forecast, confidence bounds, trend statistics |
| **Prediction 3 month datas** | Visible | Meter readings with month assignment (source of the monthly series) |
| **Predict_tariff_rate** | Visible | Alternative tier-rate parameters used for bill prediction |
| **Ask Dashboard** | Visible | Plain-language Q&A prototype |
| Electricity Bill, Tariff Reference, District Summary, Customer Master, Appliance Consumption | Hidden | Source tables (Power Query connections) |
| District wise total unit, Band Usage by providers, Top 5 districts, usage band, Average of bills and units, Revenue share by Providers | Hidden | Pivot tables feeding the dashboard charts |

> Hidden sheets can be shown with *right-click a tab → Unhide*.

## 7. Methodology

### 7.1 Data preparation
- Source tables loaded and cleaned with **Power Query** (7 query connections).
- Sheets joined on **Customer ID**; appliance counts merged per household.
- A `Month` column and `Units Consumed = Current Reading − Previous Reading` for each household.

### 7.2 Billing logic (slab tariffs, illustrative)
| Provider | Slab 1 | Slab 2 | Slab 3 | Slab 4 | Fixed | Surcharge |
|---|---|---|---|---|---|---|
| **WBSEDCL** | 0–102: ₹5.00 | 102–300: ₹6.00 | 300–500: ₹7.00 | 500+: ₹7.50 | ₹25 | ₹0.35/kWh |
| **CESC** | 0–100: ₹5.50 | 100–300: ₹6.50 | 300–500: ₹7.50 | 500+: ₹8.00 | ₹30 | ₹0.40/kWh |

```text
Energy charge = Σ (units in slab × slab rate)
Duty          = 5% × (Energy charge + Fixed charge)
Total bill    = Energy + Fixed + Surcharge + Duty
```
**Worked example (BILL-00001, WBSEDCL, 164 units):**
102 × 5 + 62 × 6 = **₹882** energy + ₹25 fixed + 164 × 0.35 = ₹57.40 surcharge + 5% × (882 + 25) = ₹45.35 duty = **₹1,009.75**.

### 7.3 Segmentation
District · Provider · Usage band (Low / Medium / High) · AC ownership · Urban vs Rural.

### 7.4 KPI formulas (examples)
```excel
AC penetration        =(COUNTIF(K2:K1001,">0")/COUNTA(A2:A1001))*100
CESC share            =(COUNTIF(S2:S1001,"CESC")/COUNTA(S2:S1001))*100
AC impact (extra kWh) =Avg units with AC − Avg units without AC
Next-month forecast   =Forecast!D18
Monthly trend         =Forecast!B24            (SLOPE of monthly averages)
Totals from pivots    =GETPIVOTDATA("Units Consumed (kWh)", 'District wise total unit'!$A$3)
```

## 8. Key insights
1. **Demand is concentrated.** Five districts (North 24 Parganas, Murshidabad, South 24 Parganas, Kolkata, Hooghly) use about 39% of all units.
2. **Kolkata is the most intensive.** Households use about 228 kWh a month (average bill ₹1,613) against about 110 kWh in Kalimpong, roughly 2×.
3. **A small segment drives revenue.** The 16.3% of households above 300 kWh generate **39.7% of total billing** and hold 37.2% of units.
4. **AC is the clearest usage driver.** AC homes use about 3× the units of non-AC homes (379 vs 127 kWh).
5. **Urban households use more.** 222 kWh on average, against 153 kWh for rural households.
6. **CESC is a smaller but higher-value base.** 14.3% of customers produce **20.9% of revenue**; average bill ₹1,636 vs ₹1,035, and 31% of CESC customers are high users (WBSEDCL: 14%).
7. **Bills follow units almost perfectly.** Correlation between units and total bill is **0.996**; 87.6% of every bill is the energy charge, so lowering bills means lowering units.

## 9. Forecast: method, results, statistics

### Method
1. Average units per household for each of **12 months** (Apr-2025 to Mar-2026) in `Forecast!B6:B17`.
2. Trend check with `SLOPE`, `INTERCEPT`, `RSQ` on month number 1 to 12.
3. Forecast Apr–Jun 2026:
```excel
Forecast =FORECAST.ETS(A18, $B$6:$B$17, $A$6:$A$17, 1, 1)
Lower    =D18 − FORECAST.ETS.CONFINT(A18, $B$6:$B$17, $A$6:$A$17, 0.95, 1, 1)
Upper    =D18 + FORECAST.ETS.CONFINT(A18, $B$6:$B$17, $A$6:$A$17, 0.95, 1, 1)
```
Seasonality is set to automatic, but 12 points are too few for Excel to detect a reliable seasonal pattern.

### Forecast (kWh per household per month)
| Month | Forecast | Lower (95%) | Upper (95%) |
|---|---|---|---|
| Apr-2026 | 163.9 | 136.8 | 191.1 |
| May-2026 | 162.3 | 131.9 | 192.6 |
| Jun-2026 | 160.6 | 127.3 | 193.9 |

At the sample's average realised rate of ≈ ₹6.44 per kWh, that is roughly ₹1,056 per bill in April, easing to about ₹1,034 in June. This is indicative only.

### What the statistics mean
| Statistic | Value | Plain-language meaning |
|---|---|---|
| Slope | −1.65 kWh/month | Usage drifts down about 0.9% a month |
| Intercept | 184.2 | Starting level of the trend line |
| R² | 0.22 | Time explains only 22% of month-to-month movement |
| Correlation with time | −0.47 | Moderate negative link |
| p-value of the slope | 0.124 | Not significant at 5%, so a flat trend cannot be ruled out |
| In-sample error | RMSE ≈ 10.8 kWh, MAPE ≈ 5.3% | The fitted line misses actuals by about 11 kWh (5%) on average |
| Confidence band | about ±27 kWh (Apr) to ±33 kWh (Jun) | Uncertainty widens with the horizon |

*p-value, RMSE and MAPE were calculated separately from the 12 monthly averages; they are not cells in the workbook.*

**Reading:** the direction is gently down, but the evidence is weak. Without the unusually high April-2025 month, the slope shrinks to about −0.6 kWh/month (p ≈ 0.53). Treat the forecast as a **flat-to-slightly-lower range**, not a precise promise.

## 10. Recommendations
| # | Action | Evidence |
|---|---|---|
| 1 | Target AC-heavy and high-use homes with efficiency programmes | AC adds about 252 kWh a month; 16.3% of homes drive 39.7% of billing |
| 2 | Send slab-aware bill alerts near 100 and 300 units | Rates step up at those thresholds; 163 homes exceed 300 units |
| 3 | Run an urban programme for CESC (peak-time pricing, rooftop solar) | Kolkata 228 kWh per home; CESC average bill ₹1,636 |
| 4 | Plan capacity and outreach by district, starting with the top five | Five districts use 39% of units |
| 5 | Make the forecast decision-grade: 24+ months, seasonality, verified tariffs | R² 0.22 on 12 points; placeholder tariffs |

*Illustration:* a 10% cut by households above 300 kWh would reduce total units by about 3.7% (10% × 37.2%).

## 11. Ask the dashboard (Q&A)
The **Ask Dashboard** sheet and the block at the bottom of the Executive Dashboard answer plain-language questions with `IF` / `SEARCH` formulas, for example:

- *What is the average bill per customer?* · *How many total units were consumed?*
- *What is the AC penetration rate?* · *What is the AC impact in extra units?*
- *How many high-consuming customers use CESC?* · *Which district has the highest average bill?*
- *What is the next month forecasted usage?* · *Give me a dashboard overview*

> **Note:** this is **keyword matching, not generative AI**. It answers only the supported question patterns.

## 12. Optional: Gemini forecast chatbot
An optional add-on (separate files) lets you ask free-form questions about the forecast using the Google Gemini API.

| File | Purpose |
|---|---|
| `Electricity_Dashboard_Forecast_Chat.xlsx` | Workbook with the styled **Forecast_Chat** screen and **Chat_Log** history |
| `Gemini_Forecast_Chat_Module.bas` | VBA module (Ask, Clear, Summarise buttons and API call) |

**Setup (Windows Excel only):**
1. Save the workbook as **Excel Macro-Enabled Workbook (`.xlsm`)**.
2. `Alt + F11` → *File → Import File…* → select `Gemini_Forecast_Chat_Module.bas`.
3. Click inside `SetupButtons` and press `F5` once to draw the buttons.
4. Paste a free API key from [aistudio.google.com/apikey](https://aistudio.google.com/apikey) into cell `D6`.
5. Pick or type a question in `B12`, then click **Ask Gemini**. Every chat is saved in `Chat_Log`.

> ⚠️ **Security:** the API key is stored in the sheet in plain text. **Never commit a file containing your key to GitHub.** Clear cell `D6` before saving or sharing.

## 13. How to use
**Requirements:** Microsoft Excel 2016 or later / Microsoft 365 (Windows recommended). `FORECAST.ETS`, Power Query, pivot slicers and `GETPIVOTDATA` are used.

1. Download `Electricity_Dasboard_Updated.xlsx` and open it in Excel; click **Enable Content** if prompted.
2. Go to **Executive Dashboard**. Use the slicers to filter by district or provider.
3. Open **Forecast** to see the 12-month series, forecast and trend statistics.
4. Use **Ask Dashboard** to type questions.
5. To refresh the data: *Data → Refresh All*, then update the monthly averages in `Forecast!B6:B17`.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
```

## 14. Repository structure
```text
├── Electricity_Dasboard_Updated.xlsx            # Main workbook (dashboard, data, forecast, Q&A)
├── Electricity_Analytics_Consulting_Deck.pptx   # 15-slide presentation
├── Electricity_Dashboard_Forecast_Chat.xlsx     # Optional: Gemini chat screen
├── Gemini_Forecast_Chat_Module.bas              # Optional: VBA for the Gemini chat
├── docs/
│   └── screenshots/                             # Dashboard and forecast images
└── README.md
```

## 15. Excel skills demonstrated
- **Data prep:** Power Query, tables, lookup formulas, data cleaning
- **Analysis:** Pivot tables, pivot charts, slicers, `GETPIVOTDATA`
- **Formulas:** `IF`, `SUMIF`, `COUNTIF`, `COUNTA`, `AVERAGE`, `SEARCH`, `TEXT`, `VLOOKUP` / `HLOOKUP`
- **Statistics:** `SLOPE`, `INTERCEPT`, `RSQ`, `PERCENTILE`
- **Forecasting:** `FORECAST.ETS`, `FORECAST.ETS.CONFINT`, confidence bands
- **Design:** KPI cards, dark-theme dashboard, interactive filters
- **Automation (optional):** VBA, REST API call (Gemini), JSON handling

## 16. Assumptions and limitations
- **Tariffs are placeholders.** The `Tariff Reference` sheet is marked *not verified* against CESC, WBSEDCL or WBERC tariff orders, so ₹ figures are indicative.
- **Tariff parameters differ between sheets.** `Tariff Reference` uses 5% duty and a CESC slab break at 100 units; `Predict_tariff_rate` uses 4.7% duty and an offset of 99.5. Reconcile before relying on rupee projections.
- **One reading per household.** The `Electricity Bill` sheet holds a single billing month (Apr-2025), and the monthly series spreads households across months, so each month's average covers a **different group of about 83 households**. The trend therefore reflects sampling differences as well as real change.
- **Only 12 data points.** No reliable seasonality; wide confidence band; R² is low.
- **Forecast inputs are static values.** The 12 monthly averages in `Forecast!B6:B17` and the bill charge columns are stored values; refresh them manually if the data changes.
- **Sample data.** Results describe this 1,000-household sample, not the whole state.
- **Ask Dashboard** supports a fixed set of question patterns.
- **Gemini add-on** needs Windows Excel, internet, an API key, and is subject to Gemini free-tier limits.

## 17. Future improvements
- Track the **same households monthly** for 24+ months, then add seasonality and cross-validation.
- Replace placeholder tariffs with verified WBERC rates and link bills to the tariff table by formula.
- Add time-of-day usage and weather data (temperature) to explain AC-driven peaks.
- Add district-level forecasts and a scenario tool ("what if high users cut 10%?").
- Port to **Power BI** or Python (pandas, statsmodels) for automated refresh.

## 18. Author and licence
**Author:** `<Your Name>` · [GitHub](https://github.com/<your-username>) · [LinkedIn](<your-linkedin-url>) · `<your-email>`

**Licence:** `<MIT / CC BY 4.0 / All rights reserved>`. The data is synthetic/sample data for learning and demonstration. Tariffs are illustrative and not official.

⭐ If you find this project useful, please star the repo!
