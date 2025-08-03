# Analysis of University Course Employment and Salary Outcomes

## Problem Statement
How does employment rate of university course affect a graduate's salary?

**Class:** DAAA/FT/1B/03  
**Authors:** Kaung Myat San, Swam Htet Aung, Siow Jun Kiat Sean

---

## Project Overview

This project analyzes the relationship between university course employment rates and graduate salaries in Singapore from 2013-2023. We examine employment outcomes across six major universities and various degree programs to understand how university choice and field of study impact career prospects.

## Dataset Description

### Primary Datasets
- **graduate** - Graduate employment survey data (employment rates, salaries by year and university)
- **resident_employment_rate_age** - Employment rates of Singapore residents by age groups
- **salary_2023_(universities)** - 2023 salary and employment data for each university
- **A8** - Residents labour force by highest qualification
- **G3** - Employed residents by highest qualification
- **total_graduates_[university]** - Total graduates by year for each university

### Universities Analyzed
- National University of Singapore (NUS)
- Nanyang Technological University (NTU)
- Singapore Management University (SMU)
- Singapore University of Technology and Design (SUTD)
- Singapore University of Social Sciences (SUSS)
- Singapore Institute of Technology (SIT)

## Key Findings

### Employment Rate Trends
- **COVID-19 Impact**: Significant employment rate decline in 2020 across all universities
- **Recovery**: Most universities recovered by 2022, except SUTD which showed continued decline
- **Stability**: Pre-pandemic employment rates maintained between 80-90%
- **University Performance**: SMU demonstrates highest employment rates and median salaries

### Salary Analysis
- **Upward Trend**: Graduate salaries show consistent growth from 2013-2023
- **Degree Impact**: Significant salary variations across different fields of study
- **University Premium**: Notable salary differences between universities (~$666 variation)

### Distribution Insights
- **Market Share**: NUS and NTU together account for over 50% of employed graduates
- **Employment Advantage**: University graduates maintain higher employment rates compared to general population

## Visualizations

### 1. Box Plot - Salary Trends by Year
Shows upward salary trends and increasing salary spread over time.

### 2. Bar Graph - University Employment Rates and Median Salaries (2023)
Compares employment outcomes across universities with dual-axis visualization.

### 3. Line Graph - Employment Rate Trends (2013-2023)
Tracks employment rates for universities vs. general population over time.

### 4. Pie Chart - Graduate Distribution by University (2022)
Illustrates market share of employed graduates by institution.

### 5. Bar Graph - Salary by Degree Field (2022)
Demonstrates salary variations across different fields of study.

## Statistical Analysis

### OLS Regression Model
**Formula:** `gross_monthly_median ~ year + employment_rate_ft_perm + C(university) + C(simplify_degree)`

**Model Performance:**
- **R-squared:** 0.703 (70.3% variance explained)
- **Adjusted R-squared:** 0.688
- **F-statistic:** 47.60 (highly significant)

**Key Coefficients:**
- **Year:** 120.4 (positive trend over time)
- **Employment Rate:** 11.0 (positive relationship)
- **University/Degree:** Varying positive/negative impacts

**Model Limitations:**
- Heteroscedasticity in residuals
- Under-prediction at higher salary ranges
- Some non-normality in residual distribution

## Technical Implementation

### Dependencies
```python
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
import numpy as np
import statsmodels.api as sm
import statsmodels.formula.api as smf
import scipy.stats as stats
from scipy.stats import shapiro
import matplotlib.colors as mcolors
from matplotlib import cm