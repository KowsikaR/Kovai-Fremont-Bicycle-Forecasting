# Kovai-Fremont-Bicycle-Forecasting
Bicycle traffic analysis and forecasting using Python and Random Forest
# Fremont Bridge Bicycle Traffic Analysis and Forecasting

## About This Project

This project is part of my Data Science practical assignment for Kovai.co.

I worked with historical bicycle traffic data from the Fremont Bridge in Seattle. My goal was to understand bicycle usage patterns and build a machine learning model to predict daily bicycle crossings for seven days.

I completed the analysis and forecasting using Python in Google Colab.

## Dataset

I collected the dataset from the Seattle Open Data portal.

The dataset contains hourly bicycle crossing counts from both sidewalks of the Fremont Bridge.

**Dataset details:**
- Data period: January 1, 2023 to November 30, 2026
- Total hourly records: 34,320
- Daily records after aggregation: 1,430
- Missing values in the Total column: 15

For forecasting, I used only the `Total` column, as required in the assignment.

[Download the original dataset](https://cos-data.seattle.gov/api/views/65db-xm6k/rows.csv?accessType=DOWNLOAD)

## What I Did

### 1. Exploring the Data

I started by checking the dataset, understanding its columns and identifying missing values and duplicate records.

I then cleaned the data and converted the hourly bicycle counts into daily totals.

During the analysis, I explored:
- How bicycle traffic changes over time.
- Which months have higher and lower traffic.
- Which days of the week are busier.
- How weekday and weekend traffic differ.

One interesting observation was that Tuesday had the highest average daily traffic, while Sunday had the lowest.

### 2. Building the Forecasting Model

For the forecasting task, I compared two approaches:

- **Seasonal Naive:** I used the previous week's bicycle counts as a simple baseline.
- **Random Forest:** I trained a machine learning model using previous traffic counts and calendar information such as weekday and month.

I used the last 28 days of historical data to compare the models.

## Model Results

Here is the comparison from my validation:

| Model | MAE | RMSE |
|---|---:|---:|
| Seasonal Naive | 1,136.14 | 1,529.77 |
| Random Forest | 923.73 | 1,353.42 |

Random Forest produced lower errors for both metrics. Based on these results, I selected it for the final seven-day forecast.

## Seven-Day Forecast

The model generated the following predictions:

| Date | Predicted Bicycle Crossings |
|---|---:|
| Dec 1, 2026 | 2,211 |
| Dec 2, 2026 | 2,164 |
| Dec 3, 2026 | 2,184 |
| Dec 4, 2026 | 1,810 |
| Dec 5, 2026 | 1,329 |
| Dec 6, 2026 | 1,129 |
| Dec 7, 2026 | 1,843 |

These values are model predictions and not actual observed counts.

## Tools I Used

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Statsmodels

## Project Files

- `Kovai_Fremont_Forecasting.ipynb` – Python notebook containing the analysis and forecasting code.
- `EDA_Report.md` – Summary of the exploratory data analysis.
- `Forecasting_Report.md` – Forecasting approach, model comparison and predictions.

## What I Learned

Through this project, I got practical experience in cleaning time-series data, exploring traffic patterns, creating useful features and comparing machine learning predictions with a baseline.

I also learned that a model should not be selected just because it is more advanced. Its performance needs to be compared with a simple baseline.

## Future Improvements

I would like to test the model using multiple validation periods and explore other forecasting techniques to see whether prediction accuracy can be improved.
