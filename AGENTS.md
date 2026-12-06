# AGENTS.md — Food Demand Analysis Project Guidelines

## Project Context & Objectives
This repository contains an end-to-end data analytics project for a meal delivery enterprise operating across multiple fulfillment centers. The objective is to analyze historical demand patterns, assess observed associations and statistical comparisons involving marketing promotions (emailers and homepage features), quantify price sensitivity/discounts, and evaluate demand volatility across meal categories. Promotional results should be described as observed lifts or differences rather than proven causal impact unless supported by an appropriate experimental or causal identification design.

Primary Deliverables:
- Joined and cleaned datasets with documented cleaning decisions (`docs/cleaning_decisions.md`).
- Key Performance Indicators (KPIs) and statistical hypothesis tests (`notebooks/`).
- Executive-level visualizations (`reports/figures/`).
- Business summary report (`README.md`) and stakeholder presentation slides.

---

## Data Schema & Definitions
The raw data consists of three relational files placed in `data/raw/`:

1. `train.csv`:
   - `id`: Record identifier, subject to uniqueness validation.
   - `week`: Sequential week number (1 to 145).
   - `week_start` and `week_end`: Additional fields present in the provided `train.csv`. The project brief defines `week` as a sequential week number and states that there are no real calendar dates. Do not assume `week_start` or `week_end` are valid calendar dates without verification.
   - `center_id`: Identifier for the fulfillment center.
   - `meal_id`: Identifier for the meal item.
   - `checkout_price`: Final price charged to customer.
   - `base_price`: Original list price before discounts.
   - `emailer_for_promotion`: Binary flag (1 if email promotion was sent, 0 otherwise).
   - `homepage_featured`: Binary flag (1 if meal was featured on homepage, 0 otherwise).
   - `num_orders`: Target variable (total orders placed).

2. `fulfilment_center_info.csv`:
   - `center_id`: Identifier linking to `train.csv`.
   - `city_code`: Anonymized city location code.
   - `region_code`: Anonymized region code.
   - `center_type`: Operational classification of the center (Type_A, Type_B, etc.).
   - `op_area`: Operational area associated with the fulfillment center.


3. `meal_info.csv`:
   - `meal_id`: Identifier linking to `train.csv`.
   - `category`: Culinary classification (e.g., Beverages, Rice, Salads).
   - `cuisine`: Cuisine style (e.g., Italian, Thai, Indian).

### Additional Dataset: `test.csv`
- This additional dataset is supplied for the optional Machine Learning extension.
- It contains predictor and identifier columns: `id`, `week`, `center_id`, `meal_id`, `checkout_price`, `base_price`, `emailer_for_promotion`, and `homepage_featured`.
- It does not contain the target column `num_orders` and must not be treated as labeled training data.
- Preserve it as raw data; do not modify it directly.

---

## Non-Negotiable Operational Rules (Governance & Standards)

### Rule 1: Data Integrity & Immutability
- **Strict Data Protection:** Files inside `data/raw/` must NEVER be altered, overwritten, or modified directly.
- **Join Integrity Verification:** After every join, document row counts and total `num_orders` before and after the operation. Investigate any unexpected row-count, duplicate, or `num_orders` changes before proceeding.
- **Intentional Deletion Verification:** After any intentional deletion, document the number of removed rows, the change in total `num_orders`, and the reason for deletion.

### Rule 2: Analytical & Reporting Rigour
- **Traceability:** Every reported metric, figure, or percentage must be traceable to a reproducible calculation in a notebook under `notebooks/`.
- **Causality Constraint:** Statistical significance alone does not establish causality. Causal claims require an appropriate experimental or defensible causal identification design.
- **Scope Limitations:** Every summary report must document analytical limitations, including relevant constraints such as anonymized locations, week representation, unmeasured external factors, and the observational or experimental nature of the available data.

---

## Skills

### Custom Project Skills
These project-specific skills encode analysis rules for this repository.

### 1. Promotion Impact Evaluator
- **Path:** `.github/skills/eval_promo_impact/SKILL.md`
- **Purpose:** Evaluates the net lift of `emailer_for_promotion` and `homepage_featured` on order volumes per meal-center pair using comparative statistics and hypothesis testing (e.g., Welch's t-test / Mann-Whitney U test).

### 2. Demand Volatility & Buffer Calculator
- **Path:** `.github/skills/calc_demand_volatility/SKILL.md`
- **Purpose:** Computes the Coefficient of Variation ($CV = \frac{\sigma}{\mu}$) per meal-center combination to isolate high-variance items requiring safety stock buffers.

### Reusable External Skills
These reusable external skills provide general-purpose support and are not project-specific customizations.

### 3. Find Skills
- **Path:** `.agents/skills/find-skills/SKILL.md`
- **Purpose:** Helps discover and install reusable skills from the agent-skills ecosystem.

### 4. Exploratory Data Analysis
- **Path:** `.github/skills/exploratory-data-analysis/SKILL.md`
- **Purpose:** Provides bounded, local exploratory analysis and data-quality checks for supported file formats.

### 5. Matplotlib
- **Path:** `.github/skills/matplotlib/SKILL.md`
- **Purpose:** Provides reusable guidance for creating and customizing executive-ready scientific and statistical visualizations.

External skill sources, provenance, and license notices are documented in `THIRD_PARTY_NOTICES.md`.

---

## Repository Architecture

```text
food-demand-analysis/
├── .agents/
│   └── skills/
│       └── find-skills/
│           └── SKILL.md
├── .github/
│   └── skills/
│       ├── calc_demand_volatility/
│       │   └── SKILL.md
│       ├── eval_promo_impact/
│       │   └── SKILL.md
│       ├── exploratory-data-analysis/
│       │   └── SKILL.md
│       └── matplotlib/
│           └── SKILL.md
├── data/
│   └── raw/
│       ├── fulfilment_center_info.csv
│       ├── meal_info.csv
│       ├── test.csv
│       └── train.csv
├── docs/
│   ├── PROJECT_SPEC.md
│   └── cleaning_decisions.md
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_analysis_and_viz.ipynb
├── reports/
│   └── figures/           # Exported visualizations (.png format, executive-ready)
├── .gitignore
├── AGENTS.md
├── README.md
├── THIRD_PARTY_NOTICES.md
└── skills-lock.json
```
