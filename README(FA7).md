# APM1205: Formative Assessment 7 — Model Selection, Averaging, and Validation

**Course:** APM1205 Linear Models  
**Dataset:** Concrete Compressive Strength Dataset (UCI Machine Learning Repository, ID: 165)  
**Dataset Link:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

## Project Description
This repository contains a reproducible linear modeling analysis of the Concrete Compressive Strength dataset ($N = 1,030$, 8 quantitative mixture/age predictors, continuous response in MPa). Using a strict 50/50 training/validation split (`random_state=42`), the analysis evaluates all $2^8 = 256$ candidate subsets across Adjusted $R^2$, Mallows' $C_p$, AIC, AICc, and BIC; performs BIC-based Bayesian Model Averaging (BMA) under Occam's Window ($\Delta \text{BIC} \le 6$); compares predictive accuracy via LOOCV ($\text{PRESS}/n$) and GCV; and conducts confirmatory inference on the untouched validation subsample.

## Repository Structure
* `FA7_Model_Selection.ipynb` — Complete executable Jupyter Notebook with Python code, statistical outputs, plots, and written report.
* `FA7_Model_Selection.pdf` — Rendered PDF export of the executed notebook.
* `data/Concrete_Data.csv` — Concrete Compressive Strength dataset (1,030 observations).
* `README.md` — Project overview, methodology, and reproduction instructions.

## Methodology Summary
1. **Sample Splitting:** Disjoint 50/50 split ($n_{\text{train}} = 515$, $n_{\text{val}} = 515$) prior to model exploration.
2. **All-Subsets & Criteria Comparison:** Exhaustive evaluation of all 256 models comparing Adjusted $R^2$, $C_p$, AIC, AICc, and BIC.
3. **Bayesian Model Averaging:** Posterior model weights, Posterior Inclusion Probabilities (PIPs), and model-averaged slopes across Occam's Window ($\Delta \text{BIC} \le 6$).
4. **Predictive & Confirmatory Validation:** LOOCV/GCV on the training set followed by locked-model refitting on the untouched validation set.

## Instructions for Reproducing the Analysis
1. Clone this repository or download `FA7_Model_Selection.ipynb`.
2. Install dependencies:
   ```bash
   pip install ucimlrepo pandas numpy statsmodels matplotlib seaborn scikit-learn