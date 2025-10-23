# Degrees of Density: How Population Shapes Women’s Education Worldwide

**Tools**: R, tidyverse, ggplot2, gganimate, broom, kableExtra, patchwork

**Data Sources**: Gapminder, United Nations Population Division, Institute for Health Metrics and Evaluation

## Project Overview

This project explores how **population density** relates to **mean years of education among women aged 15–44** across countries from 1970–2009. Using R, we performed **data wrangling, visualization, and linear regression modeling** to evaluate whether higher population density corresponds to improved educational attainment.

Our analysis found a **weak but positive relationship** between the log of population density and mean years of schooling, suggesting that while urbanization may correlate with educational opportunity, additional social and economic factors likely play a stronger role.

## Objectives

**1. Combine and clean global datasets** from Gapminder on population density and women’s education.

**2. Visualize global education trends** and the relationship with population density over time.

**3. Model and evaluate** the relationship using **simple linear regression**.

**4. Simulate predictions** to assess model fit and variability.

**5. Interpret results** in the context of global development and policy implications.

## Data Preparation

* Imported two datasets:

 * **Population Density per km² (1950–2100)**

 * **Mean Years in School for Women (15–44) (1970–2009)**

* Cleaned missing data (NA values) and standardized year and country variables.

* Used an **inner join** to merge the datasets on shared country and year values.

* Transformed Population Density using a **log base 2 transformation** to reduce skew and improve model fit.

```R
combined_data <- in_school_clean |>
  inner_join(pop_density_clean, by = c("country", "Years")) |>
  mutate(Population.Density = as.numeric(Population.Density),
         Log_Pop_Density = log2(Population.Density))
```

## Analysis & Modeling

### Exploratory Visualization

Animated scatter plots (using gganimate) revealed a **nonlinear trend** where education generally increased with population density—until reaching a plateau. This suggested diminishing returns from density alone.

<!-- placeholder for plot or gif -->

### Linear Regression

We fit a simple linear regression model using **population density (log₂-transformed)** as the predictor and **mean years in school** as the response variable.

### Model equation:

$$
\hat{Y} = 7.73 + 0.184 \times \log_2(\text{Population Density})
$$


### Interpretation:

When population density doubles, mean years in school increase by approximately **0.18 years** on average.

Model fit: **R² = 0.054**, indicating low explanatory power.

## Model Evaluation

<div align="center">   
  
| Metric | Value| Interpretation| 
|---------|---------|--------|
| Variance (Response)|13.83|High spread in educational outcomes across countries|
| Variance (Fitted)| 0.75  |Low variability captured by model|
| Variance (Residuals)| 13.08  |Large unexplained variation|
| R²| 5.4%   |Weak model fit|

</div>

### Takeaway:
While population density explains a small portion of variance, the findings highlight the **importance of incorporating economic, cultural, and policy variables** for a more complete understanding of educational inequality.

## Simulation Analysis

To assess model robustness, we:

* Generated **1,000 simulated datasets** using model predictions and random error terms.
* Compared the simulated R² values to observed values.

Results showed **most simulated R² values near zero**, confirming that the linear model lacks strong predictive capability. However, this simulation process demonstrated **critical statistical evaluation and model validation skills**.

## Key Insights
**Urbanization ≠ Education Access**: While denser populations may improve access to schools, infrastructure and socioeconomic conditions play larger roles.
**Statistical Takeaway**: Log transformation improved linearity, but other factors likely drive variation.
**Analytical Growth**: The project demonstrates full-cycle data analysis — from acquisition and cleaning to visualization, modeling, and simulation-based validation.

## Future Improvements

Incorporate economic indicators (GDP, literacy rates, access to schools).

Test multivariate or nonlinear models (e.g., multiple regression, random effects).

Explore regional clustering or time-series models to capture contextual effects.
