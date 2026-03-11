# 🧬 Predictive Modeling: Regularized Regression (Ridge & Lasso)

## 🎯 Project Overview
As part of my Machine Learning Engineering portfolio, this project demonstrates the application of **Regularized Linear Models** to predict prostate-specific antigen (PSA) levels based on clinical features. The core focus is on handling datasets with limited samples, mitigating the curse of dimensionality, and performing automated feature selection.

## 🧠 Machine Learning Techniques Applied
- **Ordinary Least Squares (OLS):** Baseline predictive modeling.
- **Ridge Regression (L2 Penalty):** Shrinking model weights to prevent overfitting on a small dataset (N=60).
- **Lasso Regression (L1 Penalty):** Inducing model sparsity for automated **Feature Selection**.
- **Hyperparameter Tuning:** Sweeping through regularization strength (alpha) in log-space to find the optimal bias-variance tradeoff via Test MSE evaluation.

## 📊 Key Findings
- **Optimal Model:** Lasso Regression (alpha ≈ 0.0164)
- **Feature Selection:** Lasso successfully zeroed out less relevant features (e.g., age, gleason score), identifying **lcavol (Cancer Volume)** as the most critical predictive biomarker.

## 🛠️ Tech Stack
Python | Scikit-Learn | NumPy | Matplotlib
