# Data Quality and Cleaning Decisions

## 1. Purpose and Scope

This document records the data-quality findings, proposed actions, decisions, and validation requirements for the food-demand-analysis project. The core historical assessment covers `train.csv`, `fulfilment_center_info.csv`, and `meal_info.csv`, with `merged_df` as their joined analytical view. `test.csv` is kept separate and reserved for the optional machine-learning extension; it is not part of the Stage 2A–2D core assessment.

The findings reflect the completed Data Quality Assessment and the project guidance in [AGENTS.md](../AGENTS.md) and [PROJECT_SPEC.md](PROJECT_SPEC.md). Raw datasets remain immutable. No cleaning or dataset modification has been performed.

## 2. Data Quality Assessment Summary

- Core historical assessment: **456,548** training rows, **77** fulfilment centers, and **51** meals.
- Stage 2A assessed `train_df`, `fulfilment_center_info_df`, `meal_info_df`, and `merged_df`; no pandas `isna()` missing values were detected in their assessed columns. `test.csv` was not assessed for missingness.
- Stage 2B assessed exact duplicates in those same four DataFrames; none were found. Training IDs and training business keys were unique, and lookup keys were non-null and unique. `test.csv` was not audited for duplicates.
- Both validated many-to-one LEFT JOINs preserved **456,548** rows and **119,557,485** total `num_orders`, with zero unmatched lookup records.
- Stage 2C price and demand results apply to the training `merged_df` only. Stage 2D reports observed sequential-week and pair coverage; absent combinations are not confirmed missing records.
- The separate test dataset has **32,573** rows for weeks **146–155** and no `num_orders` target; it remains reserved for optional machine-learning work (DQ-07).

These are diagnostic findings, not evidence that every aspect of data accuracy is guaranteed. They do not independently prove accuracy against original transactions or establish that all source and business rules are known.

## 3. Cleaning Decisions Log

| Issue ID | Dataset / Scope | Column / Key | Issue | Count | Affected Percentage | Evidence | Proposed Action | Decision | Status | Reason | Expected Row Impact | Expected num_orders Impact | Validation Required |
|---|---|---|---|---:|---:|---|---|---|---|---|---:|---:|---|
| DQ-01 | Core assessment: `train_df`, `fulfilment_center_info_df`, `meal_info_df`, and `merged_df`; excludes `test.csv` | All assessed columns | Stage 2A found no pandas `isna()` missing values in any assessed column. The separate test dataset was not part of this assessment. | 0 missing values across 36 assessed columns; rows: 456,548 / 77 / 51 / 456,548 | 0% in each assessed column | Saved Stage 2A column-level and row-level summaries; all four DataFrames reported zero missing values. | Reassess missingness if source data or transformations change. | No imputation or row deletion is required for the assessed scope. | Resolved | No detected missing values require treatment. `test.csv` remains separate and its missingness was not assessed in Stage 2A. | 0 | 0 | Recheck missing values in the assessed source inputs and derived analytical view after any transformation. |
| DQ-02 | Core assessment: `train_df`, `fulfilment_center_info_df`, `meal_info_df`, and `merged_df`; excludes `test.csv` | Exact rows; training `id`; `week` + `center_id` + `meal_id`; lookup `center_id` and `meal_id` | Stage 2B found no exact duplicates in the assessed DataFrames, no duplicate training IDs or business-key groups, and no null or duplicate lookup keys. The separate test dataset was not audited for duplicates. | 0 exact duplicate rows in each assessed DataFrame; 0 duplicate training IDs; 0 duplicate business-key groups; 0 null or duplicate lookup keys | 0% for the assessed duplicate/key checks | Saved Stage 2B aggregate tables for exact rows, training IDs, the training business key, and lookup keys. | Recheck duplicates after any transformation or join. | No deduplication is required for the assessed scope. | Resolved | No duplicate records or keys were detected in the Stage 2B scope; no claim is made about test duplicates. | 0 | 0 | Confirm no unintended duplicates after transformations and joins; assess `test.csv` separately only if later required. |
| DQ-03 | Training; `fulfilment_center_info.csv`; `meal_info.csv` | `center_id`; `meal_id` | Lookup keys were unique, and all training rows matched the center and meal lookup tables. Both many-to-one diagnostic joins preserved the training row count and total orders. | 0 unmatched lookup records after either join | 0% unmatched | Both LEFT JOINs used many-to-one validation and preserved 456,548 rows and 119,557,485 total `num_orders`. | Keep the validated many-to-one join approach and retain integrity checks. | Keep the validated join approach. | Verified | Complete lookup matches and unique lookup keys prevent row multiplication or loss in these joins. | 0 | 0 | After each join, verify key uniqueness, matched and unmatched counts, row counts, and total `num_orders`. |
| DQ-04 | Training `merged_df` only; no test result is included | `checkout_price`; `base_price` | Checkout price exceeds, equals, or falls below base price. The business meaning of prices above base price is unknown; no authoritative pricing rule was provided. | `>`: 116,101; `==`: 110,760; `<`: 229,687 records | `>`: 25.430185%; `==`: 24.260319%; `<`: 50.309496% of 456,548 training records | Saved Stage 2C results confirm both columns are numeric, finite, and positive, with zero missing, non-finite, negative, or zero values. These counts apply to training `merged_df` only. | Seek authoritative business clarification before considering any price correction. | Retain all original values; flag `checkout_price > base_price` for clarification, not as automatically invalid; do not delete, cap, or replace prices. | Pending Business Investigation | The training data alone cannot establish whether prices above base price are valid or erroneous without an authoritative business rule. | 0 | 0 | Recalculate the training condition and counts; verify any proposed action against an authoritative pricing policy and document before-and-after counts and totals. |
| DQ-05 | Training `merged_df` only | `num_orders` | The global IQR upper fence flagged unusually high demand values. These are statistical flags, not confirmed errors. | 32,937 rows above the upper fence of 729 orders | 7.214356%; meal-specific flag percentages range approximately from 2.99% to 13.54% | Saved Stage 2C results show zero missing, non-finite, or negative `num_orders` values; global and meal-specific IQR summaries were aggregated. | Review segmented demand distributions before any later decision. | Retain all values; do not delete or cap statistical flags. | Pending Group-Level Investigation | A statistical threshold does not establish that an observation is invalid; unusual demand may be genuine. | 0 | 0 | Review segmented distributions and validate any later proposed treatment; compare row counts and total `num_orders` before and after any change. |
| DQ-06 | Training coverage in `merged_df` | Sequential `week`; `center_id` + `meal_id` | The full Cartesian scenario is 77 centers × 51 meals × 145 weeks = 569,415 possible triples; against 456,548 observed records, this yields 112,867 theoretically unobserved triples under a full-availability assumption. Separately, Stage 2D found weeks 1–145 complete (145/145, zero missing global week IDs); 45 of 51 meals appeared in all 145 weeks, while meals 1571, 2104, 2490, 2569, 2664, and 2956 had 58, 58, 20, 16, 12, and 58 unobserved weeks, respectively. Of 3,927 possible center-meal pairs, 3,597 were observed and 330 were never observed; 2,129 of the 3,597 observed pairs had at least one unobserved week between their first and last observed week. These are distinct metrics and must not be added together or treated as confirmed missing records. | 112,867 theoretical center-meal-week triples under full availability; separately, 330 unobserved center-meal pairs and 2,129 observed pairs with internal unobserved weeks | Not interpreted as a missing-record percentage; availability is unknown | The theoretical triple count is the full Cartesian space minus observed records. Saved Stage 2D outputs separately report global, meal-level, and observed pair coverage. No meal-availability calendar was provided. | Obtain availability information and business rules before interpreting coverage gaps. | Do not assume all meals were available at all centers in all weeks; do not create synthetic records or fill unobserved combinations with zero demand; do not delete records. | Pending Availability Information | The 112,867 figure is a theoretical full-availability count; 330 counts pairs never observed; 2,129 counts observed pairs with internal week gaps. None confirms missing records without availability evidence. | 0 | 0 | Verify availability rules and source records before any gap-filling; if later approved, distinguish imputed values from observed demand and validate counts and totals. |
| DQ-07 | Separate `test.csv`; reserved for optional machine-learning work | `week`; `num_orders` | The test dataset contains 32,573 rows for weeks 146–155 and has no `num_orders` target. It is not part of the Stage 2A–2D core historical assessment. | 32,573 test rows | 100% of test rows | Existing test schema description records weeks 146–155 and absence of `num_orders`; the test data is kept separate from the core assessment. | Keep test separate from labeled historical analysis and preserve the source unchanged. | Do not use test records in historical demand totals; preserve raw test data unchanged and reserve it for the optional machine-learning extension. | Resolved | This decision concerns dataset separation only; it does not imply test missingness, duplicate, price, or coverage results were assessed in Stage 2A–2D. | 0 | Not applicable; test has no `num_orders` | Confirm test remains unchanged and excluded from historical target totals; do not infer or add a target during core preparation. |
| DQ-08 | Training and test source provenance | `week_start`; `week_end`; primary identifier `week` | `week_start` and `week_end` exist in the actual training and test CSV schemas and parse consistently as date-like values. Their source and business authenticity have not been independently verified. The project brief defines `week` as the sequential time identifier and states there are no verified real calendar dates. | Not quantified | Not quantified | CSV schemas and date-like parsing; project specification and `AGENTS.md` identify week as sequential and calendar dates as unverified. | Preserve source values and verify provenance before assigning business-calendar meaning. | Preserve the original values; use `week` as the primary sequential identifier; do not claim the additional date fields are verified business calendar dates; revisit after provenance verification. | Pending Provenance Verification | Parseable date-like values do not independently establish authentic business dates or provenance. | 0 | 0 | Verify field provenance with an authoritative source; if later transformations are made, reproduce and validate them without altering raw values. |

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
