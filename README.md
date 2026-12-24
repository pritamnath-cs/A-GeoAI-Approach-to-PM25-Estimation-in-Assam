# GeoAI-Based PM₂.₅ Estimation in Assam

**A GeoAI Approach to PM₂.₅ Estimation in Assam: Machine Learning with Ground, Satellite and Meteorological Data**

## Overview

Air pollution is a major environmental concern, and ground-based monitoring stations are not available in every location. This project explores a GeoAI-based machine learning approach to estimate ground-level PM₂.₅ concentrations by integrating multiple environmental data sources.

The study combines ground-based air quality observations, satellite-derived information, meteorological variables and geographical features to investigate the factors influencing PM₂.₅ concentrations across selected cities in Assam, India.

The primary focus is on developing machine learning models for PM₂.₅ estimation in areas where ground monitoring observations are limited.

## Key Objectives

- Integrate ground-based, satellite and meteorological datasets.
- Analyse spatial and temporal variations in PM₂.₅ concentrations.
- Investigate relationships between PM₂.₅ and environmental factors.
- Develop machine learning models for PM₂.₅ estimation.
- Evaluate model performance and generalisation across different cities.
- Explore an interactive map-based visualisation of historical PM₂.₅ estimates.

## Study Area

The study focuses on four cities in Assam, India:

- Guwahati
- Silchar
- Nagaon
- Nalbari

**Study Period:** January – December 2023

## Data Sources

| Dataset | Source | Description |
|---|---|---|
| Air Quality | CPCB | Ground-level pollutant observations |
| AOD | MODIS | Aerosol Optical Depth |
| NDVI | Sentinel-2 | Normalised Difference Vegetation Index |
| Meteorological Data | Google Earth Engine | Temperature, humidity, rainfall and wind |
| Land Cover | Sentinel-2 | Land-cover characteristics |
| Elevation | Google Earth Engine | Elevation information |

## Exploratory Data Analysis

Exploratory Data Analysis (EDA) is performed to understand PM₂.₅ patterns, data availability and relationships with environmental variables.

Key analyses include:

- PM₂.₅ observation availability and distribution.
- Relationship between AOD and PM₂.₅.
- Temperature and humidity relationships with PM₂.₅.
- Monthly variation in PM₂.₅ concentrations.
- Correlation analysis of environmental variables.

## Machine Learning Approach

The project implements and evaluates the following regression algorithms:

### 1. Random Forest Regression

- An ensemble learning algorithm based on bagging.
- Combines predictions from multiple decision trees.
- Can capture nonlinear relationships between environmental variables and PM₂.₅.

### 2. XGBoost Regression

- A gradient boosting-based ensemble algorithm.
- Builds decision trees sequentially to minimise prediction errors.
- Suitable for modelling complex relationships in structured datasets.

Both models are explored to investigate their suitability for PM₂.₅ estimation.

## Model Evaluation

Model performance is assessed using the following evaluation metrics:

- **Mean Absolute Error (MAE)**
- **Root Mean Squared Error (RMSE)**
- **Coefficient of Determination (R²)**

Cross-city validation is also planned to investigate how well the models generalise to cities excluded from training.

## Technology Stack

| Category | Tools |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Data Visualisation | Matplotlib, Seaborn |
| Geospatial Processing | Google Earth Engine |
| Development Environment | Google Colab |

## Repository Structure

A-GeoAI-Approach-to-PM25-Estimation-in-Assam/
│
├── README.md
│
└── results/
    └── results/
        ├── Availability_of_pm2.5.png
        ├── aod_vs_pm2.5.png
        ├── correlation_heatmap1.png
        ├── monthly_variation.png
        ├── pm2.5_four_city.png
        └── temperature_vs_pm2.5.png

## Project Workflow

1. Data collection from multiple sources.
2. Data cleaning and integration.
3. Exploratory Data Analysis.
4. Missing-value handling and feature engineering.
5. Machine learning model development.
6. Model evaluation and comparison.
7. Cross-city generalisation assessment.
8. Interactive geographical visualisation.

## Current Progress

- [x] Data collection and integration.
- [x] Initial data preparation.
- [x] Exploratory Data Analysis.
- [x] Feature engineering and preprocessing.
- [x] Random Forest implementation and experimentation.
- [x] Random Forest model improvement and tuning.
- [x] XGBoost implementation and experimentation.
- [x] Initial model evaluation.
- [x] Final model comparison and cross-city validation.


## Future Improvements

- Extend the dataset to additional years.
- Include more cities and monitoring locations.
- Experiment with additional machine learning approaches.
- Investigate methods to improve model generalisation.
- Develop an interactive map-based interface for historical PM₂.₅ estimation.

## Project Results

### Exploratory Data Analysis

![PM2.5 Availability](results/results/Availability_of_pm2.5.png)

![AOD vs PM2.5](results/results/aod_vs_pm25.png)

![Monthly PM2.5 Variation](results/results/monthly_variation.png)

![Correlation Heatmap](results/results/correlation_heatmap1.png)

![PM2.5 Across Four Cities](results/results/pm2.5_four_city.png)

![Temperature vs PM2.5](results/results/temperature_vs_pm2.5.png)

### Model Comparison

![Model Comparison](results/results/model_comparison_table.png)

### Conclusion

This project demonstrates the application of machine learning and geospatial data integration for PM₂.₅ estimation in selected cities of Assam. It combines ground-based air quality observations with satellite-derived and meteorological variables to investigate the potential of estimating PM₂.₅ concentrations in areas with limited monitoring coverage. It also shows the different model comparison and there performance. 

## Author

**Pritam Nath**



---

**Note:** This project currently uses environmental data from 2023 and focuses on historical PM₂.₅ estimation rather than real-time air quality prediction.

