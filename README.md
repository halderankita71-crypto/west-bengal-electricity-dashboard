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

## What is inside the workbook

- **Executive Dashboard:** 17 KPI cards grouped into Consumption & Billing, AC & Usage Intensity, and Customers & Providers. It also has district and provider slicers, pivot charts and the forecast chart.
- **Consumption data:** a 1,000-customer dataset with district, provider, appliance counts, meter readings and units consumed.
- **Forecast:** a 3-month units forecast using Excel's exponential smoothing (ETS) with 95% confidence bounds, plus a trend check.
- **Supporting sheets:** pivot table sheets, tariff reference and bill-level data that feed the dashboard.

## Features

- Slicers for **District** and **Electricity Provider** that filter the connected charts
- Pivot charts for district-wise units, average bills, average units, usage bands by provider, revenue share by provider and top 5 districts
- KPI cards driven by formulas and `GETPIVOTDATA`
- 3-month consumption forecast with upper and lower confidence bounds
- Dark theme with a consistent colour scheme: amber for bills, blue for units, teal for providers and AC

## Tools and Excel skills used

Pivot tables, pivot charts, slicers, Power Query, Forecast Sheet (ETS), `GETPIVOTDATA`, `IF`, `SUMIF`, `COUNTIF`, lookup functions, custom number formats and dashboard design.

## How to use

1. Download the Excel file from this repository.
2. Open it in **Microsoft Excel** (desktop version recommended, because slicers and pivot charts do not work fully in browser viewers).
3. If prompted, click **Enable Editing**, then use the slicers on the **Executive Dashboard** sheet.
4. To refresh after changing data, go to **Data > Refresh All**.

## Notes

- The forecast shown on the dashboard is a picture of the chart from the Forecast sheet, so it does not update automatically.
- The dataset is for learning and portfolio purposes.

## Author

Made by [halderankita71-crypto](https://github.com/halderankita71-crypto).
