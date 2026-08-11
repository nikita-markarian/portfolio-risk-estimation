# Portfolio Risk Estimation

This project studies **portfolio risk estimation from historical equity returns**. The goal is to build a **reproducible quantitative finance pipeline** for downloading market data, computing returns, estimating covariance matrices, and evaluating portfolio volatility.

The current analysis compares technology and industrial equity portfolios and investigates the diversification effect arising from imperfect cross-sector correlations.

## Project structure

```
portfolio-risk-estimation/
├── README.md
├── requirements.txt
└── notebooks/
    ├── 01_download_and_returns.ipynb
    └── 02_minimum_variance_portfolio.ipynb
```

## Current implementation

* Download adjusted equity prices from Yahoo Finance
* Compute daily returns
* Estimate sample covariance matrices
* Compute annualized portfolio volatility
* Compare sector and mixed portfolios
* Visualize cumulative return dynamics
* Compute minimum-variance portfolio weights
* Compare optimized and equal-weight portfolios

## First results

| Portfolio  | Annualized volatility |
| ---------- | --------------------: |
| Technology |             **24.3%** |
| Industrial |             **27.7%** |
| Combined   |             **23.1%** |

The combined portfolio exhibits lower volatility than either sector portfolio, illustrating the **diversification effect** predicted by modern portfolio theory.

## Minimum-variance portfolio

The second notebook computes the analytical Markowitz minimum-variance portfolio

$$
w^* = \frac{\Sigma^{-1}\mathbf{1}}{\mathbf{1}^T\Sigma^{-1}\mathbf{1}},
$$

compares its annualized volatility with an equal-weight allocation, visualizes the optimized weights, and studies a simple long-only approximation.

## Planned extensions

* Covariance shrinkage estimators
* Eigenvalue filtering inspired by random matrix theory
* Out-of-sample risk evaluation
* Rolling-window covariance analysis
* Correlation network visualization
* Efficient frontier construction

## Reproducibility

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```
