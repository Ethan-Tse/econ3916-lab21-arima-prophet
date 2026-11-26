# econ3916-lab21-arima-prophet
# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I fitted ARIMA and Prophet to U.S. consumer prices and compared how well each forecasts the last 24 months, including a fairer one-month-ahead comparison against a naive forecast.

## Methodology
- Pulled monthly U.S. CPI (CPIAUCSL) from FRED, January 1990 to July 2026, filled the one missing month (October 2025), and took logs.
- Read the ACF and PACF of the differenced log CPI to guess ARIMA orders before searching automatically.
- Held out the last 24 months and let auto_arima choose an order on the rest: ARIMA(0, 1, 2), AIC -3821.21.
- Tested the residuals with Ljung-Box at lags 6, 12, 18 and 24 (after dropping the first residual, which is not a real residual): p-values 0.5795, 0.0033, 0.0013 and 0.0022.
- Fitted Prophet on the same months and scored both 24-month forecasts with MASE: 1.2564 for ARIMA and 1.9659 for Prophet.
- Wrote a function, expanding_mae(), that refits ARIMA before each of the 24 test months and forecasts one month ahead.

## Key Findings
- The Ljung-Box test passes at lag 6 but fails at lags 12, 18 and 24, so some autocorrelation is left in the residuals, around lag 12.
- Both MASE values are above 1, but that compares a 24-month-ahead error with a one-month-ahead naive error, so it does not mean either model loses to a random walk.
- With both forecasts one month ahead, ARIMA refitted every month had a mean absolute error of 0.00140, against 0.00283 for the naive forecast (last month's value), a ratio of 0.495.
