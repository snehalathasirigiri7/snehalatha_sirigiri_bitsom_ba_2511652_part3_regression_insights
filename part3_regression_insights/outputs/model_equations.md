# Regression Model Equations

**Analyst:** Snehalatha Sirigiri  
**Project:** Retail Sales Driver Analysis  
**Approach:** Ordinary Least Squares (OLS) Linear Regression  

---

## Dummy Variable Strategy

Before presenting the model equations, it is important to document how categorical variables were converted into usable numerical inputs.

### Why Dummy Variables Are Needed

Regression requires numeric inputs. `region` and `store_type` are text-based categories and cannot be used directly. Each category is converted into a binary indicator column (0 or 1).

### Reference Category Selection

To avoid perfect multicollinearity (the "dummy variable trap"), one category per group is designated as the **reference category** and excluded from the model. All other dummy coefficients are interpreted **relative to this reference**.

| Categorical Variable | Categories Present | Reference Category (Excluded) | Dummy Columns Created |
|---|---|---|---|
| `region` | East, North, South, West | **East** | region_North, region_South, region_West |
| `store_type` | Airport, High Street, Mall, Residential | **Residential** | type_Airport, type_HighStreet, type_Mall |

### Encoding Logic

```
region_North = 1  if store is in North region,  else 0
region_South = 1  if store is in South region,  else 0
region_West  = 1  if store is in West region,   else 0

type_Airport     = 1  if store_type = 'Airport',     else 0
type_HighStreet  = 1  if store_type = 'High Street', else 0
type_Mall        = 1  if store_type = 'Mall',        else 0
```

A store in the East region with Residential format would have all six dummy columns set to 0, meaning it sits at the reference baseline.

---

## Model 1 — Simple Regression: Marketing Spend

### Equation

```
Monthly Sales = 560,800.00 + 2.1296 × marketing_spend
```

### Coefficient Explanation

| Term | Value | Business Meaning |
|---|---|---|
| Intercept (β₀) | 560,800.00 | Estimated sales when no marketing budget is spent. Represents baseline revenue from walk-in or habitual traffic. |
| β₁ (marketing_spend) | +2.1296 | For every additional ₹1 invested in marketing, monthly sales are expected to increase by approximately ₹2.13. |

### Model Fit

- **R² = 0.167** — Marketing spend alone explains only 16.7% of sales variability.
- Marketing is a significant predictor (p < 0.001) but not the dominant driver of sales.

---

## Model 2 — Simple Regression: Footfall

### Equation

```
Monthly Sales = 446,400.00 + 35.6780 × footfall
```

### Coefficient Explanation

| Term | Value | Business Meaning |
|---|---|---|
| Intercept (β₀) | 446,400.00 | Theoretical floor sales if no customers visited; in practice, stores always have some minimum traffic. |
| β₁ (footfall) | +35.6780 | Each additional customer who enters the store is associated with approximately ₹35.68 in additional monthly sales. |

### Model Fit

- **R² = 0.736** — Footfall alone explains 73.6% of sales variation — remarkably strong for a single variable.
- Footfall is the single most predictive variable in this dataset (p < 0.001).

---

## Model 3 — Multiple Regression (Final Selected Model)

### Full Equation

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

### Coefficient Explanation (Full Detail)

| Variable | Coefficient | P-value | Significant? | Business Interpretation |
|---|---|---|---|---|
| **Intercept** | 49,910.00 | 0.300 | No | Baseline: East region, Residential store, all numeric vars = 0. Not meaningful on its own; serves as model anchor. |
| **marketing_spend** | +1.2004 | < 0.001 | **Yes** | Every ₹1 in marketing spend is associated with ₹1.20 in additional monthly sales. ROI is positive but modest. |
| **footfall** | +34.0032 | < 0.001 | **Yes** | The most powerful driver. Each additional visitor yields ~₹34 in sales. Driving foot traffic is the highest-leverage action. |
| **inventory_availability_pct** | +3,001.99 | < 0.001 | **Yes** | A 1 percentage-point improvement in inventory availability is associated with ₹3,002 more in monthly sales. Stockouts are costly. |
| **customer_rating** | +13,630.00 | 0.005 | **Yes** | A 1-point improvement in customer satisfaction rating corresponds to ₹13,630 in additional sales — reflecting repeat visits and referrals. |
| **avg_discount_pct** | −45,710.00 | 0.211 | No | Negative direction is expected (heavy discounting reduces revenue per unit), but the relationship is not statistically significant once other variables are controlled. Discount strategy alone does not appear to be a reliable sales lever here. |
| **region_North** | +6,184.51 | 0.380 | No | North-region stores perform similarly to East-region stores. The difference is not statistically meaningful. |
| **region_South** | +18,690.00 | 0.009 | **Yes** | South-region stores generate approximately ₹18,690 more per month than equivalent East-region stores. |
| **region_West** | +18,110.00 | 0.004 | **Yes** | West-region stores generate approximately ₹18,110 more per month than East-region stores on average. |
| **type_Airport** | +41,880.00 | < 0.001 | **Yes** | Airport-format stores outperform Residential stores by ~₹41,880/month. High captive-audience volumes explain this premium. |
| **type_HighStreet** | +18,090.00 | 0.003 | **Yes** | High Street stores generate ~₹18,090 more than Residential stores, reflecting higher passing-trade volumes. |
| **type_Mall** | +29,090.00 | < 0.001 | **Yes** | Mall-format stores outperform Residential by ~₹29,090/month, reflecting concentrated shopper footfall in enclosed retail environments. |

### Model Fit

- **R² = 0.832** — The model explains 83.2% of all monthly sales variation.
- **Adjusted R² = 0.826** — Adjusted for 11 predictors; remains very strong.
- **F-statistic = 138.7, p < 0.001** — The overall model is highly statistically significant.

---

## Final Model Selection

**Selected: Model 3 (Multiple Regression)**

**Reasons:**
1. Highest R² (0.832) and adjusted R² (0.826) — explains the most variation in sales.
2. Captures contributions from both numerical drivers (footfall, marketing, inventory, rating) and structural context (region, store format).
3. Enables leadership to prioritise across multiple levers simultaneously rather than optimising one variable in isolation.
4. Statistically validated by F-test with p < 0.001.
