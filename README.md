# ML6 x Emergent Imbalance Forecasting

This repository contains my solution work for an electricity imbalance forecasting challenge focused on the Belgian grid. The goal is to forecast short-term system imbalance using historical imbalance prices, balancing signals, load forecasts, renewable generation data, and balancing market bids.

The original workshop handouts and slide decks are intentionally not included here. They are private training material. This repo keeps only the shareable project work: the notebooks, the project description, and the setup needed to reproduce the analysis once the data is available locally.

## Project Goal

Forecast the minute-level target imbalance over the holdout period starting on `2026-02-01 00:00:00+00:00`, while avoiding look-ahead bias and only using information that would have been available at prediction time.

## Repository Structure

```text
.
├── notebooks/
│   ├── 01_baseline_workshop.ipynb
│   └── 02_advanced_solution.ipynb
├── data/
├── .gitignore
├── README.md
└── requirements.txt
```

## Notebooks

[`notebooks/02_advanced_solution.ipynb`](/home/frederikcaeyman/Projects/ML6xEmergent/notebooks/02_advanced_solution.ipynb) is the main notebook. It contains the full working pipeline:

- loading and aligning parquet datasets
- handling missing values
- engineering lag, rolling, spread, calendar, and bid-based features
- training minute-specific XGBoost and LightGBM models
- building an ensemble forecast for the test period

[`notebooks/01_baseline_workshop.ipynb`](/home/frederikcaeyman/Projects/ML6xEmergent/notebooks/01_baseline_workshop.ipynb) is kept as a lighter baseline reference. It is useful for showing progression, but it is not required to understand or run the advanced notebook.

## Data

Place the required parquet files in `data/`. The raw data is excluded from git.

Expected files:

- `df_target_before_feb_2026.parquet`
- `df_hist_1_min_imbalance_prices.parquet`
- `df_hist_1_min_balancing_volumes.parquet`
- `df_hist_1_min_balancing_prices.parquet`
- `df_hist_15_min_imbalance_prices.parquet`
- `df_hist_15_min_balancing_volumes.parquet`
- `df_hist_15_min_balancing_prices.parquet`
- `df_hist_15_min_load_forecast.parquet`
- `df_hist_15_min_solar_power_generation.parquet`
- `df_hist_15_min_wind_power_generation.parquet`
- `df_hist_15_min_incremental_bids.parquet`
- `df_hist_15_min_decremental_bids.parquet`

## Approach Summary

The advanced notebook extends a simple baseline into a feature-rich tabular forecasting pipeline:

- delay-aware feature construction to reduce look-ahead bias
- multi-resolution features from 1-minute and 15-minute data
- calendar and cyclical time encodings
- forecast-versus-realized error features for load, solar, and wind
- aggregated bid statistics for incremental and decremental balancing bids
- minute-specific ensemble models to capture within-quarter-hour dynamics

## Setup

Create a Python environment and install dependencies:

```bash
pip install -r requirements.txt
```

Then open the notebooks with Jupyter:

```bash
jupyter lab
```

## Notes

- Notebook outputs were stripped to keep the repo clean.
- Internal download links and submission hooks were removed from the shareable version.
- Private workshop PDFs are kept outside version control.
