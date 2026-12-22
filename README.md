# Financial Health Dashboard

A Power BI report comparing 12 public companies from 2009 to 2023 on profitability, stability, cash flow and a revenue forecast.

![Financial health summary](Dashboard1.jpg)
![Position, cash flow and forecast](Dashboard2.jpg)

## Key figures

Amounts in the source file are in millions of US dollars, so 12.21M on the dashboard means $12.21 trillion.

| Metric | Value |
| --- | --- |
| Combined revenue | $12.21 trillion |
| Combined net income | $1.98 trillion |
| Combined EBITDA | $3.25 trillion |
| Net margin | 16.2% |
| Average ROE | 12.43% |
| Average ROA | 7.78% |

## What the data says

* **Three companies keep 77% of the profit:** Apple 34.4%, Microsoft 24.4% and Google 17.8%.
* **Amazon grew the most and kept the least:** revenue up 21 times from 2009 to 2022, with a 3.1% net margin over the period and a $2.7B loss in 2022.
* **Combined revenue grew about four times,** from $392B in 2009 to $1.64T in 2022.
* **Google had the strongest equity in 2022** at $256B, ahead of Microsoft ($167B) and Amazon ($146B).

## Reading the charts correctly

* 2023 holds only Microsoft and Nvidia, so the fall in that year is not real. The forecast starts from that point and should be read as a demonstration of the method.
* The profit margin trend adds up company margins, so it shows direction and not a percentage.
* Shareholder equity by company is summed over all years.

## Companies

Apple, Microsoft, Google, Amazon, Nvidia, Intel, PayPal, McDonald's, Barclays (BCS), AIG, PG&E (PCG), Sears Holdings (SHLDQ)

## Files

* `financial analysis.pbix`: the Power BI report
* `dataset.xlsx`: yearly statements by company

## Tools

Power BI, Power Query, DAX, data modeling
