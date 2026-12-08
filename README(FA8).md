# APM1205: Linear Models — Concrete Compressive Strength Analysis (FA7 & FA8)

**Course:** APM1205 Linear Models  
**Dataset:** Concrete Compressive Strength Dataset (UCI Machine Learning Repository, ID: 165)  
**Dataset Link:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

## Project Overview & Continuity
This repository houses the complete, reproducible two-stage linear modeling analysis of the Concrete Compressive Strength dataset ($N = 1,030$):
* **Formative Assessment 7 (Model Selection, Averaging, and Validation):** Used a strict 50/50 sample split (`random_state=42`) to evaluate all $2^8 = 256$ candidate models across Adjusted $R^2$, Mallows' $C_p$, AIC, AICc, and BIC; conducted BIC-based Bayesian Model Averaging (Occam's Window $\Delta \text{BIC} \le 6$); compared LOOCV ($\text{PRESS}/n$) and GCV; and validated the selected 6-predictor specification (`Strength ~ Cement + Slag + Fly_Ash + Water + Superplasticizer + Age`) on the untouched confirmatory subsample.
* **Formative Assessment 8 (Regression Diagnostics and Multicollinearity):** Refitted the selected FA7 6-predictor model on the complete dataset ($N = 1,030$) and evaluated unusual/influential observations, non-normality, heteroscedasticity, nonlinearity, and multicollinearity/PCA.

## Repository Structure
* `FA7_Model_Selection.ipynb` & `FA7_Model_Selection.pdf` — Executable notebook and rendered PDF report for Formative Assessment 7.
* `FA8_Regression_Diagnostics.ipynb` & `FA8_Regression_Diagnostics.pdf` — Executable notebook and rendered PDF report for Formative Assessment 8.
* `data/Concrete_Data.csv` — Concrete Compressive Strength dataset (1,030 observations, 9 variables).
* `README.md` — Project description, methodology, key findings, and reproduction instructions.

## FA8 Diagnostic Methodology & Key Findings
1. **Unusual & Influential Observations:** Evaluated leverage ($h_i$), externally studentized residuals, Bonferroni outlier tests ($0$ outliers at $\alpha = 0.05$), Cook's Distance, DFFITS, DFBETAS, and COVRATIO. High-leverage points correspond to legitimate 365-day curing tests and high-superplasticizer mix designs; all 1,030 observations were retained.
2. **Non-Normality & Heteroscedasticity:** Residuals exhibit near-normal shape ($\text{Skew} = -0.181$, $\text{Kurtosis} = 3.043$), while Breusch-Pagan ($p = 1.47 \times 10^{-27}$) confirmed fan-shaped heteroscedasticity, addressed via White's **HC3 robust standard errors** and compared against a $\sqrt{\text{Strength}}$ transformation.
3. **Nonlinearity:** Component-Plus-Residual (CR) plots with LOWESS smoothers identified strong concave nonlinearity in `Age`. Replacing `Age` with $\ln(\text{Age})$ increased $R^2$ from $0.6140$ to **$0.8141$** and reduced RSE from $10.41\text{ MPa}$ to **$7.22\text{ MPa}$**.
4. **Collinearity & PCA:** All FA7 predictors exhibit low collinearity ($\text{VIF} \in [1.11, 2.42]$). Standardized PCA and Principal Component Regression (PCR) reduced the condition number to $2.26$ at the expense of direct physical unit interpretability.

## Instructions for Reproducing the Analysis
1. Clone this repository.
2. Install the required Python libraries:
   ```bash
   pip install ucimlrepo pandas numpy statsmodels scipy scikit-learn matplotlib seaborn