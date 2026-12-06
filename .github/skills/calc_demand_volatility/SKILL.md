---
name: calc_demand_volatility
description: Calculates weekly meal demand volatility using the Coefficient of Variation, checks time-series completeness, and prioritizes high-volume meals requiring inventory attention.
---

# Skill: Demand Volatility & Buffer Calculator

## Purpose
Identify unstable weekly demand patterns and prioritize meals that may require larger safety stock buffers at fulfillment centers.

The analysis uses the Coefficient of Variation (CV) and considers demand volume, time-series completeness, and data-quality limitations.

## Instructions

### 1. Define the aggregation level
Calculate demand volatility at two possible levels:

**A. Meal-level (across all fulfillment centers):**

- Group by `meal_id` and `week`.
- Sum `num_orders` across all fulfillment centers for each meal-week.
- Calculate demand statistics across the resulting weekly observations.

**B. Meal-center-level:**

- Group by `meal_id`, `center_id`, and `week`.
- Sum `num_orders` within each meal-center-week.
- Calculate demand statistics across weekly observations for each meal-center combination.

Use the appropriate level for the business question. Do not calculate volatility directly from raw rows when multiple centers contribute to the same meal-week.

### 2. Check weekly coverage and missing observations

- The project dataset covers 145 numbered weeks; verify the actual observed week range and coverage before calculating volatility.
- Check the number of observed weeks for each meal or meal-center combination.
- Identify missing weeks explicitly.
- Do not automatically replace missing weeks with zero.
- Only fill a missing week with zero when there is sufficient evidence that the meal was available and genuinely received no orders during that week.
- If the reason for a missing observation is unknown, preserve it as missing and flag the time series for review.
- Report observed weeks, expected weeks, and missing weeks.
- Avoid comparing CV values across items with substantially different or incomplete observation periods without documenting the limitation.

### 3. Compute weekly demand statistics
After weekly aggregation, calculate:

- Mean weekly demand:

`mean_weekly_demand = mean(weekly_demand)`

- Standard deviation of weekly demand:

`std_weekly_demand = std(weekly_demand)`

- Coefficient of Variation:

`CV = std_weekly_demand / mean_weekly_demand`

Use a consistent standard-deviation convention across all items. Document whether sample or population standard deviation was used.

### 4. Handle zero and near-zero mean demand

- If mean weekly demand is zero, CV is undefined. Do not divide by zero.
- If mean demand is near zero, flag the result because CV may become misleadingly large.
- Do not invent a universal numerical threshold for near-zero demand.
- Establish any operational minimum-demand threshold only after examining the actual dataset and documenting the justification.
- Report zero-demand or insufficient-demand meals separately instead of ranking them as high-volatility buffer candidates based only on an inflated CV.

### 5. Classify demand volatility
Preserve these project-specific operational thresholds:

- **Stable Demand:** `CV <= 0.5`
- **Moderate Volatility:** `0.5 < CV <= 1.0`
- **High Volatility (Buffer Required):** `CV > 1.0`

These thresholds are prioritization heuristics for this project, not universal statistical standards.

### 6. Prioritize using both demand volume and volatility
Do not rank meals using CV alone.

Consider both:

- Mean weekly demand (demand volume).
- CV (relative demand volatility).

Prioritize:

1. High-volume meals with high volatility.
2. Moderate-volume meals with high volatility.
3. High-volume meals with moderate volatility.
4. Lower-volume and stable meals.

Consider the observation period and data completeness when comparing items.

### 7. Expected output
Produce a structured results table containing, where applicable:

- `meal_id`
- `center_id`
- `mean_weekly_demand`
- `std_weekly_demand`
- `CV`
- `volatility_tier`
- `total_orders`
- `observed_weeks`
- `expected_weeks`
- `missing_weeks`
- `inventory_priority`

Sort eligible meals by a combination of demand volume and volatility, not CV alone.

Separate items with undefined CV or insufficient data from the ranked results.

### 8. Inventory interpretation
Use the results to identify meals that may need additional inventory attention.

Recommendations should consider:

- Demand volume.
- Demand volatility.
- Fulfillment-center differences.
- Data completeness.
- Perishable inventory and potential food waste.

The analysis provides inventory prioritization guidance. Do not claim to calculate an exact safety stock quantity without additional information such as replenishment lead time, service-level targets, and supply constraints.

## General Rules

- Preserve the original raw data.
- Do not invent missing observations or numerical findings.
- Document aggregation and missing-data decisions.
- Distinguish measured volatility from business recommendations.
- Do not treat correlation or volatility as proof of causation.