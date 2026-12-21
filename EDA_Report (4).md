# Exploratory Data Analysis of Fremont Bridge Bicycle Traffic

## 1. Introduction

For this assignment, I analysed bicycle traffic data collected
from the Fremont Bridge in Seattle. The main purpose of this
analysis was to understand how bicycle usage changes over time
and identify patterns that could help with forecasting.

The analysis covers the period from January 1, 2023,
to November 30, 2026.

## 2. Understanding the Dataset

The dataset contains hourly bicycle crossing records from
both sidewalks of the Fremont Bridge.

After filtering the required date range, I obtained
34,320 hourly records, covering 1,430 days.

During the initial data check, I found:
- 15 missing values in the Total column.
- No duplicate timestamps.
- No missing values in the Date column.

For this analysis, I used the Total column because it
represents the combined bicycle crossings from both sidewalks.

## 3. Data Cleaning

Before analysing the data, I converted the Date column
into datetime format and arranged the records in chronological
order.

There were 15 missing hourly readings in the Total column.
I handled these using time-based interpolation, followed
by forward-fill and backward-fill to ensure that no missing
values remained.

I then converted the hourly readings into daily totals.
After preprocessing, the dataset contained 1,430 daily
records with no missing values.

## 4. Exploratory Data Analysis

### 4.1 Monthly Traffic Analysis

I compared the average daily bicycle crossings across months
to understand seasonal changes.

Some important observations were:

- July 2026 recorded the highest average daily traffic,
  with approximately 4,943 crossings.
- August 2026 followed with approximately 4,642 crossings.
- June 2026 recorded approximately 4,623 crossings.
- December 2023 had the lowest average daily traffic,
  at approximately 1,268 crossings.

From these results, bicycle traffic appears to be higher
during summer months and lower during winter months.

### 4.2 Weekday Traffic Analysis

I also calculated the average number of bicycle crossings
for each day of the week.

| Day | Average Daily Crossings |
|---|---:|
| Tuesday | 3,480 |
| Wednesday | 3,430 |
| Thursday | 3,349 |
| Monday | 2,781 |
| Friday | 2,693 |
| Saturday | 2,173 |
| Sunday | 1,911 |

Tuesday had the highest average traffic, while Sunday
had the lowest.

An interesting observation is that weekday traffic
was generally higher than weekend traffic. This may
indicate that the bridge is frequently used for
regular commuting during weekdays.

### 4.3 Daily Traffic Analysis

The daily traffic chart shows how bicycle crossings
change throughout the analysis period.

Looking at daily values helps identify fluctuations
and understand how traffic varies from one day to another.
It also provides useful background for the forecasting task.

## 5. Key Observations

Based on the analysis, I identified the following patterns:

1. Bicycle traffic changes across different seasons.
2. Summer months generally have higher average traffic.
3. Winter months generally have lower average traffic.
4. Tuesday has the highest average weekday traffic.
5. Sunday has the lowest average weekday traffic.
6. Weekday traffic is generally higher than weekend traffic.

## 6. Conclusion

The analysis helped me understand the main patterns
in Fremont Bridge bicycle traffic.

The results show noticeable differences in traffic
between weekdays and weekends, as well as across seasons.
These observations are useful for understanding historical
bicycle usage and provide a foundation for the forecasting
models developed in the next part of the assignment.

