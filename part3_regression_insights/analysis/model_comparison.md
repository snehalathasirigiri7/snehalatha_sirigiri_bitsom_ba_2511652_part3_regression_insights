# Regression Model Comparison

**Analyst:** Snehalatha Sirigiri  
**Business Context:** Retail Chain – Monthly Sales Driver Analysis  
**Dataset:** 320 store-month records across 4 regions and 4 store formats  

---

## Overview

Three regression models were built and evaluated. Each model targets the same dependent variable — `monthly_sales` — but differs in complexity, variable set, and explanatory power.

---

## Model 1 — Simple Regression: Marketing Spend

| Attribute | Detail |
|---|---|
| **Model Name** | Simple Regression – Marketing Spend |
| **Dependent Variable** | monthly_sales |
| **Independent Variable** | marketing_spend |
| **R-Squared** | 0.1670 |
| **Significant Variables** | marketing_spend (p < 0.001) |
| **Regression Equation** | Monthly Sales = 560,800.00 + 2.1296 × Marketing Spend |

### Business Usefulness
Marketing spend has a statistically meaningful positive relationship with sales. Every additional ₹1 spent on marketing is associated with approximately ₹2.13 increase in monthly sales. This provides useful input for planning marketing budgets. However, this model explains only 16.7% of the variation in sales, meaning other factors play a far larger role.

### Limitation
This model is too narrow. It ignores footfall, store location, inventory, and customer satisfaction — all of which are likely to affect revenue. Using this model alone for business decisions would be misleading.

---

## Model 2 — Simple Regression: Footfall

| Attribute | Detail |
|---|---|
| **Model Name** | Simple Regression – Footfall |
| **Dependent Variable** | monthly_sales |
| **Independent Variable** | footfall |
| **R-Squared** | 0.7360 |
| **Significant Variables** | footfall (p < 0.001) |
| **Regression Equation** | Monthly Sales = 446,400.00 + 35.6780 × Footfall |

### Business Usefulness
Footfall is by far the strongest single predictor of monthly sales, explaining 73.6% of the variance. Each additional customer visit is associated with roughly ₹35.68 in additional sales. This makes footfall-driving initiatives — such as events, promotions, or accessibility improvements — highly relevant for leadership action.

### Limitation
Although footfall is powerful, this model omits contextual variables like store type, region, and inventory availability. It also raises a follow-up question: what drives footfall in the first place? That deeper analysis is outside the scope of this regression.

---

## Model 3 — Multiple Regression: Full Predictor Set

| Attribute | Detail |
|---|---|
| **Model Name** | Multiple Regression – Comprehensive |
| **Dependent Variable** | monthly_sales |
| **Independent Variables** | marketing_spend, footfall, inventory_availability_pct, customer_rating, avg_discount_pct, region dummies (North, South, West vs East), store type dummies (Airport, High Street, Mall vs Residential) |
| **R-Squared** | 0.8320 |
| **Adjusted R-Squared** | 0.8260 |
| **Significant Variables** | footfall, marketing_spend, inventory_availability_pct, customer_rating, region_South, region_West, type_Airport, type_HighStreet, type_Mall |

### Business Usefulness
This is the most complete model and provides actionable, multi-dimensional insight. It allows leadership to assess the relative contribution of marketing, traffic, inventory, and store format simultaneously. The adjusted R² of 0.826 confirms strong explanatory power even after penalising for variable count.

### Limitation
- `avg_discount_pct` is not statistically significant in this model (p = 0.211), suggesting that discounts do not independently explain sales when other factors are controlled.  
- `region_North` is also not significant (p = 0.380), indicating North and East regions perform similarly once other factors are accounted for.  
- A high condition number (~1.22×10⁶) signals potential multicollinearity among predictors, which may inflate standard errors and reduce coefficient reliability.  
- The model cannot prove causation — only association.

---

## Comparative Summary Table

| Metric | Model 1 (Marketing) | Model 2 (Footfall) | Model 3 (Multiple) |
|---|---|---|---|
| Variables | 1 | 1 | 11 |
| R-Squared | 0.167 | 0.736 | 0.832 |
| Adjusted R² | 0.165 | 0.735 | 0.826 |
| Significant Variables | 1 | 1 | 9 |
| Business Completeness | Low | Moderate | High |
| Recommended for Decision-Making | No | Partial | **Yes** |

---

## Selected Final Model

**Model 3 — Multiple Regression** is selected as the final model for business interpretation and recommendation. It provides the highest explanatory power, incorporates both numerical and categorical context, and surfaces the most nuanced picture of what drives monthly sales performance.
