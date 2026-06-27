# Part 3 – Regression-Based Business Insights & Model Interpretation

**Student:** Snehalatha Sirigiri  
**Project Type:** Business Analytics – Regression Analysis  
**Tool:** Microsoft Excel (regression workbook) + Python (statistical validation)  

---

## Business Problem Summary

A retail chain with stores across four geographic regions and four store formats wants to understand what variables are most strongly associated with monthly sales performance. The leadership team is considering reallocating marketing budgets, improving inventory management, adjusting discounting strategy, and prioritising certain store types for expansion.

This analysis uses regression modelling to identify the relative importance of available drivers and translates statistical findings into business-relevant recommendations.

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Records:** 320 store-month observations  
**Time Period:** January 2025 – April 2025  

| Column | Type | Description |
|---|---|---|
| store_id | Categorical | Unique store identifier |
| month | Date | Month of observation |
| region | Categorical | Geographic zone (East, North, South, West) |
| store_type | Categorical | Store format (Airport, High Street, Mall, Residential) |
| marketing_spend | Numeric | Monthly marketing investment (₹) |
| footfall | Numeric | Total customer visits during the month |
| avg_discount_pct | Numeric | Average discount offered as a percentage |
| staff_count | Numeric | Number of employees during the month |
| inventory_availability_pct | Numeric | % of SKUs in stock during the month |
| competitor_distance_km | Numeric | Distance to nearest competitor (km); 6 values imputed |
| holiday_flag | Binary | 1 = month includes a public holiday, 0 = standard month |
| customer_rating | Numeric | Average customer satisfaction score (scale: 1–5); 8 values imputed |
| monthly_sales | Numeric | **Dependent Variable** – Total monthly revenue (₹) |
| monthly_profit | Numeric | Net profit for the month (excluded from regression) |

**Dependent Variable:** `monthly_sales`  
**Excluded from Regression:** `store_id`, `month`, `monthly_profit` (leakage risk), `staff_count` (not significant in exploratory checks)

---

## Regression Approach

Three OLS regression models were developed:

1. **Simple Regression – Marketing Spend:** Tests whether marketing investment alone can predict sales.
2. **Simple Regression – Footfall:** Tests customer visit volume as a standalone predictor.
3. **Multiple Regression:** Combines five numeric predictors with six dummy variables (region and store type) for a comprehensive model.

All models use `monthly_sales` as the dependent variable. Model fit is assessed using R-squared, adjusted R-squared, p-values, and F-statistics.

---

## Dummy Variable Approach

Two categorical variables were encoded as dummy variables:

**Region** (Reference Category: East)
- region_North = 1 if North, else 0
- region_South = 1 if South, else 0
- region_West = 1 if West, else 0

**Store Type** (Reference Category: Residential)
- type_Airport = 1 if Airport, else 0
- type_HighStreet = 1 if High Street, else 0
- type_Mall = 1 if Mall, else 0

The reference categories (East and Residential) are omitted from the model to avoid perfect multicollinearity. All dummy coefficients represent the difference in expected sales compared to the respective reference category.

---

## Model Comparison Summary

| Model | Predictors | R-Squared | Adj. R² | Key Finding |
|---|---|---|---|---|
| Simple – Marketing Spend | marketing_spend | 0.167 | 0.165 | Significant but weak predictor |
| Simple – Footfall | footfall | 0.736 | 0.735 | Strongest single predictor |
| **Multiple Regression** | 5 numeric + 6 dummies | **0.832** | **0.826** | Most complete; selected as final model |

---

## Final Model Selected

**Multiple Regression (Model 3)** was selected as the final model.

**Equation:**
```
Monthly Sales = 49,910
    + 1.2004 × marketing_spend
    + 34.0032 × footfall
    + 3,001.99 × inventory_availability_pct
    + 13,630.00 × customer_rating
    − 45,710.00 × avg_discount_pct
    + 6,184.51 × region_North
    + 18,690.00 × region_South
    + 18,110.00 × region_West
    + 41,880.00 × type_Airport
    + 18,090.00 × type_HighStreet
    + 29,090.00 × type_Mall
```

**Reason for selection:** Highest R² (0.832), statistically validated (F-stat = 138.7, p < 0.001), and provides multi-dimensional insight supporting real business decisions.

---

## Business Recommendation

1. **Footfall is the #1 lever.** Each additional visitor contributes ~₹34 in monthly sales. Traffic-generation strategies should be the primary investment focus.
2. **Fix inventory gaps.** Every 1% improvement in availability is worth ~₹3,002 in monthly revenue.
3. **Improve customer satisfaction.** A 1-point rating increase corresponds to ~₹13,630 in additional monthly sales.
4. **Airport and Mall formats outperform.** Structural advantages of ~₹41,880 and ~₹29,090 per month respectively over Residential stores support format-prioritised expansion.
5. **Do not over-invest in discounting.** Average discount percentage is not statistically significant in the full model.
6. **Investigate West-region underperformance.** Four of the five largest negative residuals are West-region stores, suggesting unmeasured local factors depressing performance.

---

## Assumptions and Limitations

- The OLS model assumes linearity, homoscedasticity, independence of errors, and no perfect multicollinearity.
- A high condition number (~1.22×10⁶) in the multiple regression indicates multicollinearity may affect individual coefficient precision.
- The dataset spans only 4 months; seasonal trends and long-term effects are not captured.
- Missing values for `competitor_distance_km` (6 records) and `customer_rating` (8 records) were imputed using column medians.
- `monthly_profit` was intentionally excluded to prevent data leakage.
- Regression demonstrates association, not causation. Controlled experiments are required before attributing revenue changes directly to any single variable.

---

## Screenshots Included

| File | Content |
|---|---|
| `screenshots/simple_regression_output.png` | Simple regression output table for marketing spend model |
| `screenshots/multiple_regression_output.png` | Full multiple regression coefficient table |
| `screenshots/residuals_preview.png` | Predicted values and residuals for selected records |
| `screenshots/model_comparison_preview.png` | Side-by-side model comparison summary |

---

## Repository Contents

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```
