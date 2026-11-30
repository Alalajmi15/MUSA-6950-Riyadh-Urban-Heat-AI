# Mapping Urban Heat in Riyadh Using Machine Learning

**MUSA 6950 – AI for Urban Sustainability**  
University of Pennsylvania | Weitzman School of Design  
**Alhaylam Fahad Alajmi | Fall 2026**

## Project Overview

This project examines how vegetation and building characteristics are associated with land surface temperature (LST) in Riyadh, Saudi Arabia.

It uses satellite imagery, spatial data, and machine learning to identify patterns in urban heat and explore their implications for urban planning.

## Study Area and Data

The study covers approximately **1,103 km²** of Riyadh and uses a **500-meter spatial grid**.

Data sources include:

- **Landsat 8 and 9 Collection 2 Level-2 imagery** (August 25–26, 2026)
- **Global Human Settlement Urban Centre Database (GHS-UCDB)**
- **Microsoft Building Footprints**
- **WorldPop population estimates** (used for spatial context, not as a model predictor)

The final analysis includes **4,700 grid cells**.

## Methodology

Land surface temperature and NDVI were calculated from Landsat imagery. Building count and building coverage percentage were integrated into the spatial grid.

Three predictor variables were used:

- Mean NDVI
- Building count
- Building coverage percentage

Two supervised machine learning models were developed:

1. **Linear Regression** – Baseline model
2. **Random Forest Regression** – Nonlinear machine learning model

Model performance was evaluated using:

- An 80/20 training and testing split
- Five-fold spatial cross-validation using 5 km spatial blocks
- R², RMSE, and MAE performance metrics

SHAP was used to interpret the Random Forest predictions and examine the relative contributions of the predictor variables.

## Project Visualizations

### Land Surface Temperature in Riyadh

The map shows the spatial distribution of land surface temperature across the study area using Landsat imagery from August 2026.

![Riyadh Land Surface Temperature Map](outputs/Riyadh_LST_Map.png)

### Machine Learning Model Performance

The following figure compares Linear Regression and Random Forest performance on the test dataset.

![Model Performance Comparison](outputs/Model_Performance.png)

### SHAP Feature Importance

SHAP analysis identifies the relative importance of the three predictor variables in the Random Forest model.

![SHAP Feature Importance](outputs/SHAP_Feature_Importance.png)

## Key Results

| Metric | Linear Regression | Random Forest |
|---|---:|---:|
| Test R² | 0.262 | 0.344 |
| Test RMSE | 1.567°C | 1.477°C |
| Spatial CV Mean R² | 0.122 | 0.185 |
| Spatial CV Mean RMSE | 1.600°C | 1.539°C |

Random Forest achieved better predictive performance than Linear Regression on both the random test split and spatial cross-validation.

However, spatial cross-validation showed lower performance than the random test split, indicating limitations in generalizing to different geographic areas.

### Main Findings

- **NDVI** was the most influential predictor in the Random Forest SHAP analysis.
- **Building coverage percentage** was the second most influential predictor, followed by building count.
- Higher vegetation levels were generally associated with lower land surface temperatures.
- Building characteristics showed more complex relationships with predicted temperature.
- The models explained only part of the observed temperature variation.

These findings represent statistical associations rather than causal relationships.

## Urban Planning Implications

The results suggest that areas with high surface temperatures and limited vegetation may be useful starting points for further investigation of urban cooling priorities.

The analysis also highlights the importance of considering building characteristics alongside vegetation when examining urban heat patterns.

Population estimates were included for spatial context but were not used as predictors in the machine learning models.

The findings should be interpreted as exploratory evidence rather than direct recommendations for specific greening interventions.

Additional environmental variables, satellite observations across different dates, and field validation would be needed to strengthen the analysis.

## Repository Contents

```text
MUSA-6950-Riyadh-Urban-Heat-AI/
│
├── Riyadh_Urban_Heat_AI.ipynb
│
├── Mapping Urban Heat in Riyadh Using Machine Learning.pdf
│
├── data/
│   └── processed/
│       ├── Riyadh_LST_August_2026_Celsius.tif
│       ├── Riyadh_NDVI_August_2026.tif
│       ├── Riyadh_ML_Grid_500m.csv
│       └── Riyadh_ML_Grid_500m.gpkg
│
├── outputs/
│   ├── Riyadh_LST_Map.png
│   ├── Model_Performance.png
│   └── SHAP_Feature_Importance.png
│
└── README.md
```

Large raw datasets are excluded from this repository because of file size limitations. The processed datasets and analysis notebook are provided.

## Tools and Libraries

- Python
- GeoPandas
- Rasterio
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- SHAP
- Jupyter Notebook

## Data Sources

- **U.S. Geological Survey (USGS)** – Landsat Collection 2
- **European Commission Joint Research Centre** – GHS-UCDB
- **Microsoft** – Building Footprints
- **WorldPop** – Population estimates

## Limitations

This study has several limitations:

- Satellite observations represent two dates in August 2026.
- The models use only three predictor variables.
- The 500-meter grid may not capture smaller-scale temperature variations.
- Spatial cross-validation indicates limited geographic generalization.
- The results do not establish causal relationships.

Future research could include additional environmental predictors, observations across multiple seasons, and field validation.

## Academic Context

Final project for **MUSA 6950 – AI for Urban Sustainability**, University of Pennsylvania, Fall 2026.
