# Uncertainty-Aware Temporal Learning for One-Month-Ahead Drought Prediction in Ethiopia: Probabilistic Forecasting and Explainability

A systematic, reproducible research pipeline for one-month-ahead **three-month Standardized Precipitation Index (SPI-3)** forecasting across five Ethiopian regions using satellite rainfall observations, land-surface reanalysis predictors, statistical and machine learning baselines, categorical extreme-drought metrics, and model behavior diagnostics.

> **Scope & Status Note:** This repository currently covers **Phases 1–5 (Steps 1–50)** of the study, encompassing Earth Engine setup, CHIRPS and ERA5-Land monthly extraction and validation, zero-adjusted Gamma SPI-3 construction, leakage-safe feature engineering and chronological splitting, and baseline/statistical/ML model evaluation. Graph-temporal and graph-convolutional models are intentionally excluded from this study.

---

## 1. Research Objective & Study Design

The pipeline predicts one-month-ahead SPI-3 ($\text{SPI3}_{r,t+1}$) for region $r$ at forecast origin month $t$ using strictly historical and origin-available predictors (up to and including month $t$). Its broader goals are to compare persistence and classical time-series baselines against tabular machine learning models and a Temporal GRU across:

* Point forecasting accuracy and extreme-drought event detection ($\text{SPI-3} \le -1.5$)
* Temporal stability across multi-year eras and seasonal regimes
* Spatial transferability across Ethiopian administrative regions
* Computational runtime/resource cost and model explainability diagnostics

---

## 2. Study Regions, Timeline & Data Splits

### Target Regions (5)
Matched to `FAO/GAUL/2015/level1` via `ADM1_NAME`:
* **Amhara**
* **Tigray**
* **Afar**
* **Oromia**
* **Somali**

### Timeline & Chronological Splits
* **Full Study Window:** September 1981 – December 2025 (532 calendar months; 2,660 region-month records across 5 regions)
* **SPI-3 Gamma Calibration Window:** September 1981 – December 2010 (calendar-month zero-adjusted Gamma fits per region; 60/60 region-month fits succeeded)
* **Chronological Splits (partitioned strictly by `target_date`):**

| Split | Target Date Range | Rows | Role in Workflow |
| :--- | :--- | :---: | :--- |
| **Train** | 1981-11 – 2010-12 | 1,750 | SPI-3 calibration (1981-09–2010-12), imputers/scalers, baseline & ML model fitting |
| **Validation** | 2011-01 – 2017-12 | 420 | Model/hyperparameter/threshold tuning (held out from final test evaluation) |
| **Test** | 2018-01 – 2025-12 | 480 | Final held-out out-of-sample evaluation after specifications are fixed |

---

## 3. Data Sources & Feature Engineering

### Primary & Optional Data Sources
* **CHIRPS Daily (`UCSB-CHG/CHIRPS/DAILY`):** Aggregated to monthly rainfall (`rainfall_mm`) via regional mean over each `FAO/GAUL/2015/level1` polygon at `scale=5566` m; 3-month rolling precipitation (`precip_3month_mm`) is also computed.
* **ERA5-Land Monthly Aggregated (`ECMWF/ERA5_LAND/MONTHLY_AGGR`):** Extracted at `scale=11132` m:
  * `temperature_2m` (K $\rightarrow$ `temperature_c` in °C)
  * `volumetric_soil_water_layer_1` (`volumetric_soil_water_layer_1`)
  * `potential_evaporation_sum` (m $\rightarrow$ `potential_evaporation_mm`, preserving source sign convention)
* **Optional Large-Scale Climate Indices:** Hooked at `data/climate_indices_monthly.csv` (e.g., Niño 3.4, DMI, TNA) when verified, origin-available monthly series are supplied.

### Engineered Predictors (29 Numeric Features)
Built without future leakage so every predictor at origin $t$ reflects information available up to month $t$:
* **Lagged Rainfall & SPI-3:** `rainfall_mm`, `spi3`, and lags at 1, 2, 3, 6, and 12 months
* **Rolling Rainfall Statistics:** Rolling mean and standard deviation over 3-month, 6-month, and 12-month windows
* **Calendar & Cyclical Seasonality:** `calendar_month`, `month`, `month_sin`, and `month_cos`
* **Lagged Land-Surface Predictors:** 1-month lagged `temperature_c`, `volumetric_soil_water_layer_1`, and `potential_evaporation_mm`

---

## 4. Drought Severity & Event Thresholds

SPI-3 values are mapped to four standard drought severity classes:

| SPI-3 Condition | Drought Category |
| :--- | :--- |
| $\text{SPI-3} > -1.0$ | No drought |
| $-1.5 < \text{SPI-3} \le -1.0$ | Moderate drought |
| $-2.0 < \text{SPI-3} \le -1.5$ | Severe drought |
| $\text{SPI-3} \le -2.0$ | Extreme drought |

Binary severe/extreme drought event metrics (**POD**, **FAR**, **CSI**, **HSS**) evaluate events defined by **$\text{SPI-3} \le -1.5$**.

---

## 5. Step-by-Step Pipeline (Phases 1–5, Steps 1–50)

* **Phase 1 (Steps 1–10) — Dataset & Timeline Setup:** Initializes Google Earth Engine (`drought-prediction-500205`), verifies the 5 target regions and geometries, confirms CHIRPS temporal coverage, renders interactive Folium boundary maps, and writes `results/environment_info.json` and `results/timeline_metadata.json`.
* **Phase 2 (Steps 11–20) — Rainfall & Climate Extraction:** Extracts CHIRPS and ERA5-Land monthly series across the 5 regions in resumable batches (`chirps_monthly_progress.csv` and `ethiopia_regional_era5_progress.csv`), validates row counts, dates, units, and missingness, merges on `(region, date)` with one-to-one cardinality checks, and exports `results/ethiopia_regional_climate_monthly.csv`.
* **Phase 3 (Steps 21–30) — SPI-3 & Target Construction:** Computes 3-month rolling rainfall totals, fits zero-adjusted Gamma distributions per region and calendar month over 1981-09–2010-12, derives SPI-3 and severity categories, constructs the one-month-ahead target (`target_spi3_next_month` aligned to `target_date`), and saves `results/ethiopia_regional_spi3_drought_dataset.csv` and `results/spi3_configuration.json`.
* **Phase 4 (Steps 31–40) — Feature Engineering & Leakage-Safe Splits:** Generates the 29 lagged, rolling, and seasonal features, enforces origin-time filtering and target/future column exclusions, splits into Train/Validation/Test by `target_date`, and saves `results/spi3_model_ready.csv`, `results/spi3_feature_columns.csv`, `results/spi3_split_manifest.csv`, and `results/spi3_split_config.json`.
* **Phase 5 (Steps 41–50) — Baselines, Statistical Models & Initial Evaluation:**
  * Evaluates **Persistence** and rolling **ARIMA** and **SARIMA** baselines.
  * Fits preprocessing pipelines (`SimpleImputer(add_indicator=True)` + optional `StandardScaler`) strictly on training data for **Ridge**, **Random Forest**, **Extra Trees**, and **HistGradientBoosting**.
  * Computes continuous error metrics (MAE, RMSE, $R^2$), binary severe/extreme drought metrics (POD, FAR, CSI, HSS at $\text{SPI-3} \le -1.5$), multiclass severity metrics (macro-F1, balanced accuracy), error breakdowns across severity classes and seasons, Extra Trees impurity feature importance, and baseline comparison figures.

---

## 6. Observed Test Results (Jan 2018 – Dec 2025, $n = 480$)

Summary metrics from `results/spi3_baseline_test_metrics.csv` on the held-out 2018–2025 test set ($\text{SPI-3} \le -1.5$ for binary extreme/severe drought event metrics):

| Model | MAE | RMSE | $R^2$ | POD | FAR | CSI | HSS | Macro F1 | Balanced Acc. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Persistence** | 0.6548 | 0.9061 | 0.3087 | 0.1667 | 0.8333 | 0.0909 | 0.1342 | 0.3191 | 0.3195 |
| **Ridge** | 0.5684 | 0.7926 | 0.4712 | 0.0000 | 1.0000 | 0.0000 | -0.0191 | 0.2840 | 0.2812 |
| **Random Forest** | 0.5692 | 0.7523 | 0.5235 | 0.0000 | 1.0000 | 0.0000 | -0.0040 | 0.2922 | 0.2890 |
| **Extra Trees** | 0.5662 | 0.7580 | 0.5163 | 0.1111 | 0.6000 | 0.0952 | 0.1602 | 0.3101 | 0.2991 |
| **HistGradientBoosting** | 0.5552 | 0.7361 | 0.5438 | 0.0556 | 0.5000 | 0.0526 | 0.0932 | 0.2881 | 0.2872 |
| **ARIMA** | 0.6199 | 0.8272 | 0.4240 | 0.0000 | 1.0000 | 0.0000 | -0.0040 | 0.2700 | 0.2704 |
| **SARIMA** | 0.6208 | 0.8284 | 0.4222 | 0.0000 | N/A | 0.0000 | 0.0000 | 0.2794 | 0.2776 |

---

## 7. Key Artifacts Written to `results/`

* **Metadata & Configuration:** `environment_info.json`, `timeline_metadata.json`, `spi3_configuration.json`, `spi3_split_config.json`, `spi3_split_manifest.csv`, `spi3_feature_columns.csv`
* **Datasets:** `ethiopia_regional_climate_monthly.csv`, `ethiopia_regional_spi3_drought_dataset.csv`, `spi3_model_ready.csv` (plus resumable batch progress CSVs during extraction)
* **Evaluation & Diagnostics:** `spi3_baseline_test_metrics.csv`, test predictions, severity-stratified and seasonal error tables, Extra Trees impurity feature importance, and baseline comparison charts

---

## 8. Reproducibility, Guardrails & Limitations

* **Strict Origin-Time & Split Discipline:** Features at origin $t$ predict target at $t+1$, and Train/Validation/Test boundaries are enforced by `target_date`. Imputers, scalers, and models are fit only on training data; the 2018–2025 test set is kept untouched until model specifications are finalized.
* **Deterministic Seed:** Global random seed is set to `SEED = 42`.
* **Interpretability Caveat:** Feature importance and follow-up explainability diagnostics (such as SHAP, permutation importance, group ablation, temporal occlusion, seasonal sensitivity, and error/uncertainty analysis) reflect learned model behavior rather than physical causality.

---

## 9. Setup & Execution

* **Environment:** Python 3.13+ with `ee`, `folium`, `numpy`, `pandas`, `scipy`, `scikit-learn`, `statsmodels`, and `matplotlib`.
* **Earth Engine Access:** Authenticate with Google Earth Engine and ensure access to project `drought-prediction-500205`.
* **Running:** Execute the notebook cells sequentially from Step 1 through Step 50. Extraction checkpoints allow interrupted runs to resume from saved progress files.
````[cite: 1]

## Citation

**Researcher:** Samuel Ashagrre Guigsa.
i will add  citations of  the paper using its final published bibliographic information.

## Contact

**Researcher:** Samuel Ashagrre Guigsa (Main Author)  
               

**GitHub:** https://github.com/samuelashu21  
**ORCID:** https://orcid.org/0009-0009-7201-7032
