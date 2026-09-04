# SARModel

Spatial Autoregressive (SAR) and Spatial Error Modeling (SEM) Analysis of Technology Adoption Across Nairobi Sub-Counties using R.

---

## Overview

This project performs a complete spatial econometric analysis of technology adoption and related socio-economic indicators across Nairobi sub-counties in Kenya.

The workflow includes:

- Spatial data preparation using shapefiles
- Data cleaning and aggregation
- Thematic mapping
- Spatial autocorrelation analysis
- Ordinary Least Squares (OLS) regression
- Spatial Lag (SAR) modeling
- Spatial Error (SEM) modeling
- Moran’s I diagnostics
- Monte Carlo simulation for residual spatial dependence
- Model comparison using AIC and Log-Likelihood

The analysis concludes that the **Spatial Error Model (SEM)** provides the best fit for the data.

---

## Objectives

The project aims to:

- Analyze spatial patterns of technology adoption
- Investigate socio-economic and institutional factors affecting adoption
- Detect spatial autocorrelation in regional data
- Compare classical and spatial regression approaches
- Identify the best-performing spatial econometric model

---

## Technologies & Libraries Used

### Core Spatial & Data Libraries

| Package | Purpose |
|---|---|
| `sf` | Spatial vector data handling |
| `dplyr` | Data manipulation and aggregation |
| `stringr` | Text cleaning and matching |
| `tibble` | Enhanced data frame handling |

### Visualization

| Package | Purpose |
|---|---|
| `ggplot2` | Static thematic maps and plots |
| `tmap` | Spatial visualization |

### Spatial Econometrics

| Package | Purpose |
|---|---|
| `spdep` | Spatial weights and autocorrelation |
| `spatialreg` | SAR and SEM modeling |

### Diagnostics

| Package | Purpose |
|---|---|
| `car` | Variance Inflation Factor (VIF) |
| `performance` | Model diagnostics |

---

## Project Workflow

### 1. Load Spatial Data

- Reads GADM Kenya Level-2 shapefiles
- Reprojects coordinates to UTM Zone 37S (`EPSG:32737`)
- Filters Nairobi County sub-counties

### 2. Spatial Aggregation

The following sub-counties are merged into a single spatial unit:

- Embakasi
- Dagoretti
- Makadara

This ensures consistency between survey data and spatial boundaries.

### 3. Survey Data Preparation

The CSV dataset is cleaned and transformed by:

- Converting ordinal responses into numeric scales
- Renaming variables for readability
- Standardizing administrative names
- Creating binary and numerical indicators

### 4. Spatial Join

Survey statistics are aggregated by sub-county and merged with the shapefile.

### 5. Mapping

The project generates thematic maps for:

- Adoption levels
- Access
- Openness
- Coping capacity

### 6. Spatial Dependence Analysis

Spatial neighbors and row-standardized spatial weights matrices are created using:

- `poly2nb()`
- `nb2listw()`

### 7. Regression Modeling

Three modeling approaches are compared:

#### OLS Model
Baseline linear regression model.

#### SAR Model
Captures spatial lag dependence.

#### SEM Model
Captures spatial error dependence.

### 8. Model Diagnostics

The project evaluates:

- Moran’s I
- Monte Carlo simulations
- AIC
- Log-Likelihood
- Residual spatial autocorrelation

---

## Key Findings

### OLS Results

- Very high R²
- Residuals still exhibit spatial structure concerns

### SAR Results

- Spatial lag coefficient (`rho`) not statistically significant
- Moderate improvement over OLS

### SEM Results

The SEM model performed best because:

- Lowest AIC
- Highest Log-Likelihood
- Significant spatial error coefficient (`lambda`)
- Residual Moran’s I not significant

### Final Conclusion

The **Spatial Error Model (SEM)** is the most appropriate model for explaining technology adoption across Nairobi sub-counties.

---

## File Structure

```text
SARModel/
│
├── Combined_Data.csv
├── gadm41_KEN_shp.zip
├── SARModel.Rmd
├── README.md
│
├── outputs/
│   ├── maps/
│   ├── model_results/
│   └── diagnostics/
│
└── figures/
```

---

## Installation

Install the required R packages:

```r
install.packages(c(
  "sf",
  "dplyr",
  "ggplot2",
  "spdep",
  "spatialreg",
  "car",
  "tmap",
  "stringr",
  "tibble",
  "performance"
))
```

---

## Running the Project

1. Clone or download the repository
2. Place the following files in the project root:
   - `Combined_Data.csv`
   - `gadm41_KEN_shp.zip`
3. Open the `.Rmd` file in RStudio
4. Knit the document to HTML or PDF

---

## Outputs

The project produces:

- Choropleth maps
- OLS/SAR/SEM model summaries
- Moran’s I tests
- Monte Carlo simulation plots
- Model comparison tables
- AIC and Log-Likelihood visualizations

---

## Spatial Models Used

### Spatial Lag Model (SAR)

```math
Y = \rho WY + X\beta + \epsilon
```

Where:

- `ρ` = spatial lag coefficient
- `W` = spatial weights matrix

### Spatial Error Model (SEM)

```math
Y = X\beta + u
```

```math
u = \lambda Wu + \epsilon
```

Where:

- `λ` = spatial error coefficient

---

## Dataset Description

The dataset contains aggregated indicators related to:

- Technology adoption
- ICT competence
- Training and education
- Digital technology usage
- Financial inclusion
- Innovation openness
- Coping capacity

Data is aggregated at the Nairobi sub-county level.

---

## Future Improvements

Potential enhancements include:

- Geographically Weighted Regression (GWR)
- Bayesian spatial models
- Spatio-temporal analysis
- Interactive web maps
- Cross-county comparison across Kenya

---

## Authors

**Andy Emmanuel Hadulo**

---

## License

This project is intended for academic and research purposes.
