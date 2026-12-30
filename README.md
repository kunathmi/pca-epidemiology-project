# Comparing Numerical Methods for Public Health Data: PCA and LASSO

## Overview 


This project investigates relationships between county-level health indicators across the United States using data from the Centers for Disease Control and Prevention (CDC) PLACES dataset.

The primary objective is to compare Principal Component Regression (PCR) and Least Absolute Shrinkage and Selection Operator (LASSO) regression to evaluate how two different approaches to handling multiple correlated predictors perform when modeling fair or poor self-rated health.

The analysis uses county-level age-adjusted prevalence estimates for a broad set of health conditions, health behaviors, preventive care measures, and disability indicators.

## Research Question

How do Principal Component Regression and LASSO regression compare in identifying relevant health indicators and predicting county-level fair or poor self-rated health?

Additional questions include:

- How effectively can PCA reduce the dimensionality of correlated health indicators?
- Which original health indicators are selected by LASSO?
- How do the two methods compare in predictive performance?
- How do correlations among health indicators influence the results and interpretability of each method?

## Data 
Source: [CDC PLACES](https://data.cdc.gov/500-Cities-Places/PLACES-County-Data-GIS-Friendly-Format-2025-releas/i46a-9kgh/about_data)

The project uses the 2025 CDC PLACES county-level dataset, which provides model-based estimates of health outcomes and health-related indicators across U.S. counties.
| Attribute | Description |
|---|---|
| Data Source | [CDC PLACES](https://www.cdc.gov/places/) |
| Geographic Level | U.S. counties |
| Primary Dataset Observations | 2,956 |
| Primary Predictors | 28 |
| Secondary Predictors | 35 |
| Target Variable | `GHLTH_AdjPrev` |
| Target Description | Fair or poor self-rated health |
| Measurement | Age-adjusted prevalence (%) |

### Target Variable

GHLTH_AdjPrev represents the age-adjusted prevalence of adults reporting fair or poor general health.

### Predictor Categories

The analysis includes 28 predictors organized into four categories:

| Category | Number of Predictors | Description |
|---|---:|---|
| Chronic Health Conditions | 11 | Prevalence of chronic health conditions |
| Health Behaviors | 4 | Prevalence of selected health-related behaviors |
| Preventive Care and Healthcare Access | 6 | Access to healthcare and use of preventive services |
| Disability and Functional Limitations | 7 | Prevalence of disability and functional limitations |
| **Total** | **28** | **analysis predictors** | 


## Data Preparation

- Selected `GHLTH_AdjPrev` (fair or poor self-reported health) as the response variable and 28 age-adjusted health indicators as predictors.

- Retained CountyFIPS and StateAbbr for geographic analysis.

- Removed observations with missing values in the selected variables, resulting in 2956 county observations.

- Split the data into training (80%) and testing (20%) sets using random_state=42.

- Standardized predictors using training-set statistics for PCA and LASSO modeling.

## Methodology

### 1. Exploratory Data Analysis

Exploratory analysis examines:
- Distributions of the target and predictor variables.
- Descriptive statistics and county-level variability.
- Correlations between health indicators.
- Relationships between individual predictors and the target.
- Geographic patterns in fair or poor self-rated health.

### 2. Principal Component Analysis (PCA)

PCA is used to transform the original standardized predictors into a smaller set of uncorrelated principal components.

The analysis investigates:
- Eigenvalues and explained variance.
- Cumulative explained variance.
- Principal component loadings.
- Dimensionality reduction and component selection.

### 3. Principal Component Regression (PCR)

The selected principal components are used as predictors in a regression model to estimate fair or poor self-rated health.

This approach evaluates whether dimensionality reduction can retain useful predictive information while reducing multicollinearity among the original predictors.

### 4. LASSO Regression

LASSO regression applies L1 regularization to shrink regression coefficients, potentially reducing some coefficients to zero.

This provides an alternative approach to handling correlated predictors by selecting a subset of the original health indicators.

### 5. Model Comparison

PCR and LASSO are evaluated using consistent training and testing data.

Comparison criteria include:
- Root Mean Squared Error (RMSE).
- Mean Absolute Error (MAE).
- Coefficient of determination (R²).
- Number of components retained by PCR.
- Number of predictors selected by LASSO.
- Interpretability and stability of model results.

Model hyperparameters will be selected using cross-validation to avoid relying on a single arbitrary parameter choice.

## Project Structure
```
pca-lasso-epidemiology/
│
├── data/
│   ├── places_county_data_2025.csv
│   └── processed/
│       ├── places_primary.csv
│       └── places_secondary.csv
│
├── notebooks/
│   ├── 01_data_preparation_and_preprocessing.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_pca_regression.ipynb
│   ├── 04_principal_component_regression.ipynb
│   ├── 05_lasso_regression.ipynb
│   └── 06_model_comparison.ipynb
│
├── outputs/
│
├── environment.yml
├── README.md
├── final_report.pdf
└── .gitignore
```

## Reproducibility

The project uses a Conda environment to manage dependencies.

To recreate the environment:
```
conda env create -f environment.yml
conda activate pca-lasso-epidemiology
```
Launch Jupyter Notebook:
```
jupyter notebook
```

### Accessing and Preparing the Data
Follow this [link](https://data.cdc.gov/500-Cities-Places/PLACES-County-Data-GIS-Friendly-Format-2025-releas/i46a-9kgh/about_data) to export the dataset and download the csv. Save the file as `places_county_data_2025.csv`.  

Create a new folder in this directory titled `data/` and move `places_county_data_2025.csv` into that folder.

Now, you are prepared to run the notebooks in numerical order to reproduce the results.

## Limitations

- County-level estimates do not represent individual-level health outcomes.
- The estimates rely on self-reported survey data, which contain certain biases.
- Shared data sources and estimation methods may contribute to correlations among health indicators.
- The geographic error analysis relies on a single random test split.
- The models identify predictive associations rather than causal relationships.

## Author

Mia Kunath   
M.S. Computational Mathematics, Science, and Engineering  
Michigan State University

