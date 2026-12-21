# Daily Bicycle Traffic Forecasting – Fremont Bridge

## 1. Introduction

The aim of this task was to predict the daily number of
bicycle crossings on the Fremont Bridge for December 1–7,
2026, using historical bicycle traffic data.

I used the Total column, which represents the combined
crossings from both sidewalks.

## 2. Data Preparation

The hourly dataset covered January 1, 2023, to
November 30, 2026.

After cleaning and preprocessing, I converted the hourly
readings into daily totals. The final dataset contained
1,430 daily records, with no missing daily values.

## 3. Forecasting Approach

To evaluate the forecasting performance, I compared
two approaches.

### Seasonal Naive Baseline

This approach uses the bicycle crossing values from
the previous week to predict the corresponding days
in the following week.

I used this as a baseline because daily bicycle traffic
may follow a weekly pattern.

### Random Forest Regression

I also developed a Random Forest regression model.

The model used the following input features:

- Previous day's traffic (lag 1)
- Traffic from 7 days earlier (lag 7)
- Traffic from 14 days earlier (lag 14)
- Traffic from 28 days earlier (lag 28)
- Day of the week
- Month
- Day of the year

The model was evaluated using the last 28 days
of historical data.

## 4. Model Evaluation

I compared both models using Mean Absolute Error (MAE)
and Root Mean Squared Error (RMSE).

| Model | MAE | RMSE |
|---|---:|---:|
| Seasonal Naive | 1,136.14 | 1,529.77 |
| Random Forest | 923.73 | 1,353.42 |

The Random Forest model produced lower errors
than the Seasonal Naive baseline.

It reduced MAE by approximately 18.7% and RMSE
by approximately 11.5%.

Based on these validation results, I selected
Random Forest for the final forecast.

## 5. Seven-Day Forecast

After selecting the better-performing model,
I trained it using the complete historical daily dataset
and generated predictions for the requested seven days.

| Date | Predicted Bicycle Crossings |
|---|---:|
| December 1, 2026 | 2,211 |
| December 2, 2026 | 2,164 |
| December 3, 2026 | 2,184 |
| December 4, 2026 | 1,810 |
| December 5, 2026 | 1,329 |
| December 6, 2026 | 1,129 |
| December 7, 2026 | 1,843 |

The predictions show lower traffic over the weekend
compared with several weekdays.

## 6. Conclusion and Limitations

In this experiment, Random Forest performed better
than the Seasonal Naive baseline on both evaluation
metrics. The model was therefore selected for the
seven-day forecasting task.

The results suggest that recent traffic history and
calendar information can help predict bicycle crossings.

However, the evaluation was based on a single
28-day validation period. Testing the model across
multiple validation periods would provide a more
complete understanding of its performance.

