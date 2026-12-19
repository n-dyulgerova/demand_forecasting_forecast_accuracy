# Forecasting methodology

## Data scope

- Dataset: Walmart M5 Forecasting
- Store: CA_1
- Product sample: 36 products
- Categories: FOODS, HOBBIES and HOUSEHOLD
- Historical period: February 2011 to May 2016
- Test period: December 2015 to May 2016

The analysis uses monthly product demand. The Excel workbook contains the supporting monthly demand table and the calculation sheets used for the forecasting methods.

## Demand pattern classification

The selected products were grouped into four demand patterns:

| Pattern | Products |
|---|---:|
| Smooth | 19 |
| Erratic | 4 |
| Intermittent | 12 |
| Lumpy | 1 |

The classification was used as context when considering which forecasting methods to compare. It is not, by itself, a guarantee that a particular method will produce the lowest test error.

## Forecasting methods

### Naive
The forecast for a period is the previous period's actual demand.

### Three-month moving average (MA3)
The forecast is the average of the previous three months of actual demand. The forecast is only calculated when the three prior observations are available.

### Simple Exponential Smoothing (SES)
The forecast is updated using the previous period's actual demand and previous forecast:

`F(t) = alpha * A(t-1) + (1 - alpha) * F(t-1)`

The workbook uses an alpha parameter of 0.2.

### Croston
Croston's method smooths non-zero demand size and the interval between non-zero demand occurrences separately, then uses their ratio as the forecast.

### Syntetos-Boylan Approximation (SBA)
SBA applies a correction to the Croston estimate to reduce its positive bias.

## Evaluation metrics

### WAPE

`WAPE = sum(abs(Forecast - Actual)) / sum(Actual)`

WAPE expresses the total absolute forecast error relative to total actual demand over the evaluation period.

### MAE

`MAE = average(abs(Forecast - Actual))`

MAE measures the average size of the absolute error in demand units.

### RMSE

`RMSE = sqrt(average((Forecast - Actual)^2))`

RMSE penalizes larger errors more heavily than MAE.

### Bias

`Bias = Forecast - Actual`

- Positive bias: over-forecasting.
- Negative bias: under-forecasting.
- Bias near zero: little average directional error, although individual errors may still be large.

The workbook includes product-level test metrics and the recommended model and planner-priority fields used in the Power BI report.

## Interpretation notes

The average test WAPE comparison of Naive, MA3 and SES in the workbook treats products equally when averaging the product-level WAPE values. It is not the same as calculating one WAPE across all products combined.

Forecast accuracy is only one part of a planning decision. Demand behaviour, bias direction, product context and the operational consequences of an error should also be considered. The planner actions in this project are prompts for investigation, not automatic ordering recommendations.
