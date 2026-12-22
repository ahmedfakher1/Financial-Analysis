# Corporate Financial Health & Forecasting Dashboard

![Cover](cover.jpg)

**Twelve well-known companies, fifteen years of statements. Revenue makes the headlines, but three companies keep most of the profit.**

[See the full project on my portfolio](https://ahmedfakher-analytics.vercel.app/#/projects/financial-health-forecasting)

| Combined revenue | Combined net income | Net margin | Average ROE |
| --- | --- | --- | --- |
| **$12.21T** | **$1.98T** | **16.2%** | **12.43%** |

## Overview

A Power BI report comparing 12 public companies, from Apple, Microsoft, Google, Amazon and Nvidia to McDonald's, Barclays and AIG. One page covers profitability, the other covers stability, equity, cash flow and a revenue forecast.

**The problem:** A company can lead on revenue and still keep almost nothing. Profit, returns, debt and cash each tell a different story, and an investor needs to see them together.

**The goal:** Put profitability, returns, stability and cash flow side by side for every company, then extend the revenue trend with a range and not a single promise.

## Dashboard

![Power BI financial dashboard with a stability scatter plot, shareholder equity bars, cash flow comparison and a revenue forecast with confidence bands](Dashboard2.jpg)
*Financial position: stability, shareholder equity summed over all years, cash flow, and the forecast, which starts from an incomplete 2023.*

![Power BI financial summary page with six KPI cards, profit margin trend line, revenue and net income trend, and company profit bar charts](Dashboard1.jpg)
*Financial summary: six KPIs, yearly trends and profit by company. Amounts are in millions of dollars, and 2023 holds two companies only.*

## What the data says

* **Three companies keep 77% of the profit.** Apple earned 34% of all net income in the set, Microsoft 24% and Google 18%.
* **Amazon grew the most and kept the least.** Its revenue grew 21 times between 2009 and 2022, from $24.5B to $514B. Its net margin over the period was 3.1%, and it closed 2022 with a $2.7B loss.
* **Combined revenue grew about four times.** From $392B in 2009 to $1.64T in 2022.
* **Google had the strongest equity in 2022.** $256B, ahead of Microsoft at $167B and Amazon at $146B.

## Recommendations

* Judge companies on margin and cash flow next to revenue. Amazon and Apple look alike on one and very different on the other.
* Leave incomplete years out before reading a trend or running a forecast.

## Good to know

The fall in 2023 on the trend charts is not real: that year holds only two companies. The forecast starts from that low point, so it should be read as a demonstration of the method and not as a prediction. Dashboard labels show M because the source file is already in millions, so 12.21M means $12.21 trillion.

## The data and how it was prepared

161 yearly records for 12 companies from 2009 to 2023, with amounts in millions of US dollars. The file covers 11 or 12 companies in every year up to 2022, and only Microsoft and Nvidia in 2023.

* Loaded the yearly statements in Power Query and set the type of all 23 columns, so companies and years could be compared.
* Built DAX measures for revenue, net income, profit margin, average ROE and average ROA.
* Kept one row per company per year, so every chart follows the same filters.

## Files

* `financial analysis.pbix`: the Power BI report
* `dataset.xlsx`: yearly statements by company

## Tools

Power BI, Power Query, DAX
