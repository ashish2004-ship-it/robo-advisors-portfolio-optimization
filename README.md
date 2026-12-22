# Robo-Advisors & Portfolio Optimization using Python

## Project Overview

This project demonstrates the application of Robo-Advisors and Portfolio Optimization in FinTech using Python and historical financial market data. It analyzes four financial assets: Nifty 50, SBI Bank, Gold ETF, and Liquid ETF to construct investment portfolios for different investor risk profiles. The project calculates annualized returns, portfolio volatility, and Sharpe ratios to evaluate investment performance. It also implements portfolio rebalancing logic to maintain target asset allocations when portfolio weights change over time. The main objective is to demonstrate how data-driven investment analysis can support automated financial planning and personalized portfolio management.

## Project Objectives

- Analyze historical financial market data.
- Calculate annualized returns and investment risk.
- Understand the relationship between risk and return.
- Construct portfolios for aggressive, moderate, and conservative investors.
- Calculate portfolio performance metrics.
- Evaluate risk-adjusted returns using the Sharpe Ratio.
- Implement portfolio rebalancing logic.
- Understand the role of Robo-Advisors in personalized investment management.

## Technologies Used

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Yahoo Finance
- yfinance

## Assets Used

The project uses four financial assets:

| Asset | Symbol | Category |
|---|---|---|
| Nifty 50 | ^NSEI | Indian Equity Index |
| SBI Bank | SBIN.NS | Banking Equity |
| Gold ETF | GOLDBEES.NS | Gold Investment |
| Liquid ETF | LIQUIDBEES.NS | Liquid / Debt-Oriented Investment |

**Data Period:** Last 5 Years

**Data Frequency:** Daily Historical Market Data

Historical adjusted closing prices are collected using Yahoo Finance through the Python `yfinance` library.

## Project Modules

### 1. Financial Data Collection and Preparation

This module collects historical market data for selected financial assets.

Activities:
- Download historical market data using yfinance.
- Collect adjusted closing prices.
- Prepare asset-wise price datasets.
- Handle missing values.
- Create a combined asset price DataFrame.

### 2. Risk and Return Analysis

This module evaluates the historical performance of the selected assets.

Key Metrics:

- Daily Returns
- Annualized Returns
- Annualized Volatility
- Correlation Matrix

Activities:
- Calculate daily percentage returns.
- Estimate annualized returns.
- Calculate annualized volatility.
- Analyze asset correlations.
- Visualize relationships between assets using a correlation heatmap.

### 3. Portfolio Construction

The project constructs investment portfolios based on three investor risk profiles.

| Client | Risk Profile | Investment Strategy |
|---|---|---|
| Client A | Aggressive | Higher equity exposure for growth |
| Client B | Moderate | Balanced asset allocation |
| Client C | Conservative | Higher gold and liquid asset exposure |

#### Aggressive Portfolio

| Asset | Allocation |
|---|---:|
| Nifty 50 | 50% |
| SBI Bank | 30% |
| Gold ETF | 15% |
| Liquid ETF | 5% |

#### Moderate Portfolio

| Asset | Allocation |
|---|---:|
| Nifty 50 | 35% |
| SBI Bank | 20% |
| Gold ETF | 25% |
| Liquid ETF | 20% |

#### Conservative Portfolio

| Asset | Allocation |
|---|---:|
| Nifty 50 | 15% |
| SBI Bank | 10% |
| Gold ETF | 25% |
| Liquid ETF | 50% |

All portfolio allocations sum to 100%.

### 4. Portfolio Performance Evaluation

This module evaluates the performance of different investment portfolios.

Metrics:
- Expected Annual Return
- Portfolio Volatility
- Sharpe Ratio

The Sharpe Ratio is calculated using a risk-free rate of 6%.

Activities:
- Calculate expected portfolio returns.
- Calculate portfolio volatility using the covariance matrix.
- Calculate risk-adjusted returns.
- Compare the three portfolio strategies.
- Identify the portfolio with the highest Sharpe Ratio.

### 5. Portfolio Rebalancing

This module demonstrates how a Robo-Advisor can maintain target portfolio allocations.

Activities:
- Define original portfolio weights.
- Simulate changes in asset allocations over six months.
- Calculate current asset values.
- Calculate target asset values.
- Determine the amount to buy or sell for each asset.
- Compare current weights with target weights.
- Visualize portfolio rebalancing.
- Export rebalancing results.

## Project Workflow

1. Import required Python libraries.
2. Download historical data for four assets.
3. Prepare adjusted closing price datasets.
4. Calculate daily returns.
5. Calculate annualized returns and volatility.
6. Create a correlation matrix.
7. Construct portfolios for three risk profiles.
8. Calculate expected portfolio returns and risk.
9. Evaluate portfolios using Sharpe Ratios.
10. Compare risk-adjusted portfolio performance.
11. Simulate portfolio weight drift.
12. Implement portfolio rebalancing.
13. Visualize results.
14. Export analysis results into CSV files.

## Output Files

The project generates the following analysis files:

- `Adjusted_Closing_Prices.csv` – Historical adjusted closing prices.
- `Daily_Returns.csv` – Daily returns of selected assets.
- `Annualized_Return_Volatility.csv` – Asset-wise return and risk analysis.
- `Correlation_Matrix.csv` – Correlation between selected assets.
- `Client_Risk_Profiles.csv` – Risk and return analysis for different clients.
- `Portfolio_Construction.csv` – Portfolio allocation details.
- `Portfolio_Metrics.csv` – Expected return, volatility, and Sharpe Ratio.
- `Portfolio_Rebalancing.csv` – Portfolio rebalancing calculations.

## How to Run the Project

### Using Google Colab

1. Open Google Colab.
2. Upload the Jupyter Notebook.
3. Run the notebook cells sequentially.
4. Install the required Python libraries when prompted.
5. Allow the notebook to download historical asset data using Yahoo Finance.
6. View the portfolio analysis and visualizations.
7. Download the generated CSV output files.

### Using Python

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn yfinance
```

Run the Python script in Google Colab or a compatible environment.

Note: The current Python script contains Google Colab-specific commands such as `!pip install`. For standard local Python execution, replace these commands with normal terminal installation steps.

## Key Learning Outcomes

- Understanding Robo-Advisor technology.
- Applying Python to financial data analysis.
- Understanding asset allocation and diversification.
- Constructing investment portfolios based on risk profiles.
- Calculating investment returns and volatility.
- Evaluating risk-adjusted performance using Sharpe Ratios.
- Implementing portfolio rebalancing.
- Understanding automated and personalized investment management.

## Limitations

- Portfolio analysis is based on historical market data.
- Historical returns may not represent future performance.
- Asset allocations are predefined rather than generated through a full optimization algorithm.
- Transaction costs and taxes are not included.
- Investor goals and personal financial circumstances are not fully modeled.
- Market conditions and extreme events may affect actual portfolio performance.

## Author

Ashish Sali
MBA FinTech | Python | Financial Data Analytics | Portfolio Management

## Disclaimer

This project is developed for academic and educational purposes. The portfolio allocations and performance calculations are illustrative and do not constitute financial advice or guaranteed investment returns.
