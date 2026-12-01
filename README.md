# econ3916-lab21-arima-prophet
# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective

I used ARIMA and Prophet to forecast U.S. inflation and compared their forecasting performance.

## Methodology

- I retrieved monthly U.S. CPI (CPIAUCSL) data from FRED from January 1990 to July 2026, filled the missing observation in October 2025 using interpolation, and applied a log transformation.
- I examined ACF and PACF plots to identify potential ARIMA orders.
- I held out the last 24 months as the test set and used `auto_arima` to select the model based on AIC.
- I used the Ljung-Box test to check for remaining autocorrelation in the residuals.
- I fitted Prophet using the same training data and compared both models using MASE.
- I wrote an `expanding_mae()` function to refit ARIMA before each test month and compare its one-month-ahead forecasts with the naive forecast.
- I examined Prophet's changepoints to identify changes in the CPI trend.

## Key Findings

- The selected model was ARIMA(0, 1, 2), with an AIC of -3821.21.
- The Ljung-Box p-values at lags 6, 12, 18, and 24 were 0.580278, 0.003352, 0.001321, and 0.002197, respectively. These results showed that some autocorrelation remained in the residuals.
- ARIMA had a MASE of 1.2564, while Prophet had a MASE of 1.9529. ARIMA performed better on the 24-month forecasts. However, both MASE values were above 1, and the naive benchmark used a shorter forecast horizon.
- Using an expanding window, ARIMA achieved a one-month-ahead MAE of 0.00140, compared with 0.00283 for the naive forecast. ARIMA performed better when both methods used the same forecast horizon.
- Prophet identified changepoints around the Great Recession. However, it could not place changepoints during COVID-19 or the 2021–2022 inflation surge because its last candidate changepoint was in August 2017.
