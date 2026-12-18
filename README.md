# U.S. Housing Affordability Analysis (2012–2025)

## Overview

This project examines historical changes in housing affordability across the United States between 2012 and 2025 using data from Redfin's Housing Affordability Tracker.

The research investigates how housing prices have changed relative to household incomes, identifies geographic differences in affordability, and evaluates whether housing affordability has significantly deteriorated over time.

## Dataset

**Source:** [Redfin Housing Affordability Tracker](https://www.redfin.com/news/data-center/downloads/#card-affordability)

- Original dataset: 1,885,450 observations
- 28 variables
- Monthly observations from January 2012 to September 2026
- Analysis period: 2012–2025
- Final baseline dataset: 8,566 observations

The analysis focuses on all residential properties, all household income groups, and a 20% down payment scenario.

## Technologies

- Python
- Pandas and NumPy — Data cleaning and analysis
- Matplotlib — Data visualization
- SciPy — Statistical hypothesis testing
- Jupyter Notebook — Research and analysis

## Methodology

The analysis includes:

1. Data cleaning and preprocessing
2. Feature engineering, including the Price-to-Income Ratio (PIR)
3. Historical trend analysis
4. State-level and regional comparisons
5. Geographic inequality analysis using standard deviation and coefficient of variation
6. Paired t-test and confidence interval estimation

## Key Findings

- Average state-level PIR increased by approximately **41.1%** between 2012 and 2025.
- Average median home prices increased by approximately **122%**, compared with **57%** for household incomes.
- **50 of 51** geographic areas experienced an increase in PIR.
- Nevada recorded the largest percentage increase in PIR, approximately **142.6%**.
- The West had the highest average regional PIR in both 2012 and 2025, while the Midwest had the lowest.
- A paired t-test identified a statistically significant increase in average PIR (*p* < 0.001).
- Absolute geographic dispersion increased slightly, while relative dispersion decreased.

## Limitations

The analysis uses nominal prices and incomes, and some observations have missing values or unusually low transaction volumes. Findings are based on state-level aggregates rather than individual household transactions.

## Data Source

Redfin. [Housing Affordability Tracker](https://www.redfin.com/news/data-center/downloads/#card-affordability).

## Author

Abdurahim Sanginov

Computer Science — Ramapo College of New Jersey

CMPS 240: Data Analytics in Python | Fall 2026