# Portfolio Risk Estimation

This project studies **portfolio risk estimation and portfolio construction from historical equity returns**. The goal is to build a **reproducible quantitative finance pipeline** covering market-data collection, return analysis, covariance estimation, portfolio construction, and out-of-sample prediction.

The project consists of three notebooks:

1. **Download and Returns** — download historical equity prices and compute daily returns.
2. **Minimum Variance Portfolio** — estimate covariance matrices, construct portfolios, and study minimum-variance allocations.
3. **Market Direction Prediction** — investigate whether simple historical features can predict the next-day direction of an equal-weight portfolio using machine learning.

The first two notebooks focus on **portfolio risk and diversification**, while the third introduces a simple **machine-learning approach to financial time series**.

## Current implementation

* Download adjusted equity prices from Yahoo Finance
* Compute daily returns
* Estimate sample covariance matrices
* Compute annualized portfolio volatility
* Compare sector and mixed portfolios
* Construct the global minimum-variance portfolio
* Compare minimum-variance and equal-weight allocations
* Analyze the stability of portfolio weights across different time periods
* Construct momentum, volatility, and moving-average features
* Predict next-day portfolio direction using logistic regression and decision trees
* Evaluate models using a chronological train/test split
* Compare predictive performance with a naive "always up" baseline
* Investigate overfitting in decision trees

## First results

### Portfolio risk

| Portfolio | Annualized volatility |
| --- | ---: |
| Technology | **24.3%** |
| Industrial | **27.7%** |
| Combined | **23.1%** |

The combined portfolio exhibits lower volatility than either sector portfolio, illustrating the **diversification effect** predicted by modern portfolio theory. The reduction in risk is consistent with the presence of **imperfect correlations between technology and industrial equities** over the sample period.

The minimum-variance analysis further illustrates how covariance estimates can be used to construct portfolios with lower estimated volatility than a simple equal-weight allocation.

### Market direction prediction

Simple historical features were used to predict the next-day direction of an equal-weight portfolio.

The logistic regression achieved **56.49% test accuracy**, exactly matching the naive "always up" baseline. Decision trees performed worse out of sample, with the unrestricted tree showing substantial overfitting.

Thus, the models considered in this experiment do not provide evidence of useful out-of-sample predictive power for next-day portfolio direction.

## Planned extensions

* Covariance shrinkage estimators
* Eigenvalue filtering inspired by random matrix theory
* Out-of-sample risk evaluation
* Rolling-window covariance analysis
* Correlation network visualization
* Time-series cross-validation for model selection
* Transaction costs and portfolio turnover

## Reproducibility

```bash
pip install -r requirements.txt
jupyter notebook
