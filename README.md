# Demand Forecasting & Forecast Accuracy Analysis

**Excel · Power BI · Power Query · DAX · Time Series Forecasting**

## About the project

I wanted to look at a practical question from demand planning: how do we choose a forecasting method when products do not all behave in the same way?

For this project, I used a subset of the Walmart M5 dataset and focused on store **CA_1**. I selected **36 products** across FOODS, HOBBIES and HOUSEHOLD. The historical data covers **February 2011 to May 2016**, with **December 2015 to May 2016** used as the six-month test period.

I started by comparing forecasting methods, but the analysis led me to look more closely at demand behaviour. A forecast method that works reasonably well for steady demand may not be suitable for products with intermittent or highly variable demand. I therefore classified the products by demand pattern and used the product-level results to support model recommendations and planning priorities.

## What I set out to answer

- How do the forecasting methods perform over the test period?
- Does the best-performing method vary by product?
- Which products have the largest forecast errors?
- Is the forecast consistently above or below actual demand?
- How can the results be translated into actions a planner can investigate?

## Demand patterns

The 36 selected products were classified into four demand patterns:

| Demand pattern | Number of products |
|---|---:|
| Smooth | 19 |
| Erratic | 4 |
| Intermittent | 12 |
| Lumpy | 1 |

This classification was an important step in deciding which forecasting approaches to evaluate for different products.

## Forecasting methods

I evaluated five methods in the product-level analysis:

- **Naive** – uses the previous period's actual demand as the next forecast.
- **Moving Average (MA3)** – uses the average demand from the previous three months.
- **Simple Exponential Smoothing (SES)** – combines the previous forecast with the latest actual demand, using a smoothing parameter.
- **Croston** – estimates non-zero demand size and the interval between demand occurrences separately; useful for intermittent demand.
- **Syntetos-Boylan Approximation (SBA)** – applies a bias adjustment to Croston's method.

## How I evaluated the forecasts

I used the following measures to compare forecast performance:

- **WAPE** – total absolute forecast error relative to total actual demand.
- **MAE** – average absolute forecast error.
- **RMSE** – square root of the average squared forecast error, which gives larger errors more weight.
- **Bias** – forecast minus actual demand. Positive values indicate over-forecasting; negative values indicate under-forecasting.

The workbook contains both the historical calculations and the product-level test results. The Power BI report uses the results to make the comparisons and planning implications easier to explore.

## A few results

For the three methods with an overall average test WAPE comparison in my workbook, the results were:

| Method | Average test WAPE |
|---|---:|
| SES | 42.0% |
| MA3 | 43.6% |
| Naive | 44.0% |

SES had the lowest average test WAPE among these three methods. The difference between SES and MA3 was relatively small, and the result does not mean SES was best for every product. That was one reason I kept the product-level comparison in the analysis.

The final product recommendations assigned a model to each of the 36 products. The current summary is:

| Recommended model | Products |
|---|---:|
| SES | 12 |
| Croston | 7 |
| MA3 | 6 |
| SBA | 6 |
| Naive | 5 |

The planner-priority summary identified **14 products** with High or Medium priority, including **6 High-priority products**. These flags are intended to help identify where a planner may want to investigate further; they are not automatic replenishment decisions.

## Power BI dashboard

The report has three pages, each with a different purpose.

### 1. Demand Forecasting Overview

An overview of actual demand and forecast trends, with test-period WAPE cards for the five methods.

![Demand Forecasting Overview](Screenshots/01_Executive_Overview.png)

### 2. Product-Level Forecast Analysis

A product selector allows the user to inspect demand behaviour, compare forecast accuracy across methods, view the recommended model and review product-level planning information.

![Product-Level Forecast Analysis](Screenshots/02_Product_Analysis.png)

### 3. Forecasting Insights & Planner Recommendations

A summary of products requiring attention, the distribution of planning priorities, products with high forecast error, and the direction and size of forecast bias.

![Forecasting Insights and Planner Recommendations](Screenshots/03_Planner_Recommendations.png)

## Files in this repository

- `Dashboard/` – Power BI report (`.pbix`).
- `Excel/` – Excel workbook with the demand data preparation, forecasting calculations, model evaluation and product-level results.
- `Screenshots/` – images of the three Power BI report pages.
- `Documentation/` – additional notes on the forecasting methodology.

## Tools used

Excel, Power Query, Power Pivot, Power BI and DAX.

## Notes

This is an independent portfolio project using the publicly available Walmart M5 Forecasting dataset. The repository contains a selected subset for analysis rather than the full source dataset. The results are for analytical demonstration and should not be treated as operational forecasts.

