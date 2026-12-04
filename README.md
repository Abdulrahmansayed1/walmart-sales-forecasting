# Walmart Sales Forecasting

Weekly sales forecasting for 45 Walmart stores (Feb 2010 to Oct 2012), built in three milestones: data cleaning and EDA, analysis and visualization, and model development.

Built as part of my DEPI (Digital Egypt Pioneers) training.

## At a glance

- 6,435 weekly sales records, 45 stores, 143 weeks (Feb 2010 to Oct 2012)
- Best model across all stores: tuned XGBoost, **MAPE 4.52%** and MAE $45,150 on the 2012 test year
- Best single-store model: Prophet on Store 1, **MAPE 3.74%**
- Holiday weeks average about $81,600 more in weekly sales than non-holiday weeks (t-test p = 0.0031)

## Data

- Walmart weekly sales: 6,435 rows, 45 stores, 143 weeks (2010-02-05 to 2012-10-26)
- Columns: `Store`, `Date`, `Weekly_Sales`, `Holiday_Flag`, `Temperature`, `Fuel_Price`, `CPI`, `Unemployment`
- No missing values and no duplicates in the raw data

## Milestones

### 1. Collection, exploration and preprocessing (`Milestone1_EDA.ipynb`)

- Date parsing, time features (year, month, week, quarter, season, year-end flag)
- Outlier check with the IQR method: 34 outliers (0.5%) in `Weekly_Sales`
- Added features: log of sales, per-store lag 1, lag 4 and 4-week rolling mean, normalized weather/fuel/CPI/unemployment
- Output: `cleaned_sales_data.csv` (6,435 rows, 23 columns)

### 2. Analysis and visualization (`Milestone2_Analysis_Visualization.ipynb`)

- Average weekly sales per store: about $1.05M
- Holiday weeks average higher than non-holiday weeks ($1,122,888 vs $1,041,256). The t-test is significant (t = 2.96, p = 0.0031)
- Highest average sales by season: Winter
- Correlations with weekly sales are weak: Unemployment -0.11, CPI -0.07, Temperature -0.06, Fuel price 0.01
- Interactive Plotly dashboard: `milestone2_dashboard.html` (download it and open it in a browser)
- Output after dropping rows without lag values: `model_ready_data.csv` (6,255 rows)

### 3. Model development (`Milestone3_Model_Development.ipynb`)

Models: SARIMA, Prophet, XGBoost, plus RandomizedSearchCV tuning for XGBoost (TimeSeriesSplit, 3 splits).

- SARIMA and Prophet: trained on Store 1 only, 80/20 time split (test: 2012-04-20 to 2012-10-26)
- XGBoost: all stores, trained before 2012-01-01 and tested from 2012-01-01 (4,320 train rows, 1,935 test rows)

| Model | RMSE ($) | MAE ($) | MAPE (%) | Scope |
|---|---|---|---|---|
| XGBoost (base) | 65,462 | 44,529 | 4.65 | All stores |
| XGBoost (tuned) | 67,534 | 45,150 | 4.52 | All stores |
| Prophet | 78,754 | 58,729 | 3.74 | Store 1 only |
| SARIMA | 231,400 | 206,054 | 13.24 | Store 1 only |

Prophet and SARIMA were tested on a different set than XGBoost, so their numbers are not directly comparable. Best tuned parameters: `subsample=0.7`, `n_estimators=200`, `min_child_weight=5`, `max_depth=4`, `learning_rate=0.05`, `colsample_bytree=0.8`. The tuned model is saved as `best_xgb_model.pkl`.

Note: the notebook's final written summary table uses rounded approximate figures that differ from the printed results above. The table here uses the printed outputs.

## Files

- `Milestone1_EDA.ipynb`, `Milestone2_Analysis_Visualization.ipynb`, `Milestone3_Model_Development.ipynb`: the three notebooks
- `cleaned_sales_data.csv`: output of milestone 1
- `model_ready_data.csv`: model input for milestone 3
- `milestone2_dashboard.html`: interactive dashboard
- `best_xgb_model.pkl`: saved tuned XGBoost model (load only if you trust the source)

The original raw `data.csv` is not included, so milestone 1 needs it in place to rerun from the start. Milestones 2 and 3 can be run from the CSV files here.
