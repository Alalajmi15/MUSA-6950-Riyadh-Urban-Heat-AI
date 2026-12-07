
# Mapping Urban Heat in Riyadh Using Machine Learning

## Overview

This project examines land surface temperature (LST) in Riyadh, Saudi Arabia, using satellite imagery, building footprints, and machine learning.

The objective is to understand how vegetation and built-up characteristics relate to urban heat and how these relationships can inform urban cooling priorities.

**Course:** MUSA 6950 – AI for Urban Sustainability  
**University:** University of Pennsylvania  
**Student:** Alhaylam Alajmi  
**Semester:** Fall 2026

## Study Area and Data

The study focuses on Riyadh, Saudi Arabia, using a 500-meter spatial grid containing 4,700 observations.

### Data Sources

- Landsat 8 and Landsat 9 Collection 2 Level-2 imagery (August 2026)
- Global Human Settlement Urban Centre Database (GHS-UCDB)
- Microsoft Building Footprints
- WorldPop population estimates

WorldPop data were used for spatial context and were not included as predictors in the machine learning models.

## Model Predictors

The original analysis used three predictors:

1. Mean NDVI
2. Building count
3. Building coverage percentage

The improved analysis added:

4. Mean NDWI
5. Mean NDBI

NDBI represents a spectral proxy for built-up surfaces, not a direct measurement of impervious coverage.

## Methodology

### Data Processing

- Landsat surface reflectance processing
- Quality masking and raster alignment
- NDVI, NDWI, and NDBI calculations
- Zonal statistics using the 500-meter grid

### Machine Learning

The original project compared Linear Regression and Random Forest Regression, with SHAP used for model interpretation.

The improved analysis included:

- Random Forest hyperparameter tuning using GridSearchCV
- Adding NDWI and NDBI
- XGBoost model comparison
- Partial Dependence Plots (PDP)

The tuned Random Forest parameters were:

- `n_estimators = 300`
- `max_depth = 8`
- `min_samples_leaf = 3`

### Model Evaluation

- 80/20 training and testing split
- Five-fold spatial GroupKFold cross-validation
- 5 × 5 km spatial blocks
- R², RMSE, and MAE metrics

The original notebook initially calculated spatial cross-validation using the full dataset. A separate consistency-check notebook re-evaluated the original Linear Regression and Random Forest models using training data only, following the same spatial grouping approach used in the improvements notebook.

The spatial cross-validation results reported below use the training-only evaluation approach.

## Model Performance

### Held-out Test Results

| Model | R² | RMSE (°C) | MAE (°C) |
|---|---:|---:|---:|
| Original Random Forest | 0.3440 | 1.4770 | 1.0680 |
| Tuned Random Forest | 0.3597 | 1.4591 | 1.0607 |
| Random Forest + NDWI | 0.4504 | 1.3519 | 0.9925 |
| Random Forest + NDWI + NDBI | 0.5033 | 1.2852 | 0.9280 |
| XGBoost | 0.4987 | 1.2911 | 0.9338 |

### Spatial Cross-Validation Results

Five-fold GroupKFold with 5 km spatial blocks, evaluated on training data only.

| Model | Mean R² | Mean RMSE (°C) | Mean MAE (°C) |
|---|---:|---:|---:|
| Original Linear Regression | 0.2403 | 1.5627 | 1.2098 |
| Original Random Forest | 0.2915 | 1.5092 | 1.1368 |
| Tuned Random Forest | 0.3126 | 1.4867 | 1.1203 |
| Random Forest + NDWI | 0.3968 | 1.3916 | 1.0555 |
| Random Forest + NDWI + NDBI | 0.4112 | 1.3665 | 0.9925 |
| XGBoost | 0.4214 | 1.3561 | 0.9885 |

## Main Findings

- Adding NDWI and NDBI improved Random Forest predictive performance.
- The final Random Forest achieved a test R² of 0.5033 and RMSE of 1.2852°C.
- XGBoost achieved a slightly higher mean spatial cross-validation R² of 0.4214.
- Higher NDVI was generally associated with lower predicted LST.
- Higher NDBI was generally associated with higher predicted LST.
- NDWI showed a nonlinear relationship with predicted LST.

These findings represent statistical associations rather than causal relationships.

## Project Visualizations

### Land Surface Temperature Map

![Riyadh LST Map](outputs/Riyadh_LST_Map.png)

### Original Model Comparison

![Model Performance](outputs/Model_Performance.png)

### SHAP Feature Importance

![SHAP Feature Importance](outputs/SHAP_Feature_Importance.png)

The improved analysis also includes Partial Dependence Plots for the five model predictors.

## Urban Planning Implications

Areas with high surface temperatures and limited vegetation may be useful starting points for investigating urban cooling priorities.

The findings are exploratory and do not directly establish where specific greening interventions should be implemented.

## Project Structure

- `Riyadh_Urban_Heat_AI.ipynb` – Original analysis
- `Riyadh_AI_Feedback_Improvements.ipynb` – Improved models
- `Riyadh_Spatial_CV_Consistency_Check.ipynb` – Training-only spatial cross-validation for original models
- `data/` – Source and processed datasets
- `outputs/` – Maps and figures
- `outputs/final_documentation/` – Final report and figures
- `website/` – Project website
- `README.md` – Project documentation

## Project Website

The website is built using HTML and CSS.

Website source: `website/index.html`

Public website: https://alalajmi15.github.io/MUSA-6950-Riyadh-Urban-Heat-AI/

## Tools and Libraries

Python, Jupyter Notebook, GeoPandas, Rasterio, Pandas, NumPy, Matplotlib, Scikit-learn, XGBoost, and SHAP.

## Data Sources

- USGS – Landsat Collection 2
- European Commission Joint Research Centre – GHS-UCDB
- Microsoft – Building Footprints
- WorldPop – Population Estimates

## Limitations

- Satellite observations cover a limited period in August 2026.
- The 500-meter grid may not capture smaller-scale temperature variation.
- Building heights and Sky View Factor were not included.
- Independent land-cover classification was not included in the improved models.
- NDBI is not a direct impervious-surface measurement.
- XGBoost was not grid-search tuned.
- Spatial cross-validation showed limitations in geographic generalization.
- Model associations should not be interpreted as causal effects.

Future research could include additional urban-form variables, multi-season imagery, and field validation.

## Reproducibility

The project uses the `riyadh_ai` Conda environment.

The original analysis and improvement notebooks should be executed in their documented order. The spatial cross-validation consistency-check notebook can then be run to reproduce the training-only evaluation of the original models.

Source Landsat imagery and processed datasets are needed to reproduce the complete workflow.

## Academic Context

Final project for **MUSA 6950 – AI for Urban Sustainability**, University of Pennsylvania, Fall 2026.
