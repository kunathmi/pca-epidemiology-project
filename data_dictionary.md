# Data Dictionary
## CDC PLACES County-Level Health Data

### Dataset Information

| Field | Description |
|---|---|
| Dataset | CDC PLACES |
| Data Year | 2025 |
| Geographic Level | County |
| Geographic Coverage | United States |
| Observation Unit | County |
| Number of Observations | 2,956 (primary analysis dataset) |
| Number of Predictors | 28 |
| Outcome Variable | `GHLTH_AdjPrev` |
| Measurement | Age-adjusted prevalence (%) |
| Data Source | CDC PLACES — [Add source URL] |

---

### 1. Identifier Variables

| Variable | Description | Data Type | Notes |
|---|---|---|---|
| `CountyFIPS` | County FIPS code | Integer | County Federal Information Processing Standards code |
| `StateAbbr` | State abbreviation | String | Two-letter state abbreviation |
| `Geolocation` | Geographic point associated with the county, stored in WKT format | String | Coordinates are stored as longitude and latitude; excluded from PCA and LASSO |

### 2. Outcome Variable

| Variable | Description | Data Type | Measurement | Role |
|---|---|---|---|---|
| `GHLTH_AdjPrev` | Model-based estimate for age-adjusted prevalence of fair or poor health among adults, 2023 | Float | Age-adjusted prevalence (%) | Target |

### 3. Predictor Variables

#### Chronic Health Conditions

| Variable | Description | Data Type | Measurement |
|---|---|---|---|
| `ARTHRITIS_AdjPrev` | Model-based estimate for age-adjusted prevalence of arthritis among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `BPHIGH_AdjPrev` | Model-based estimate for age-adjusted prevalence of high blood pressure among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `HIGHCHOL_AdjPrev` | Model-based estimate for age-adjusted prevalence of high cholesterol among adults who have ever been screened, 2023 | Float | Age-adjusted prevalence (%) |
| `CANCER_AdjPrev` | Model-based estimate for age-adjusted prevalence of cancer (non-skin) or melanoma among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `CASTHMA_AdjPrev` | Model-based estimate for age-adjusted prevalence of current asthma among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `CHD_AdjPrev` | Model-based estimate for age-adjusted prevalence of coronary heart disease among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `COPD_AdjPrev` | Model-based estimate for age-adjusted prevalence of chronic obstructive pulmonary disease among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `DEPRESSION_AdjPrev` | Model-based estimate for age-adjusted prevalence of depression among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `DIABETES_AdjPrev` | Model-based estimate for age-adjusted prevalence of diagnosed diabetes among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `OBESITY_AdjPrev` | Model-based estimate for age-adjusted prevalence of obesity among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `STROKE_AdjPrev` | Model-based estimate for age-adjusted prevalence of stroke among adults, 2023 | Float | Age-adjusted prevalence (%) |

#### Health Behaviors

| Variable | Description | Data Type | Measurement |
|---|---|---|---|
| `BINGE_AdjPrev` | Model-based estimate for age-adjusted prevalence of binge drinking among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `CSMOKING_AdjPrev` | Model-based estimate for age-adjusted prevalence of current cigarette smoking among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `LPA_AdjPrev` | Model-based estimate for age-adjusted prevalence of no leisure-time physical activity among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `SLEEP_AdjPrev` | Model-based estimate for age-adjusted prevalence of short sleep duration among adults, 2022 | Float | Age-adjusted prevalence (%) |

#### Preventive Care and Healthcare Access

| Variable | Description | Data Type | Measurement |
|---|---|---|---|
| `ACCESS2_AdjPrev` | Model-based estimate for age-adjusted prevalence of lack of health insurance among adults aged 18-64 years, 2023 | Float | Age-adjusted prevalence (%) |
| `CHECKUP_AdjPrev` | Model-based estimate for age-adjusted prevalence of routine checkup within the past year among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `CHOLSCREEN_AdjPrev` | Model-based estimate for age-adjusted prevalence of cholesterol screening within the past 5 years among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `COLON_SCREEN_AdjPrev` | Model-based estimate for age-adjusted prevalence of colorectal cancer screening among adults aged 45–75 years, 2022 | Float | Age-adjusted prevalence (%) |
| `DENTAL_AdjPrev` | Model-based estimate for age-adjusted prevalence of visited dentist or dental clinic in the past year among adults, 2022 | Float | Age-adjusted prevalence (%) |
| `MAMMOUSE_AdjPrev` | Model-based estimate for age-adjusted prevalence of mammography use among women aged 50–74 years, 2022 | Float | Age-adjusted prevalence (%) |

#### Disability and Functional Limitations

| Variable | Description | Data Type | Measurement |
|---|---|---|---|
| `HEARING_AdjPrev` | Model-based estimate for age-adjusted prevalence of hearing disability among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `VISION_AdjPrev` | Model-based estimate for age-adjusted prevalence of vision disability among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `COGNITION_AdjPrev` | Model-based estimate for age-adjusted prevalence of cognitive disability among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `MOBILITY_AdjPrev` | Model-based estimate for age-adjusted prevalence of mobility disability among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `SELFCARE_AdjPrev` | Model-based estimate for age-adjusted prevalence of self-care disability among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `INDEPLIVE_AdjPrev` | Model-based estimate for age-adjusted prevalence of independent living disability among adults, 2023 | Float | Age-adjusted prevalence (%) |
| `DISABILITY_AdjPrev` | Model-based estimate for age-adjusted prevalence of any disability among adults, 2023 | Float | Age-adjusted prevalence (%) |

---

### 4. Variable Naming Conventions

| Suffix | Meaning |
|---|---|
| `_AdjPrev` | Age-adjusted prevalence estimate |
| `_CrudePrev` | Crude prevalence estimate |
| `_Adj95CI` | 95% confidence interval for age-adjusted prevalence |
| `_Crude95CI` | 95% confidence interval for crude prevalence |

### 5. Data Preparation Notes

| Item | Description |
|---|---|
| Missing Data | Seven social-needs variables were excluded from the primary analysis due to missingness. |
| Primary Dataset | 2,956 counties and 28 predictors |
| Secondary Dataset | 2,299 counties and 35 predictors |
| Scaling | Predictors will be standardized before PCA and LASSO. |
| Outcome | `GHLTH_AdjPrev` |
| Excluded Columns | Geographic identifiers, population counts, confidence intervals, crude estimates, and variables not selected for the primary analysis. |

