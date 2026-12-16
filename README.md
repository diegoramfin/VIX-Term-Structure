# VIX Term Structure and the Variance Risk Premium

Decompose the 1-month and 3-month VIX into level and slope, measure the variance risk premium, and test whether selling variance only when the premium is rich beats selling it all the time.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/VIX-Term-Structure/blob/main/vix_term_structure.ipynb)

## Data

Daily, 2010 to 2024: VIX and VIX3M from FRED; the S&P 500 index from Yahoo Finance.

## What is inside

- PCA of the VIX term structure
- Variance risk premium: VIX minus 21-day realised volatility
- Daily P&L of a delta-hedged short variance position (yesterday's implied variance minus today's squared return)
- A timed version that sells only when the premium is one standard deviation above its trailing-year mean

## Results from the saved run

The premium is positive on 85% of days (mean 3.7 vol points). Always selling variance has a Sharpe of 1.44. Selling only when the premium looks rich has a Sharpe of 0.04, so timing on the premium's level did not help.

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance, scikit-learn). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- The short-variance P&L is an approximation of a variance swap, before costs and margin.
- Short variance has rare, very large losses that a Sharpe ratio understates.

## License

MIT
