# XAI Climate Dashboard

An interactive Streamlit dashboard that predicts global CO2 emissions with interpretable machine learning models and shows why each model made its prediction.

Built for a research project at Deakin University (SIT724 / SIT746), "Towards Explainable AI Dashboards for Climate Change Mitigation". The audience is policymakers and environmental analysts, not just data scientists, so the focus is on models whose reasoning can be read directly: linear coefficients, feature importances and plain if/then decision rules.

> **Note on data:** the dataset is synthetic. It is generated in code (`generate_climate_dataset`) to follow the general shape of public sources (NASA GISTEMP temperature anomalies, World Bank CO2 emissions, IEA renewable energy growth) for 1995-2022. It is not downloaded real-world data, and results should not be read as real forecasts.

## Features

The dashboard has four tabs:

- **Climate Overview** - headline metrics for 2022 (temperature anomaly, global CO2, renewable share) with change since 1995, plus trend charts for temperature, CO2 emissions and renewable energy share.
- **Predictions & Model Performance** - a comparison table of MAE, RMSE, R2 and 3-fold cross-validated R2 for each model, and an actual-vs-predicted chart for the held-out test years.
- **Explainability** - Linear Regression coefficients (which features push CO2 up or down), Random Forest feature importances, and the Decision Tree's top rules printed as readable text.
- **Scenario Analysis** - a slider for renewable energy share (10-80%). Each model predicts CO2 at the chosen share, with all other inputs held at 2022 levels, and a chart shows how the prediction changes across the full range.

The same script can also run as a command-line pipeline that saves 11 static charts (trends, correlation matrix, model comparison, residuals, decision tree diagram, scenario curve) and prints a text report.

## Tech stack

- Python
- Streamlit (interactive dashboard)
- scikit-learn (models, metrics, feature importances, tree rules)
- pandas, NumPy (data generation and feature engineering)
- Matplotlib, seaborn (charts)

## How it works

1. **Data** - `generate_climate_dataset()` builds a yearly table (1995-2022) of temperature anomaly, total and per-capita CO2, renewable share, GDP per capita, and solar and wind output. A fixed random seed (42) keeps runs reproducible.
2. **Features** - `engineer_features()` adds 1- and 2-year CO2 lags, a CO2/GDP ratio, year-on-year renewable growth and combined solar + wind output. The target is total CO2 emissions (Mt).
3. **Split** - a time-based split holds out the last 5 years as the test set. Features are scaled with `MinMaxScaler`.
4. **Models** - Linear Regression, a Decision Tree (max depth 6) and a Random Forest (200 trees, max depth 8).
5. **Explainability** - built-in, model-specific methods: Linear Regression coefficients, tree `feature_importances_`, and `export_text` / `plot_tree` for the decision tree. SHAP and LIME are not used.
6. **Dashboard** - `run_streamlit_dashboard()` caches the generated data and trained models with `st.cache_data`, then renders the four tabs.

## Getting started

Requires Python 3 (no specific version is pinned) and pip.

```bash
git clone https://github.com/Hardik364/Dashboard.git
cd Dashboard
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Run the interactive dashboard:

```bash
streamlit run app.py
```

Run the offline research pipeline instead (saves PNG charts to `climate_xai_outputs/` and prints a results report):

```bash
python climate_xai_dashboard.py
```

No data files, API keys or environment variables are needed: the dataset is generated at runtime. The script creates a `climate_xai_outputs/` folder in the working directory when it is imported.

## Project structure

```
.
├── app.py                      # Streamlit entry point (used for Streamlit Cloud)
├── climate_xai_dashboard.py    # Data generation, features, models, explainability, charts, dashboard
└── requirements.txt            # Python dependencies (unpinned)
```

## Deployment

`app.py` is set up as the entry point for Streamlit Community Cloud: point a new app at this repository with `app.py` as the main file.
