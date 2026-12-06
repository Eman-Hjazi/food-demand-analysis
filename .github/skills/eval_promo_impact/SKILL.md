---
name: eval_promo_impact
description: Evaluates the statistical lift and impact of email and homepage promotions on meal order volume.
---

# Skill: Promotion Impact Evaluator

## Purpose
Analyze and quantify the effect of marketing channels (`emailer_for_promotion` and `homepage_featured`) on target order volumes (`num_orders`) across meal categories and center types.

## Instructions
1. Filter the dataset by meal-center pairs to compare periods with active promotions vs. baseline non-promotional periods.
2. Calculate key lift metrics:
   - Absolute Lift: $\text{Mean Orders}_{\text{Promo}} - \text{Mean Orders}_{\text{No Promo}}$
   - Percentage Lift: $\left(\frac{\text{Mean Orders}_{\text{Promo}}}{\text{Mean Orders}_{\text{No Promo}}} - 1\right) \times 100$
3. Perform hypothesis testing (e.g., Welch's t-test or Mann-Whitney U test) to evaluate statistical significance ($p < 0.05$).
4. Account for discount interaction by checking the combined effect of checkout price vs. base price alongside promotion flags.
5. Output summary metrics formatted with explicit statistical significance indicators.