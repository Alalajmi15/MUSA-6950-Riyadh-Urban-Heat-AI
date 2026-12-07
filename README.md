
Loading older messages…
# Mapping Urban Heat in Riyadh Using Machine Learning

## Overview

This project investigates land surface temperature (LST) in
Riyadh using satellite imagery, building characteristics,
and machine learning.

<<<<<<< HEAD
Course: MUSA 6950 – AI for Urban Sustainability
University of Pennsylvania, 2026.
=======
This project examines how vegetation and building characteristics are associated with land surface temperature (LST) in Riyadh, Saudi Arabia.

It uses satellite imagery, spatial data, and machine learning to identify patterns in urban heat and explore their implications for urban planning.
>>>>>>> 88b1ceecf0ebbcb2a2396367463624e5319e827e

## Study Data

<<<<<<< HEAD
- Study area: Riyadh, Saudi Arabia
- Spatial resolution: 500 m grid
- Observations: 4,700 grid cells
- Satellite imagery: Landsat 8 and Landsat 9, August 2026
- Building footprint characteristics
- Land surface temperature (LST)

## Model Predictors
=======
The study covers approximately **1,103 km²** of Riyadh and uses a **500-meter spatial grid**.

Data sources include:

- **Landsat 8 and 9 Collection 2 Level-2 imagery** (August 25–26, 2026)
- **Global Human Settlement Urban Centre Database (GHS-UCDB)**
- **Microsoft Building Footprints**
- **WorldPop population estimates** (used for spatial context, not as a model predictor)
>>>>>>> 88b1ceecf0ebbcb2a2396367463624e5319e827e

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

<<<<<<< HEAD
## Model Performance

| Model | Test R² | Test RMSE (°C) | Spatial CV R² |
|---|---:|---:|---:|
| Original RF | 0.3440 | 1.4770 | — |
| Tuned RF | 0.3597 | 1.4591 | 0.3126 |
| RF + NDWI | 0.4504 | 1.3519 | 0.3968 |
| RF + NDWI + NDBI | 0.5033 | 1.2852 | 0.4112 |
| XGBoost | 0.4987 | 1.2911 | 0.4214 |
=======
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
>>>>>>> 88b1ceecf0ebbcb2a2396367463624e5319e827e

Spatial CV results were calculated on the training set
using 5 × 5 km spatial groups.

## Main Findings

<<<<<<< HEAD
- NDWI and NDBI improved model prediction accuracy.
- Random Forest performed slightly better on the test set.
- XGBoost performed slightly better in spatial validation.
- PDP analysis showed a negative relationship between NDVI
  and predicted LST, and a positive relationship for NDBI.

## Project Structure
=======
Random Forest achieved better predictive performance than Linear Regression on both the random test split and spatial cross-validation.

However, spatial cross-validation showed lower performance than the random test split, indicating limitations in generalizing to different geographic areas.

### Main Findings

- **NDVI** was the most influential predictor in the Random Forest SHAP analysis.
- **Building coverage percentage** was the second most influential predictor, followed by building count.
- Higher vegetation levels were generally associated with lower land surface temperatures.
- Building characteristics showed more complex relationships with predicted temperature.
- The models explained only part of the observed temperature variation.

These findings represent statistical associations rather than causal relationships.
>>>>>>> 88b1ceecf0ebbcb2a2396367463624e5319e827e

- `data/raw/` – Source datasets
- `data/processed/` – Processed geospatial datasets
- `Riyadh_AI_Feedback_Improvements.ipynb` – Model improvements
- `outputs/final_documentation/` – Generated report and figures

<<<<<<< HEAD
## Limitations

NDBI is not a direct impervious-surface measurement.
Building height, Sky View Factor, and independent land-cover
classification were not included. PDP results are not causal.
XGBoost was not grid-search tuned.
=======
The results suggest that areas with high surface temperatures and limited vegetation may be useful starting points for further investigation of urban cooling priorities.

The analysis also highlights the importance of considering building characteristics alongside vegetation when examining urban heat patterns.

Population estimates were included for spatial context but were not used as predictors in the machine learning models.

The findings should be interpreted as exploratory evidence rather than direct recommendations for specific greening interventions.

Additional environmental variables, satellite observations across different dates, and field validation would be needed to strengthen the analysis.
>>>>>>> 88b1ceecf0ebbcb2a2396367463624e5319e827e

## Website

<<<<<<< HEAD
[Insert deployed project website URL]

## Reproducibility

Use the `riyadh_ai` Conda environment and run the notebooks
in their documented order. Source Landsat imagery and
processed spatial datasets are required to reproduce
the full workflow.
=======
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
>>>>>>> 88b1ceecf0ebbcb2a2396367463624e5319e827e\

…
هذا ملف README.md وفيه 6 تعارضات Merge. الحل أن نستبدل محتواه بنسخة موحدة تجمع المشروع الأصلي والتحسينات الجديدة، بدون علامات التعارض.

استخدم النص الموحد الذي أعطيتك إياه في الرد السابق، وليس النص الذي أرسلته الآن؛ لأنه ما زال يحتوي على:

<<<<<<< HEAD

=======

>>>>>>>

الآن في Notepad:

افتح README.md الأساسي الموجود بجانب مجلد website.

اضغط Ctrl + A.

الصق النص الموحد من ردي السابق، بدءًا من # Mapping Urban Heat in Riyadh Using Machine Learning وحتى قسم Academic Context.

احفظ باستخدام Ctrl + S.

لا تعدّل README_backup_20261206_202107.md.

بعد الحفظ، ارجع إلى GitHub Desktop. إذا ظل Continue Merge غير متاح، لا تضغط أي شيء آخر؛ أرسل لي صورة النافذة ونحلها من هناك.

لا هات انت الكلام كامل بمسح وبلصق
امسح محتوى README.md كاملًا باستخدام Ctrl + A، ثم انسخ النص التالي والصقه مكانه واحفظ بـ Ctrl + S.

هذا النص يجمع المشروع الأصلي والتحسينات الجديدة، ويزيل تعارضات Git الستة.


# Mapping Urban Heat in Riyadh Using Machine Learning

## Overview

This project investigates land surface temperature (LST) in Riyadh, Saudi Arabia, using satellite imagery, building characteristics, and machine learning.

The goal is to understand how vegetation and urban development are associated with surface temperature and to explore how spatial analysis can support urban cooling and greening priorities.

**Course:** MUSA 6950 – AI for Urban Sustainability  
**University:** University of Pennsylvania  
**Year:** Fall 2026  
**Student:** Alhaylam Alajmi

## Study Area and Data

The study covers approximately 1,103 km² of Riyadh, Saudi Arabia.

The analysis uses a 500-meter spatial grid containing 4,700 observations.

### Data Sources

- Landsat 8 and Landsat 9 Collection 2 Level-2 imagery (August 2026)
- Global Human Settlement Urban Centre Database (GHS-UCDB)
- Microsoft Building Footprints
- WorldPop population estimates

WorldPop population estimates were used for spatial context and were not included as predictors in the machine learning models.

## Model Predictors

The original machine learning analysis used three predictors:

1. Mean NDVI
2. Building count
3. Building coverage percentage

The improved analysis added two satellite-derived indices:

4. Mean NDWI
5. Mean NDBI

NDVI represents vegetation characteristics, NDWI provides additional spectral information, and NDBI is used as a proxy for built-up surface characteristics.

NDBI is not a direct measurement of impervious surface coverage.

## Methodology

### 1. Satellite Data Processing

Landsat imagery was processed to derive land surface temperature and spectral indices.

The workflow included:

- Surface reflectance processing
- Quality masking
- Raster alignment
- NDVI, NDWI, and NDBI calculations
- Zonal statistics using the 500-meter grid

### 2. Original Machine Learning Analysis

The original project compared:

- Linear Regression as a baseline model
- Random Forest Regression as a nonlinear model

The original analysis also used SHAP to examine the relative contributions of vegetation and building characteristics to Random Forest predictions.

### 3. Model Improvements

The improved analysis included:

- Random Forest hyperparameter tuning using GridSearchCV
- Adding NDWI as an additional predictor
- Adding NDBI as an additional predictor
- Comparing Random Forest with XGBoost
- Partial Dependence Plots (PDP)

The tuned Random Forest used:

- n_estimators = 300
- max_depth = 8
- min_samples_leaf = 3

XGBoost was included as an additional model but was not grid-search tuned.

### 4. Model Evaluation

The analysis used:

- An 80/20 training and testing split
- Five-fold spatial GroupKFold cross-validation
- Spatial blocks of approximately 5 × 5 km
- R², RMSE, and MAE evaluation metrics

Spatial cross-validation was conducted using the training dataset to evaluate model generalization across geographic areas.

## Model Performance

### Held-out Test Results

| Model | Test R² | Test RMSE (°C) | Test MAE (°C) |
|---|---:|---:|---:|
| Original Random Forest | 0.3440 | 1.4770 | 1.0680 |
| Tuned Random Forest | 0.3597 | 1.4591 | 1.0607 |
| Random Forest + NDWI | 0.4504 | 1.3519 | 0.9925 |
| Random Forest + NDWI + NDBI | 0.5033 | 1.2852 | 0.9280 |
| XGBoost | 0.4987 | 1.2911 | 0.9338 |

### Spatial Cross-Validation Results

| Model | Mean R² | Mean RMSE (°C) | Mean MAE (°C) |
|---|---:|---:|---:|
| Tuned Random Forest | 0.3126 | 1.4867 | 1.1203 |
| Random Forest + NDWI | 0.3968 | 1.3916 | 1.0555 |
| Random Forest + NDWI + NDBI | 0.4112 | 1.3665 | 0.9925 |
| XGBoost | 0.4214 | 1.3561 | 0.9885 |

## Main Findings

### 1. Improved Model Performance

Adding NDWI and NDBI improved Random Forest predictive performance.

The final Random Forest model achieved:

- Test R²: 0.5033
- Test RMSE: 1.2852°C
- Test MAE: 0.9280°C

### 2. Random Forest and XGBoost Comparison

Random Forest performed slightly better on the held-out test dataset.

XGBoost performed slightly better during spatial cross-validation.

The performance differences between the final two models were relatively small.

### 3. Model Interpretation

Partial Dependence Plots indicated:

- Higher NDVI was generally associated with lower predicted LST.
- Higher NDBI was generally associated with higher predicted LST.
- NDWI showed a nonlinear relationship with predicted LST.
- Building count and building coverage showed weaker or more complex relationships.

These findings represent model associations rather than causal relationships.

## Project Visualizations

### Land Surface Temperature in Riyadh

The original analysis includes a map showing the spatial distribution of land surface temperature across Riyadh.

![Riyadh Land Surface Temperature Map](outputs/Riyadh_LST_Map.png)

### Original Model Performance

The original project compared Linear Regression and Random Forest.

![Original Model Performance](outputs/Model_Performance.png)

### SHAP Feature Importance

SHAP was used in the original analysis to interpret the three-predictor Random Forest model.

![SHAP Feature Importance](outputs/SHAP_Feature_Importance.png)

### Partial Dependence Plots

The improved analysis uses PDP to examine the relationships between the five predictors and Random Forest predictions.

Additional figures and maps are included in the project website when available.

## Urban Planning Implications

The results suggest that areas with high surface temperatures and limited vegetation may be useful starting points for investigating urban cooling priorities.

The analysis also shows that vegetation and built-up surface characteristics should be considered together when examining urban heat patterns.

These findings are exploratory and do not directly establish where specific greening interventions should be implemented.

## Project Structure

The repository includes the original analysis, model improvements, processed datasets, figures, and project website.

Key files and directories include:

- `Riyadh_Urban_Heat_AI.ipynb` – Original project analysis
- `Riyadh_AI_Feedback_Improvements.ipynb` – Model improvements
- `data/raw/` – Source datasets
- `data/processed/` – Processed datasets
- `outputs/` – Maps and figures
- `outputs/final_documentation/` – Final documentation
- `website/` – Project website
- `README.md` – Project documentation

Large raw datasets may be excluded from the repository because of file size limitations.

## Project Website

The website is developed using HTML and CSS.

Website source files are located in:

`website/index.html`

The public website URL will be added after GitHub Pages deployment.

## Tools and Libraries

- Python
- Jupyter Notebook
- GeoPandas
- Rasterio
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- SHAP

## Data Sources

- U.S. Geological Survey (USGS) – Landsat Collection 2
- European Commission Joint Research Centre – GHS-UCDB
- Microsoft – Building Footprints
- WorldPop – Population estimates

## Limitations

This study has several limitations:

- The satellite observations represent a limited period in August 2026.
- The 500-meter grid may not capture smaller-scale temperature variations.
- Building height and Sky View Factor were not included.
- Independent land-cover classification was not included in the improved models.
- NDBI is a spectral proxy rather than a direct impervious-surface measurement.
- XGBoost was not grid-search tuned.
- Spatial cross-validation showed limitations in geographic generalization.
- The results do not establish causal relationships.

Future research could incorporate additional environmental predictors, building height information, multiple seasons, and field validation.

## Reproducibility

The project uses the `riyadh_ai` Conda environment.

The original analysis and improvement notebooks should be executed in their documented order.

Source Landsat imagery and processed spatial datasets are required to reproduce the full workflow.

## Academic Context

Final project for **MUSA 6950 – AI for Urban Sustainability**, University of Pennsylvania, Fall 2026.
بعد الحفظ: ارجع إلى GitHub Desktop وشف هل زر Continue Merge صار متاحًا. إذا ما صار متاحًا، علمني قبل ما تضغط أي شيء آخر.





0.15