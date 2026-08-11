# Portfolio Risk Estimation

This project studies **portfolio risk estimation from historical equity returns**. The goal is to build a **reproducible quantitative finance pipeline** for downloading market data, computing returns, estimating covariance matrices, and evaluating portfolio volatility.

The current analysis compares equal-weight portfolios of technology and industrial equities and investigates the diversification effect arising from imperfect cross-sector correlations.

## Current implementation

* Download adjusted equity prices from Yahoo Finance
* Compute daily returns
* Estimate sample covariance matrices
* Compute annualized portfolio volatility
* Compare sector and mixed portfolios
* Visualize cumulative return dynamics

## First results

| Portfolio  | Annualized volatility |
| ---------- | --------------------: |
| Technology |             **24.3%** |
| Industrial |             **27.7%** |
| Combined   |             **23.1%** |

The combined portfolio exhibits lower volatility than either sector portfolio, illustrating the **diversification effect** predicted by modern portfolio theory. The reduction in risk is consistent with the presence of **imperfect correlations between technology and industrial equities** over the sample period.

## Planned extensions

* Minimum-variance portfolios
* Covariance shrinkage estimators
* Eigenvalue filtering inspired by random matrix theory
* Out-of-sample risk evaluation
* Rolling-window covariance analysis
* Correlation network visualization

## Reproducibility

```bash
pip install -r requirements.txt
jupyter notebook
```
