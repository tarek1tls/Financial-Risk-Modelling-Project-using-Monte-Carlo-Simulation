# Financial-Risk-Modelling-Project-using-Monte-Carlo-Simulation
# Financial Risk Modelling Using Monte Carlo Simulation

## Project Overview

This project uses mathematical and statistical modelling to investigate investment portfolio risk and uncertainty. Using historical stock market data from Apple (AAPL), Microsoft (MSFT) and Amazon (AMZN), I developed a Python-based Monte Carlo simulation to model 10,000 possible investment outcomes over a one-year period.

The project explores how historical returns, volatility and correlations can be used to understand investment risk and the potential benefits of portfolio diversification.

## Objectives

- Analyse historical stock price movements and calculate daily returns.
- Measure historical volatility and correlations between individual stocks.
- Construct an equally weighted investment portfolio.
- Apply Monte Carlo simulation to generate 10,000 potential future investment outcomes.
- Quantify investment risk using Value at Risk (VaR) and Expected Shortfall.
- Evaluate portfolio performance using annualised returns, volatility and the Sharpe ratio.
- Investigate the impact of diversification on overall portfolio risk.

## Methodology

### 1. Historical Data Analysis

Five years of historical stock price data were obtained using the Yahoo Finance Python library (`yfinance`).

Using Python, I calculated:
- Daily logarithmic returns.
- Annualised historical volatility.
- Correlation coefficients between stock returns.
- The covariance matrix of the three stocks.

### 2. Portfolio Construction

An equally weighted portfolio was constructed, allocating one-third of the initial investment to each company.

The initial investment was assumed to be £10,000.

### 3. Monte Carlo Simulation

A Monte Carlo simulation was developed using NumPy to generate 10,000 possible investment scenarios over 252 trading days.

Daily log returns were modelled using a multivariate normal distribution, incorporating historical average returns and the covariance matrix of the three stocks.

### 4. Risk Measurement

Portfolio risk was evaluated using:
- **Annualised Volatility:** Measures the variability of portfolio returns.
- **Value at Risk (VaR):** Estimates the potential loss threshold at a 95% confidence level.
- **Expected Shortfall:** Measures the average loss in the worst 5% of simulated outcomes.
- **Probability of Loss:** Estimates the proportion of simulations resulting in a loss.
- **Sharpe Ratio:** Measures excess return relative to portfolio volatility.

## Visualisations

The project includes three main visualisations:

1. **Portfolio Outcome Distribution:** A histogram illustrating the distribution of simulated final portfolio values.
2. **Simulated Stock Price Paths:** Visualisations of potential future price movements for each company.
3. **Correlation Heatmap:** A comparison of the historical relationships between the three stocks.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- yfinance
- Google Colab

## Key Findings

| Measure | Result |
|:---|---:|
| **Apple (AAPL) annualised volatility** | 27.87% |
| **Amazon (AMZN) annualised volatility** | 36.80% |
| **Microsoft (MSFT) annualised volatility** | 28.56% |
| Apple–Amazon correlation | 0.48 |
| Apple–Microsoft correlation | 0.53 |
| Amazon–Microsoft correlation | 0.61 |
| **Probability of portfolio loss** | 32.62% |
| 95% Value at Risk (VaR) | £2,595.51 |
| 95% Expected Shortfall (ES) | £3,351.25 |
| Historical annualised portfolio return | 10.44% |
| Historical annualised portfolio volatility | 25.97% |
| Sharpe ratio | 0.286 |

## Limitations

- Historical returns and volatility may not accurately represent future market behaviour.
- The simulation assumes daily log returns follow a multivariate normal distribution.
- Extreme market events and sudden changes in market conditions may not be adequately captured.
- The analysis does not account for transaction costs, taxes or changes in portfolio allocation.

## Repository Contents

- `frm_proj_mc_sim.ipynb` – Python notebook containing the full analysis and simulation.
- `portfolio_distribution.png` - Histogram illustrating the distribution of simulated final portfolio values.
- `simulated_price_paths_AAPL.png` - Visualisations of potential future price movements for Apple.
- `simulated_price_paths_AMZN.png` - Visualisations of potential future price movements for Amazon.
- `simulated_price_paths_MSFT.png` - Visualisations of potential future price movements for Microsoft.
- `stock_correlation_heatmap.png` - A comparison of the historical relationships between the three stocks.
- `FRM_Report.pdf` – Summary of the mathematical methodology and findings.

## Disclaimer

This project is for educational purposes only and does not constitute investment advice. Simulated outcomes are based on historical data and mathematical assumptions, not predictions of future market performance.
