# Mapping Urban Heat in Riyadh Using Machine Learning

**MUSA 6950 – AI for Urban Sustainability**  
University of Pennsylvania | Weitzman School of Design  
**Alhaylam Fahad Alajmi | Fall 2026**

## Project Overview

This project examines how vegetation and building characteristics are associated with land surface temperature (LST) in Riyadh, Saudi Arabia. It uses satellite imagery, spatial data, and machine learning to identify patterns in urban heat and explore their implications for urban planning.

## Study Area and Data

The study covers approximately 1,103 km² of Riyadh and uses a 500-meter spatial grid.

Data sources include:
- Landsat 8 and 9 Collection 2 Level-2 imagery (August 25–26, 2026)
- Global Human Settlement Urban Centre Database (GHS-UCDB)
- Microsoft Building Footprints
- WorldPop population estimates (used for spatial context, not as a model predictor)

The final analysis includes **4,700 grid cells**.

## Methodology

Land surface temperature and NDVI were calculated from Landsat imagery. Building count and building coverage percentage were integrated into the spatial grid.

Two supervised machine learning models were developed:
- Linear Regression (baseline)
- Random Forest Regression

Model performance was evaluated using an 80/20 train-test split and five-fold spatial cross-validation. SHAP was used to interpret the Random Forest predictions.

## Key Results

| Metric | Linear Regression | Random Forest |
|---|---:|---:|
| Test R² | 0.262 | 0.344 |
| Test RMSE | 1.567°C | 1.477°C |
| Spatial CV Mean R² | 0.122 | 0.185 |
| Spatial CV Mean RMSE | 1.600°C | 1.539°C |

NDVI was the most influential predictor in the Random Forest SHAP analysis, followed by building coverage percentage and building count.

Spatial cross-validation showed lower predictive performance than the random test split, indicating limitations in generalizing to different geographic areas.

## Urban Planning Implications

The findings suggest that areas with high surface temperatures and limited vegetation may be useful starting points for further investigation of urban cooling priorities.

These results describe statistical associations rather than causal relationships. Additional environmental variables, satellite observations across different dates, and field validation would be needed before making specific planning interventions.

## Repository Contents

- `Riyadh_Urban_Heat_AI.ipynb` – Complete analysis notebook
- `data/processed/` – Processed spatial datasets
- `Mapping Urban Heat in Riyadh Using Machine Learning.pdf` – Final project report

Large raw datasets are excluded from this repository because of file size limitations.

## Tools

Python, GeoPandas, Rasterio, Pandas, NumPy, Matplotlib, Scikit-learn, and SHAP.

## Data Sources

- U.S. Geological Survey (USGS) – Landsat Collection 2
- European Commission Joint Research Centre – GHS-UCDB
- Microsoft – Building Footprints
- WorldPop – Population estimates

## Academic Context

Final project for MUSA 6950 – AI for Urban Sustainability, University of Pennsylvania, Fall 2026.
