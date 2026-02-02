# Forecasting Jumlah Sepeda Motor di DKI Jakarta (ARIMA)

## Overview
This project aims to forecast the number of motorcycles in Jakarta using
time series analysis with the ARIMA model.

## Objective
- Analyze historical motorcycle growth trends
- Build an ARIMA forecasting model
- Predict the number of motorcycles for the next period

## Dataset
- Annual motorcycle data in Jakarta
- Target variable: Jumlah Sepeda Motor

## Methodology
- Data preprocessing & datetime parsing
- Stationarity test using Augmented Dickey-Fuller (ADF)
- Parameter identification using ACF & PACF
- ARIMA modeling (1,2,1)
- Forecasting and evaluation using MAPE

## Result
The ARIMA(1,2,1) model predicts that the number of motorcycles in Jakarta
in 2023 will reach approximately **17.9 million units**.

## Tools
- Python
- Pandas, NumPy
- Statsmodels
- Matplotlib, Plotly

## Conclusion
The forecasting result can support transportation planning and policy
decision-making related to vehicle growth management.
