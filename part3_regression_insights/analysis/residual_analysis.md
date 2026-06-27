# Residual Analysis – Multiple Regression Model

**Analyst:** Snehalatha Sirigiri  
**Model Used:** Multiple Regression (Model 3)  
**Dependent Variable:** monthly_sales  
**Predictors:** marketing_spend, footfall, inventory_availability_pct, customer_rating, avg_discount_pct, region dummies, store type dummies  

---

## What Are Residuals?

A residual is the difference between what a store actually achieved in sales versus what the regression model predicted it should achieve, given its observable characteristics.

```
Residual = Actual Monthly Sales − Predicted Monthly Sales
```

A **positive residual** means the store outperformed the model's expectation.  
A **negative residual** means the store fell short of what the model predicted.

---

## Residual Calculation Approach

1. The multiple regression model (Model 3) was used to generate predicted sales for all 320 records.
2. Residuals were calculated as: `residual = monthly_sales − predicted_sales`
3. Records were ranked by residual magnitude to identify the most significant deviations.

---

## Top 5 Records with Largest Positive Residuals

These stores significantly outperformed model expectations:

| Rank | Store ID | Region | Store Type | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|---|---|---|---|---|---|---|
| 1 | STR-1028 | East | Mall | 7,13,611 | 6,00,860 | +1,12,751 |
| 2 | STR-1073 | East | Residential | 8,13,317 | 7,07,150 | +1,06,167 |
| 3 | STR-1019 | East | Residential | 7,88,088 | 6,95,490 | +92,597 |
| 4 | STR-1069 | West | High Street | 6,86,738 | 5,95,018 | +91,720 |
| 5 | STR-1050 | North | Residential | 7,35,787 | 6,46,314 | +89,472 |

### Business Interpretation – Positive Outliers

Stores with large positive residuals are outperforming what their known metrics would predict. Possible explanations include:

- **Unmeasured local advantages** – Proximity to a transit hub, festival-season tailwinds, a highly active local community, or a particularly effective store manager whose influence is not captured in the dataset.
- **Viral / word-of-mouth traffic** – Customer satisfaction driving organic footfall not captured in the marketing spend variable.
- **Temporary supply advantage** – A competitor nearby may have been out of stock, redirecting customers to this store.
- **East-region concentration** – Four out of five positive outliers are East-region stores, suggesting a regional factor beyond what the dummy variables fully capture.

These stores warrant investigation as **best-practice benchmarks**. Understanding what makes them succeed beyond model predictions could unlock replicable strategies for underperforming stores.

---

## Top 5 Records with Largest Negative Residuals

These stores significantly underperformed model expectations:

| Rank | Store ID | Region | Store Type | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|---|---|---|---|---|---|---|
| 1 | STR-1017 | West | High Street | 6,85,379 | 8,44,892 | −1,59,513 |
| 2 | STR-1023 | South | Mall | 6,27,172 | 7,73,115 | −1,45,943 |
| 3 | STR-1012 | West | Residential | 5,95,468 | 7,15,299 | −1,19,831 |
| 4 | STR-1007 | West | Mall | 8,00,452 | 9,13,151 | −1,12,699 |
| 5 | STR-1014 | West | High Street | 4,63,534 | 5,63,493 | −99,959 |

### Business Interpretation – Negative Outliers

Stores with large negative residuals are falling short of what their profile suggests they should generate. Possible explanations include:

- **West-region concentration** – Four of the five underperforming stores are in the West region. This points to a systemic issue not fully explained by the regional dummy variable. There may be local competition density, neighbourhood demographics, or supply chain issues specific to that region.
- **Operational inefficiencies** – The dataset's variables look good on paper (adequate footfall, marketing), but execution on the ground may be poor — staff training gaps, long queues, poor visual merchandising.
- **Localised competitor presence** – A strong competitor may have opened nearby, pulling customers away.
- **Product-market mismatch** – The inventory mix at these stores may not match local customer preferences, reducing conversion despite traffic.

---

## Under-Prediction vs Over-Prediction Assessment

| Pattern | Observation |
|---|---|
| **Over-prediction (negative residuals)** | Concentrated in West region and High Street / Mall formats. The model systematically over-estimates what these stores will achieve, possibly because the regional dummy captures averages, not local disadvantages. |
| **Under-prediction (positive residuals)** | Concentrated in East region and Residential / Mall formats. These stores benefit from unlisted factors that boost actual sales beyond what the model accounts for. |

The model is broadly reliable but shows **regional bias**: West-region predictions tend to be too optimistic, while East-region predictions lean conservative.

---

## Conclusion

Residual analysis reveals that while Model 3 explains 83.2% of sales variance, the remaining 16.8% contains meaningful signals. Leadership should investigate the West-region underperformance cluster and extract learnings from East-region outperformers to drive targeted improvement strategies.
