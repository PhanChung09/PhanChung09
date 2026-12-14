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
** Explorary Data Analysis (EDA) and Data Hygien:** Audited 7 relational tables spanning 196,167 constituents and 2.9M+ transaction records (FY1983–FY2026); resolved exact soft-credit duplicates (`SYN-ORPHAN`), enforced gift-level grain to prevent household double-counting, and uncovered severe right-skewness (95% of gifts <$100, $6 median payment vs. ~0.30% positive target prevalence).
** Feature Engineering"**
- Constructed point-in-time donor-year panel features (`constituent_id, observation_fiscal_year`) strictly from historical activity on or before the fiscal year cutoff (`<= Y`).
- Separated direct payment revenue (92% of giving) from soft-credit recognition (8% of giving) and engineered trailing lookback aggregates (1-year, multi-year, and cumulative recognition) alongside log-transformed volume/count metrics and activity indicators.
- Quarantined post-treatment cultivation flags (`selected`, `contacted`, `holdout`, `program_adopted`), un-dated current constituent snapshots, and raw identifiers to prevent target leakage.
** Model Development & Validation:** uvaluated Logistic Regression, Random Forest, and Gradient Boosting using a chronological split (training on FY2021–FY2024; holding out FY2025 to predict FY2026 outcomes) and 5-fold stratified cross-validation grouped by spouse-linked households (`Spouse Constituent ID`); selected Logistic Regression as the top baseline model (**0.9490 ROC AUC**, **0.3703 Average Precision**, and **91.6% Recall** on the FY2025 holdout).
  
**- [Individual PSB donor prediction](https://github.com/PhanChung09/PBS_Capstone-Project_Fall26/blob/main/Modelingupdated_PhanC.ipynb)**
  
**b. Group project notebook**: evaluates a data-driven outreach ranking workflow for PBS Utah aimed at growing donors in the $1,200 to $25,000 ("the band") giving tier to help offset a stated ~$230,000 annual CPB funding shortfall, using synthetic data and a teaching-invented officer cultivation trial
  *Two models prediction :*
  - Model 1 (Base Chance — Logistic Regression): Predicts next-year band entry without contact for under-$1,200 givers using prior giving totals, giving level, band history/recency, soft-credit years, tenure (years_given), and a trial_era indicator (with person-clustered HC1 standard errors).
  - Model 2 (Contact Uplift — Randomized Holdout): Estimates the causal effect of officer contact on adopted portfolio-year strata (1,500 nominations across 12 strata: 1,128 contacted, 372 held out).
   
 **c.** [Group PBS donor prediction](https://github.com/kuan51/pbs-donor-prediction/blob/master/README.md)

#### 2. Ames Home Price Predictive Analysis
*Built a comprehensive end-to-end machine learning pipeline to predict residential property sale prices in Ames, IOWA. This project leverages advanced regression techniques and feature engineering to uncover the key drivers of real estate valuation.*

**a. Exploratory Data Analysis (EDA):** Identified and treated extreme outliers (such as properties with massive living areas but low sale prices) and analyzed target variable distribution (applying log-transformations to handle skewness).

**b. Feature Engineering:** * Handled complex missing data fields using contextual imputation (e.g., filling missing garage features based on property type).
   * Ceated unified interaction terms (e.g., combining `TotalBsmtSF`, `1stFlrSF`, and `2ndFlrSF` into a singular `TotalTotalSF` feature).
   * Encoded ordinal quality rankings into numeric scales to preserve structural weight.
     
**c. Model Development & Tuning:** Evaluated multiple architectures, balancing bias and variance through rigorous hyperparameter optimization.

**d.** [Ames Housing Price Predictive Framework](https://github.com/PhanChung09/Ames-Housing-Analysis/blob/ames-housing-analysis/AmesHousing_ChungPhan.ipynb)
 
#### 3. Home Credit Default Risk Framework
*Developed an end-to-end predictive machine learning framework to analyze credit risk using complex consumer data.*

**a. Core Tasks:** Data cleaning, extensive feature engineering, and model optimization.

**b. Tech Stack:** `Python`, `LightGBM`, `Pandas`, `Scikit-Learn`.

**c.** [Home Credit Default](https://github.com/PhanChung09/Home-Credit-Project)

#### 4.Student Healths Prediction Kaggle Project (still working on)
[Student Health Prediction](https://github.com/PhanChung09/Data-Analysis-/blob/main/Student%20Health%20Data%20Risk/studenthealth.ipynb)




