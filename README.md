# Hi there, I'm Phan! 👋

### 👩‍🎓 Data Analyst & Graduate Business Analytics Student at the David Eccles School of Business of the University of Utah

- 💻 I’m currently working for the **State of Utah**
- 🎓 Pursuing my **Master of Science in Business Analytics (MSBA)**
- 💼 Focus on **Data Pipelines, SQL Optimization, Predictive Analytics, Databrick, Pyspark, Python**
- ⚡ Fun fact **I love breaking down messy data into clean, structured stories**
  
### 🛠 My Technical Toolkit

| Rank | Languages |
|-----:|---------------|
|     1|  Python       |
|     2|  SQL          |
|     3|  PySpark      |

### 🚀 Highlighted Projects

#### 1. PBS donor prediction

**a. Personal notebook:** identifying prospective major donors at tiers giving level ($1,000+, $5,000+, $10,000+, $15,000+) from a severely imbalanced dataset where 99% of donors are non-major donors
** Technique: using gradient boosted decision trees structure as an ordinal binary classification pipeline.
  [Individual PSB donor prediction](
  
**b. Group project notebook**: evaluates a data-driven outreach ranking workflow for PBS Utah aimed at growing donors in the $1,200 to $25,000 ("the band") giving tier to help offset a stated ~$230,000 annual CPB funding shortfall, using synthetic data and a teaching-invented officer cultivation trial
  *Two models prediction :*
  - Model 1 (Base Chance — Logistic Regression): Predicts next-year band entry without contact for under-$1,200 givers using prior giving totals, giving level, band history/recency, soft-credit years, tenure (years_given), and a trial_era indicator (with person-clustered HC1 standard errors).
  - Model 2 (Contact Uplift — Randomized Holdout): Estimates the causal effect of officer contact on adopted portfolio-year strata (1,500 nominations across 12 strata: 1,128 contacted, 372 held out).
   
 **c.** [PBS donor prediction](https://github.com/kuan51/pbs-donor-prediction)

#### 2. Ames Home Price Predictive Analysis
*Built a comprehensive end-to-end machine learning pipeline to predict residential property sale prices in Ames, IOWA. This project leverages advanced regression techniques and feature engineering to uncover the key drivers of real estate valuation.*

**a. Exploratory Data Analysis (EDA):** Identified and treated extreme outliers (such as properties with massive living areas but low sale prices) and analyzed target variable distribution (applying log-transformations to handle skewness).

**b. Feature Engineering:** * Handled complex missing data fields using contextual imputation (e.g., filling missing garage features based on property type).
   * Ceated unified interaction terms (e.g., combining `TotalBsmtSF`, `1stFlrSF`, and `2ndFlrSF` into a singular `TotalTotalSF` feature).
   * Encoded ordinal quality rankings into numeric scales to preserve structural weight.
     
**c. Model Development & Tuning:** Evaluated multiple architectures, balancing bias and variance through rigorous hyperparameter optimization.

**d.** [Ames Housing Price Predictive Framework]([https://github.com/PhanChung09/Ames-Housing-Analysis/tree/ames-housing-analysis](https://github.com/PhanChung09/Ames-Housing-Analysis/blob/ames-housing-analysis/AmesHousing_ChungPhan.ipynb)
 
#### 3. Home Credit Default Risk Framework
*Developed an end-to-end predictive machine learning framework to analyze credit risk using complex consumer data.*

**a. Core Tasks:** Data cleaning, extensive feature engineering, and model optimization.

**b. Tech Stack:** `Python`, `LightGBM`, `Pandas`, `Scikit-Learn`.

**c.** [Home Credit Default](https://github.com/PhanChung09/Home-Credit-Project)

#### 4.Student Healths Prediction Kaggle Project
[Student Health Prediction](https://github.com/PhanChung09/Data-Analysis)




