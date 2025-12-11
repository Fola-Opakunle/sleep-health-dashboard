# Sleep Health Dashboard – Power BI

## Overview

This project is an interactive Power BI dashboard exploring how sleep duration and quality
relate to different health and lifestyle indicators. It helps users quickly spot patterns
across age groups, gender, and habits to identify potential risk groups.

The focus is on turning rows of sleep data into a clear, visual story.

## Dataset

The dashboard is based on a sleep health dataset containing columns such as:

- **Sleep Duration**
- **Sleep Quality**
- **Age**
- **Gender**
- **Physical Activity Level**
- **Stress Level**
- **BMI / Health Categories** (depending on the version of the dataset)

> dataset (`data/sleep_health_sample.csv`) or instructions on how to download the full
> dataset from its original source.

## Features

- Overview of average sleep duration and quality
- Breakdown of sleep metrics by age group and gender
- Simple visuals for lifestyle indicators (e.g., activity level, stress level)
- Filters/slicers so users can explore different segments

## Tech Stack

- **Power BI Desktop**
- Basic **DAX** (measures) and **Power Query** for data shaping

## Files

- `sleep_health_dashboard.pbix` – Main Power BI report file  
- `data/sleep_health_sample.csv` – Optional sample dataset  
- `screenshots/overview.png` – Main dashboard view  


## How to Use

1. Open `sleep_health_dashboard.pbix` in **Power BI Desktop**.
2. If the dataset path has changed, update the data source:
   - Go to **Transform data** → **Data source settings** → **Change Source**.
3. Refresh the data.
4. Use slicers to filter by:
   - Age group
   - Gender
   - Activity level
   - Other relevant fields in the dataset

## Example Measures (DAX)

```DAX
Average Sleep Duration = AVERAGE('SleepData'[SleepDuration])

Average Sleep Quality = AVERAGE('SleepData'[SleepQuality])
```
## What Could Be Improved
- **Add drill-through pages** so users can explore how sleep patterns differ across demographic segments.
- **Include forecasting or DAX measures** to highlight trends in sleep quality and potential risk factors.
