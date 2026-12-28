# Forecasting WTI Crude Oil Returns

[Open the interactive dashboard]("https://ubrmfjmjc9mcwxjzvlmxp7.streamlit.app/")

> The public demo uses a historical snapshot from December 26, 2026. Live refreshes and Gemini are disabled.

I built a Python and Streamlit dashboard to forecast monthly returns on West Texas Intermediate (WTI) crude oil. I started with about 20 variables, explored thousands of potential predictors and ended up keeping just two.

![Executive overview showing the WTI spot price and the December and January forecasts](images/executive-overview.png)

## How I built it

I checked correlations, time lags and overlap between variables to select nine inputs for my first Random Forest, including oil inventories, industrial production and U.S. dollar strength.

I wrote reusable Python functions to pull data through APIs. With Codex, I turned 292 economic time series into 7,894 potential predictors, including monthly changes and rolling averages.

The dashboard lets users compare forecasts, test scenarios and check data quality. I also integrated Google’s Gemini API for on-demand market briefings.

![Scenario simulation showing the OLS response to lower inflation-adjusted retail sales](images/scenario-simulation.png)

## Results and limitations

I tested ordinary least squares (OLS), Ridge, Lasso and Random Forest models over 84 validation months. My baseline assumed no change in oil prices.

| Measure | Baseline | OLS | Diversified Random Forest |
| --- | ---: | ---: | ---: |
| Mean absolute error | 8.56 | 8.53 | 8.42 |
| Root mean squared error | 13.97 | 12.18 | 13.80 |
| Correct direction | — | 56% | 56% |

*Errors are in percentage points of monthly return.*

The diversified Random Forest had the lowest mean absolute error. I chose OLS for its simplicity and lower root mean squared error, which gives larger misses more weight. OLS beat the baseline by 12.8% on that measure.

My final model used the previous month’s closing WTI price and inflation-adjusted U.S. retail and food services sales relative to their 12-month average. In the April–November 2026 holdout, it got the direction right in four of eight months and underestimated returns by 2.85 percentage points on average. That short test and gaps in historical release dates limited what I could conclude.

![Model performance over 84 validation months for OLS, the diversified Random Forest and the zero-return baseline](images/model-performance.png)

## What I learned

I’d often heard how hard it is to beat the market. I saw why when I tried to anticipate sudden price swings. I tested inventory pressure, options-implied volatility, geopolitical risk and past forecast errors without finding a reliable early warning.

AI saved me time and gave me room to follow my curiosity. I even explored whether German car registrations could help predict U.S. crude oil returns. The more I understood the market and the statistics, the better I could direct the research and judge which results were worth pursuing.
