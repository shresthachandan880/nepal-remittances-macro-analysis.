# Remittances, Money Supply, and Economic Growth in Nepal (2000–2025)

An exploratory macroeconomic data analysis project in Python examining how personal remittances, broad money, inflation, and GDP growth moved in Nepal between 2000 and 2025 using World Bank Open Data.

## Dataset & Variables
* **GDP Growth (`NY.GDP.MKTP.KD.ZG`)**: Annual percentage growth rate of GDP
* **Personal Remittances (`BX.TRF.PWKR.DT.GD.ZS`)**: Personal remittances received (% of GDP)
* **Broad Money (`FM.LBL.BMNY.GD.ZS`)**: Broad money supply (% of GDP)
* **Inflation (`FP.CPI.TOTL.ZG`)**: Consumer price inflation (annual %)

## Key Takeaways
* **Remittances and Broad Money (`r = 0.76`):** Both series grew steadily from 2000 to 2025, showing a strong positive correlation as remittance inflows expanded liquidity in Nepal's banking system.
* **Same-Year GDP Growth (`R² = 0.029`):** In a simple OLS regression, same-year remittances, broad money, and inflation explained very little of the year-to-year swings in GDP growth, largely because single-year growth was heavily affected by external shocks (such as the 2015 earthquake and the 2020 COVID-19 pandemic).

## Tools Used
* Python (`pandas`, `numpy`, `matplotlib`, `statsmodels`) in Google Colab

![Nepal Macroeconomic Indicators](nepal_macro_2x2_summary.png)
