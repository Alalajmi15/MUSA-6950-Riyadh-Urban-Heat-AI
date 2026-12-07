# Mapping Urban Heat in Riyadh Using Machine Learning

## Overview

This project investigates land surface temperature (LST) in
Riyadh using satellite imagery, building characteristics,
and machine learning.

Course: MUSA 6950 – AI for Urban Sustainability
University of Pennsylvania, 2026.

## Study Data

- Study area: Riyadh, Saudi Arabia
- Spatial resolution: 500 m grid
- Observations: 4,700 grid cells
- Satellite imagery: Landsat 8 and Landsat 9, August 2026
- Building footprint characteristics
- Land surface temperature (LST)

## Model Predictors

1. NDVI
2. NDWI
3. NDBI
4. Building count
5. Building coverage percentage

## Methods

- Landsat surface reflectance processing
- Quality masking and raster alignment
- Zonal statistics
- Random Forest regression
- GridSearchCV for the original Random Forest feature set
- XGBoost regression
- Five-fold spatial GroupKFold cross-validation
- Partial Dependence Plots

## Model Performance

| Model | Test R² | Test RMSE (°C) | Spatial CV R² |
|---|---:|---:|---:|
| Original RF | 0.3440 | 1.4770 | — |
| Tuned RF | 0.3597 | 1.4591 | 0.3126 |
| RF + NDWI | 0.4504 | 1.3519 | 0.3968 |
| RF + NDWI + NDBI | 0.5033 | 1.2852 | 0.4112 |
| XGBoost | 0.4987 | 1.2911 | 0.4214 |

Spatial CV results were calculated on the training set
using 5 × 5 km spatial groups.

## Main Findings

- NDWI and NDBI improved model prediction accuracy.
- Random Forest performed slightly better on the test set.
- XGBoost performed slightly better in spatial validation.
- PDP analysis showed a negative relationship between NDVI
  and predicted LST, and a positive relationship for NDBI.

## Project Structure

- `data/raw/` – Source datasets
- `data/processed/` – Processed geospatial datasets
- `Riyadh_AI_Feedback_Improvements.ipynb` – Model improvements
- `outputs/final_documentation/` – Generated report and figures

## Limitations

NDBI is not a direct impervious-surface measurement.
Building height, Sky View Factor, and independent land-cover
classification were not included. PDP results are not causal.
XGBoost was not grid-search tuned.

## Website

[Insert deployed project website URL]

## Reproducibility

Use the `riyadh_ai` Conda environment and run the notebooks
in their documented order. Source Landsat imagery and
processed spatial datasets are required to reproduce
the full workflow.
