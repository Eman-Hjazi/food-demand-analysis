# Data Quality and Cleaning Decisions

## 1. Purpose and Scope

This document records the data-quality findings, proposed actions, decisions, and validation requirements for the food-demand-analysis project. It covers the four supplied CSV datasets: `train.csv`, `test.csv`, `fulfilment_center_info.csv`, and `meal_info.csv`.

The findings reflect the completed Data Quality Assessment and the project guidance in [AGENTS.md](../AGENTS.md) and [PROJECT_SPEC.md](PROJECT_SPEC.md). Raw datasets remain immutable. No cleaning or dataset modification has been performed.

## 2. Data Quality Assessment Summary

- Training rows: **456,548**.
- Test rows: **32,573**.
- Fulfilment centers: **77**.
- Meals: **51**.
- No detected missing cells.
- No exact duplicate rows.
- No duplicate training business keys (`week` + `center_id` + `meal_id`).
- Successful lookup joins without row or total-order changes.
- Total observed training orders: **119,557,485**.

These are diagnostic findings, not evidence that every aspect of data accuracy is guaranteed. They do not independently prove accuracy against original transactions or establish that all source and business rules are known.

## 3. Cleaning Decisions Log

| Issue ID | Dataset | Column / Key | Problem Description | Affected Count | Affected Percentage | Evidence | Proposed Action | Current Decision | Status | Rationale | Expected Row Impact | Expected num_orders Impact | Validation Required |
|---|---|---|---|---:|---:|---|---|---|---|---|---:|---:|---|
| DQ-01 | All four CSV datasets | All columns | No missing cells were detected in the four datasets. | 0 | 0% detected | Completed quality audit found no missing cells. | Reassess missingness if source data or transformations change. | No imputation required based on the current audit. | Resolved | There are no detected missing values to impute. | 0 | 0 | Recheck missing values in source inputs and every derived dataset. |
| DQ-02 | All four CSV datasets; training business key | Exact rows; `week` + `center_id` + `meal_id` | No exact duplicate rows and no duplicate training combinations of `week` + `center_id` + `meal_id` were detected. | 0 | 0% detected | Completed quality audit checked exact rows and the training business key. | Recheck duplicates after any transformation or join. | No deduplication required based on the current audit. | Resolved | No duplicate records or duplicate training business keys were detected. | 0 | 0 | Confirm no unintended duplicates after transformations and joins. |
| DQ-03 | Training; `fulfilment_center_info.csv`; `meal_info.csv` | `center_id`; `meal_id` | Lookup keys were unique, and all training rows matched the center and meal lookup tables. Both many-to-one diagnostic joins preserved the training row count and total orders. | 0 unmatched training rows | 0% unmatched | Both joins preserved 456,548 rows and 119,557,485 total `num_orders`. | Keep the validated many-to-one join approach and retain integrity checks. | Keep the validated join approach. | Verified | Complete lookup matches and unique lookup keys prevent row multiplication or loss in these joins. | 0 | 0 | After each join, verify key uniqueness, matched and unmatched counts, row counts, and total `num_orders`. |
| DQ-04 | Training and test | `checkout_price` > `base_price` | Checkout price exceeds base price. The calculated discount percentage is negative in these cases. The business reason is unknown; no price policy or authoritative explanation was provided. | Training: 116,101 rows; test: 8,937 rows | Training: 25.43%; test: 27.44% | Audit condition: `checkout_price > base_price`. Negative discount records describe the same affected records. | Flag affected records for review and seek authoritative business clarification before considering a price correction. | Retain original prices; flag the affected records; do not delete, cap, or replace prices; keep the issue pending business clarification. | Pending Business Investigation | The supplied data cannot establish whether these prices are valid or erroneous without an authoritative business rule. | 0 | 0 | Recalculate the condition and affected counts; verify any proposed action against an authoritative pricing policy and document before-and-after counts and totals. |
| DQ-05 | Training | `num_orders` | 32,937 training rows were flagged above the global IQR upper fence of 729 orders. These are statistical flags, not confirmed errors. | 32,937 rows | 7.21% | Global IQR calculation produced an upper fence of 729 orders. | Investigate demand distributions by meal, category, and fulfilment center before making a final decision. | Retain all observations; do not delete or cap values; investigate demand distributions by meal, category, and fulfilment center before any final decision. | Pending Group-Level Investigation | A global threshold does not establish that an observation is invalid, and demand may vary across groups. | 0 | 0 | Review segmented distributions and validate any proposed treatment; compare row counts and total `num_orders` before and after any change. |
| DQ-06 | Training coverage | `week` + `center_id` + `meal_id` | The audit identified 112,867 theoretically unobserved combinations under a full Cartesian assumption of 51 meals × 77 centers × 145 weeks. This is not a confirmed missing-record count. No meal-availability data or business rules were supplied. | 112,867 theoretical combinations; not confirmed missing records | Not applicable; availability assumptions are unverified | The count is based on comparison with the full Cartesian combination space. | Obtain availability information and business rules before interpreting coverage gaps. | Do not assume all meals were available in all centers during all weeks; do not create missing rows; do not replace unobserved combinations with zero demand; document availability as unknown; treat the coverage pattern as a limitation requiring further context. | Pending Availability Information | Unobserved combinations cannot be classified as missing without evidence that a meal was offered at a center in a given week. | 0 | 0 | Verify availability rules and source records before gap-filling; if approved, distinguish imputed values from observed demand and check row counts and totals. |
| DQ-07 | Test | `week`; `num_orders` | Test contains 32,573 rows for weeks 146–155 and has no `num_orders` target. | 32,573 test rows | 100% of test rows | Test schema confirms rows for weeks 146–155 and absence of `num_orders`. | Keep test separate from labeled historical analysis and preserve the source unchanged. | Keep test separate from training analysis; do not use test records in historical demand totals; preserve raw test data unchanged. | Resolved | Resolved for core data preparation only; the test dataset remains reserved for the optional machine-learning extension. | 0 | Not applicable; test has no `num_orders` | Confirm test remains unchanged and excluded from historical target totals; do not infer or add a target during core preparation. |
| DQ-08 | Training and test | `week_start`; `week_end`; primary identifier `week` | `week_start` and `week_end` exist in the actual training and test CSV schemas and parse consistently as date-like values. Their source and business authenticity have not been independently verified. The project brief defines `week` as the sequential time identifier and states there are no verified real calendar dates. | Not quantified | Not quantified | CSV schemas and date-like parsing; project specification and `AGENTS.md` identify week as sequential and calendar dates as unverified. | Preserve source values and verify provenance before assigning business-calendar meaning. | Preserve the original values; use `week` as the primary sequential identifier; do not claim the additional date fields are verified business calendar dates; revisit after provenance verification. | Pending Provenance Verification | Parseable date-like values do not independently establish authentic business dates or provenance. | 0 | 0 | Verify field provenance with an authoritative source; if later transformations are made, reproduce and validate them without altering raw values. |

## 4. Decision Status Definitions

- **Resolved:** The audit established that no cleaning action is currently required.
- **Verified:** A required integrity check passed.
- **Pending Business Investigation:** More business context is needed.
- **Pending Group-Level Investigation:** Additional segmented analysis is needed.
- **Pending Availability Information:** The available datasets cannot establish availability.
- **Pending Provenance Verification:** The data source must be verified.

## 5. Cleaning Decision Principles

- Never modify raw CSVs.
- Never automatically replace missing combinations with zero.
- Never delete statistical outliers solely because of an IQR rule.
- Never correct price values without authoritative evidence.
- Record before-and-after row counts and total `num_orders` for every applicable modification.
- Preserve a reproducible audit trail.

## 6. Important Limitations

- Availability information is absent.
- Business pricing rules are unavailable.
- IQR flags require contextual investigation.
- Data accuracy against original transactions cannot be independently proven.
- No causal conclusions can be established from the quality audit.

## 7. Future Validation Checklist

- [ ] Original data unchanged.
- [ ] Row counts documented.
- [ ] Total `num_orders` documented.
- [ ] Lookup joins validated.
- [ ] No unintended duplicates.
- [ ] Missing values reassessed.
- [ ] All transformations reproducible.
