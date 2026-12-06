# Food Demand Analysis

## Overview

A meal delivery company operates through multiple fulfilment centers and purchases perishable ingredients each week. Because purchasing decisions rely heavily on estimates and individual experience, some centers experience food waste while others face meal shortages.

This ongoing project will analyze historical demand patterns and develop evidence-based recommendations to support purchasing, inventory planning, and business decisions. The analysis will distinguish observed patterns from causal claims; observational data alone cannot establish that promotions or pricing changes caused a change in demand.

## Business Objectives

- Analyze weekly demand patterns.
- Identify the meals and categories contributing most to demand.
- Evaluate fulfilment-center performance.
- Examine associations between promotional activities and demand.
- Analyze relationships between discounts, prices, and demand.
- Measure demand volatility to support inventory prioritization.

## Dataset Overview

The project uses the following provided datasets:

| Dataset | Purpose |
| --- | --- |
| `train.csv` | Weekly meal-order records by fulfilment center, including prices, promotion indicators, and `num_orders`, the observed order count. |
| `fulfilment_center_info.csv` | Center attributes such as anonymized city and region codes, center type, and operational area. |
| `meal_info.csv` | Meal attributes used to classify meals by category and cuisine. |
| `test.csv` | Identifier and predictor fields supplied for the optional machine-learning extension. It does not contain the `num_orders` target. |

Place the raw files in `data/raw/`. Raw datasets are excluded from GitHub and must not be modified or published. Do not reproduce raw data in this repository or in project reports. The optional `test.csv` dataset is reserved for the machine-learning extension; it is not labeled training data.

## Analytical Questions

1. How does total demand change from week to week across the 145 sequential weeks?
2. Which meal categories and meals contribute most to total demand, including the items that account for approximately 80% of orders?
3. Which fulfilment centers have the highest demand, and how do demand and performance differ by center type?
4. How are email promotions and homepage features associated with order volume, individually and together?
5. What is the relationship between discount levels, prices, and order volume?
6. Which meals have the most volatile demand, and may need greater inventory buffers?

## Methodology

The planned analysis includes:

- Data preparation, join-integrity checks, and data-quality assessment.
- Exploratory Data Analysis (EDA) of weekly, meal, category, and center-level patterns.
- KPI calculations, including order volume, revenue, discounts, promotion rates, and demand volatility.
- Statistical hypothesis testing and comparisons of promotional groups, interpreted as associations rather than proof of causality.
- Demand volatility analysis to support inventory prioritization.
- Data visualizations to communicate patterns and comparisons.
- Evidence-based business recommendations with measurable success indicators.

## Tools and Technologies

The project setup and planned analysis use:

- Python
- Pandas
- Jupyter Notebook
- Matplotlib
- Git and GitHub

These are the project’s supported tools; this list does not imply that analysis or results have already been completed.

## Copilot Skills

The project includes five skill directories as Copilot customization deliverables:

| Skill | Type | Path |
| --- | --- | --- |
| Find Skills | External | `.agents/skills/find-skills/` |
| Exploratory Data Analysis | External | `.github/skills/exploratory-data-analysis/` |
| Matplotlib | External | `.github/skills/matplotlib/` |
| Promotion Impact Evaluator | Project-specific | `.github/skills/eval_promo_impact/` |
| Demand Volatility & Buffer Calculator | Project-specific | `.github/skills/calc_demand_volatility/` |

External skill sources, provenance, and license notices are documented in `THIRD_PARTY_NOTICES.md`.

## Repository Structure

```text
food-demand-analysis/
├── .agents/
│   └── skills/
│       └── find-skills/
├── .github/
│   └── skills/
├── data/
│   └── raw/                 # Local raw datasets; excluded from GitHub
├── docs/
│   ├── PROJECT_SPEC.md
│   └── cleaning_decisions.md
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_analysis_and_viz.ipynb
├── reports/
│   └── figures/             # Planned exported visualizations
├── AGENTS.md
├── README.md
└── THIRD_PARTY_NOTICES.md
```

## Project Status

The project is currently in its initial setup and preparation phase. Statistical analysis, visualizations, and business recommendations have not yet been completed. No findings or recommendations are reported in this README.

## Limitations

- Fulfilment-center city and region identifiers are anonymized, limiting geographic interpretation.
- Weeks are sequential identifiers; verified calendar dates are not available. Any date-like fields require validation before being treated as calendar dates.
- Promotion data is observational. Associations or statistically significant differences do not by themselves establish promotional causality.
- External factors that may affect demand, such as seasonality, weather, or local events, may not be available in the provided data.

## Future Work

The project is planned in six stages:

1. **Project setup and Copilot customization:** maintain the project structure, working rules, and relevant reusable skills.
2. **Data preparation and cleaning:** validate and join the raw datasets, assess data quality, and document cleaning decisions.
3. **Statistical analysis and KPIs:** investigate demand patterns, center and meal performance, promotions, prices, and discounts.
4. **Visualizations:** create and export clear, evidence-led figures for the analytical questions.
5. **Report and README:** summarize completed results, answer the analytical questions, document limitations, and develop measurable recommendations once supported by analysis.
6. **Presentation:** prepare a concise stakeholder presentation covering the business problem, evidence, recommendations, limitations, and project approach.

An optional machine-learning extension may use `test.csv` for demand prediction after the core analysis; it is not part of the six planned stages above.
