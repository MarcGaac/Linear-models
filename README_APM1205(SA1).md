# APM1205: Summative Assessment 2 — Real Estate Valuation Analysis

**Course:** APM1205 Linear Models  
**Dataset:** Real Estate Valuation Data Set (UCI Machine Learning Repository, ID: 477)  
**Dataset Link:** https://archive.ics.uci.edu/dataset/477/real-estate-valuation-data-set

## Project Title & Research Problem
**Modeling Residential Property Valuation in New Taipei City, Taiwan: Diagnostics, Model Selection, Bayesian Averaging, and Polynomial Regression**

This project investigates the structural, locational, and transit-accessibility determinants of residential house prices per unit area ($10,000\text{ NTD/Ping}$) across $N = 414$ real estate transactions in Sindian District, New Taipei City, Taiwan.

## Repository Structure
* `SA2_Real_Estate_Linear_Models.ipynb` — Complete, executable Jupyter Notebook containing all Python code, outputs, plots, and written analysis (Parts I–IX).
* `SA2_Real_Estate_Linear_Models.pdf` — Rendered PDF analytical report exported from the executed notebook.
* `data/Real_Estate_Valuation.csv` — UCI Real Estate Valuation dataset (414 observations, 7 variables).
* `README.md` — Project description, dataset source, methodology, and reproduction instructions.

## Software & Packages Used
* **Python 3** (Google Colab / Jupyter Notebook)
* `ucimlrepo`, `pandas`, `numpy`, `statsmodels`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`

## Methodology Summary
1. **Exploratory Analysis & Initial OLS (Parts I–II):** Examined variable distributions and fitted a baseline 6-predictor OLS regression ($R^2 = 0.5824$).
2. **Regression Diagnostics & Remedies (Parts III–V):** Identified extreme market outliers (Index 270) via studentized residuals, leverage, and Cook's $D$; resolved severe convex nonlinearity in `MRT_Dist` via $\ln(\text{MRT\_Dist})$ ($R^2 = 0.6526$); applied White's HC3 robust standard errors; and verified low collinearity ($\text{VIF} \in [1.03, 2.74]$).
3. **Model Selection, BMA & Sample-Splitting Validation (Parts VI–VIII):** Evaluated all $2^6 = 64$ subsets on a 50% training split (`random_state=42`), performed BIC-based Bayesian Model Averaging under Occam's Window ($\Delta \text{BIC} \le 6$), and validated the locked 4-predictor specification (`Trans_Date`, `House_Age`, `Log_MRT`, `Latitude`) on the untouched 50% validation subsample ($\text{Validation } R^2 = 0.6626, \text{RMSE} = 7.3176$).
4. **Polynomial & Interaction Analysis (Part IX):** Tested centered second-order terms under the principle of marginality, identifying significant U-shaped curvature in `House_Age` ($F = 11.95, p < 0.0001$, $R^2 = 0.6719$).

## Instructions for Reproducing the Analysis
1. Clone this repository.
2. Install the required packages:
   ```bash
   pip install ucimlrepo pandas numpy statsmodels scipy scikit-learn matplotlib seaborn