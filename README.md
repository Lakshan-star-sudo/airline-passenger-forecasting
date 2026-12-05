# Airline Passenger Forecasting

A five-day time series forecasting mini-project using Python and the classic AirPassengers dataset (144 monthly observations, 1949–1960, in thousands of passengers).

## Objectives
- Explore trends and seasonal patterns using rolling statistics and decomposition.
- Test stationarity using ADF, differencing, ACF and PACF.
- Compare moving average, Holt-Winters, ARIMA and SARIMA models.
- Forecast monthly passenger demand for 1961.

## Results
Training: 1949–1958. Testing: 1959–1960 (chronological split).

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Holt-Winters | 28.98 | 32.49 | 6.39% |
| SARIMA | 39.45 | 43.19 | 8.52% |
| Moving average | 72.68 | 99.16 | 14.35% |
| ARIMA | 105.08 | 128.53 | 21.30% |

Holt-Winters achieved the lowest error on this test set. The 1961 forecast is a historical forecasting exercise, not verified actual demand.

## Getting started
```bash
pip install -r requirements.txt
jupyter notebook Airline_Passenger_Forecasting.ipynb
```
Run all cells in order from the project folder.

## Files
- `Airline_Passenger_Forecasting.ipynb`: analysis, models and visualizations
- `AirPassengers.csv`: historical dataset
- `model_metrics.csv`: model evaluation results
- `forecast_1961.csv`: future point forecasts
- `Airline_Passenger_Forecasting_Report.docx`: project report (if included)

## Dataset reference
[AirPassengers — R datasets documentation](https://stat.ethz.ch/R-manual/R-devel/RHOME/library/datasets/html/AirPassengers.html)

## Acknowledgment
This educational project was prepared with AI assistance.
