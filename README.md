# Understanding the U.S. Economy Through Unemployment, Inflation, and Interest Rates

ECON 3015A | Programming for Economics and Analytics  
Cal Poly | Fall 2026

## Project Overview

How has the relationship between unemployment and inflation changed over time, and what can interest rates tell us about economic conditions? This project looks at monthly U.S. economic data from 2010 to 2025. These indicators matter because employment, the cost of living, and borrowing conditions affect both households and businesses.

## Data and Methodology

I use three Federal Reserve Economic Data (FRED) series: the unemployment rate (UNRATE), Consumer Price Index (CPIAUCSL), and Federal Funds Effective Rate (FEDFUNDS). I calculate year-over-year inflation from CPI, align the data by month, and use Python, pandas, and matplotlib to calculate correlations and visualize trends. The baseline covers January 2010 through December 2025, with 191 usable observations after excluding October 2025 due to missing data.

## My Contribution

The classroom starter compared unemployment and inflation. In my earlier milestones, I divided the baseline into 2010–2019 and 2020–2025 and checked the inflation calculation and date alignment. For the final project, I added the federal funds rate and compared all three indicators over the same periods. I also checked that the added data did not change the baseline sample or its original correlation.

## Results

| Period | Months | Unemployment and inflation | Interest rate and inflation | Interest rate and unemployment |
|---|---:|---:|---:|---:|
| 2010–2025 | 191 | -0.351 | 0.267 | -0.583 |
| 2010–2019 | 120 | 0.201 | 0.194 | -0.712 |
| 2020–2025 | 71 | -0.523 | -0.132 | -0.521 |

The unemployment-inflation relationship was weakly positive before 2020 but negative from 2020 onward. This shows why the overall correlation of -0.351 does not describe every period equally. Adding the interest rate provides more context: rates were low during the pandemic, inflation rose, and interest rates later increased. These patterns describe historical associations rather than causal effects.

![Line chart of unemployment, inflation and federal funds rate from 2010 to 2025](economic_indicators.png)

![Scatterplot of unemployment and inflation before and after 2020](period_comparison.png)

## Conclusions and Limitations

The relationship between economic indicators changes across time periods. Comparing several measures provides a more complete picture of economic conditions than relying on one number. This analysis does not establish causation, control for supply shocks or government spending, or measure delayed monetary policy effects. Further work could examine lagged relationships or incorporate additional indicators such as GDP growth.

## Project Resources

- [Final Jupyter Notebook](ECON3015A_Final_Project.ipynb)
- [Original open-source project](https://github.com/WizardNox/FRED-Economic-Data-Analysis)
- [FRED unemployment rate](https://fred.stlouisfed.org/series/UNRATE)
- [FRED Consumer Price Index](https://fred.stlouisfed.org/series/CPIAUCSL)
- [FRED Federal Funds Effective Rate](https://fred.stlouisfed.org/series/FEDFUNDS)
- [Federal funds rate table](https://fred.stlouisfed.org/data/FEDFUNDS)

The notebook builds on the ECON 3015A classroom starter. The original unemployment and CPI files were supplied for the course, and the federal funds rate extract was transcribed from FRED's official table. The notebook contains the documentation and AI use logs.

This project was completed as part of ECON 3015A at California Polytechnic State University.
