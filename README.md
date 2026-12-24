# Superstore Sales Dashboard (Power BI)

A Power BI dashboard of four years of Superstore sales (2015 to 2018). Sales grew every year, the Consumer segment brought in the most ($1.15M), California was the top state ($446.31K), and sales peak in November and December.

![Dashboard preview](dashboard/dashboard_screenshot.png)

## Key insights

- Sales grew steadily from 2015 to 2018.
- The Consumer segment had the highest sales, at $1.15M.
- California was the top state, at $446.31K.
- Sales climb through the year and peak in November and December. February was the lowest month ($59K across all regions and years) and November the highest ($350K).

## What's in the dashboard

- KPI cards for total sales, number of orders, average order value and the top state
- A line chart of total sales by month, and bar charts of sales by segment and by category
- Slicers for year, region and state

## Open it

[Download the PBIX file](https://drive.google.com/file/d/1dZoRGZSJoCQt2fzbFY27aSEeiwTzevTc/view?usp=drive_link) and open it in Power BI Desktop. A PDF export is in `dashboard/Dashboard_image.pdf`.

## Data and tools

- **Data:** [Superstore Sales Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) on Kaggle (order date, sales, profit, category, sub-category, customer, state)
- **Cleaning:** Excel (null and invalid values, data types, duplicates)
- **Dashboard:** Power BI with DAX measures for the KPIs
