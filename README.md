# 📊 Indian Stock Portfolio Risk Optimisation

A quantitative finance project that implements **GARCH-based dynamic risk budgeting** for an Indian equity portfolio of 26 NSE-listed stocks. The portfolio is rebalanced monthly to ensure no single stock contributes more than **5% of total portfolio risk**.

---

## 🧠 Overview

This project builds a systematic, risk-aware portfolio strategy using:

- **GARCH(1,1)** models to forecast time-varying conditional volatility for each stock
- **Dynamic Covariance Matrix** construction using GARCH volatilities + constant correlation (DCC-lite approach)
- **Marginal Risk Contributions (MCR)** and **Risk Share** calculations
- **Risk Budgeting Rebalancing** — iteratively trims overweight risk contributors
- **Backtesting** (2018–2024) comparing a static equal-weight portfolio vs. the dynamic risk-managed portfolio

---

## 📁 Project Structure

```
risk-optimisation/
│
├── Risk_optimisation.ipynb   # Main Jupyter Notebook (full analysis)
├── requirements.txt          # Python dependencies
├── .gitignore                # Files to exclude from version control
└── README.md                 # This file
```

---

## 🛠️ Methodology

### 1. Universe
26 large-cap NSE stocks across sectors:

| Sector | Tickers |
|---|---|
| Banking | AXISBANK, INDUSINDBK, SBIN, ICICIBANK, KOTAKBANK |
| IT | TCS, INFY, HCLTECH, WIPRO |
| Auto | MARUTI, M&M, BAJAJ-AUTO |
| Energy | RELIANCE, ONGC |
| Power | NTPC, POWERGRID, COALINDIA |
| Infra | LT |
| Cement | ULTRACEMCO |
| Metals | TATASTEEL, HINDALCO |
| FMCG | HINDUNILVR, ITC |
| Pharma | SUNPHARMA, DRREDDY, CIPLA |

### 2. GARCH(1,1) Volatility Modelling
For each stock, a GARCH(1,1) with zero mean is fitted using the arch library.

### 3. Dynamic Covariance Matrix
Using the CCC (Constant Conditional Correlation) approach with GARCH conditional volatilities and historical correlation matrix.

### 4. Risk Contribution Metrics
- Marginal Risk Contribution (MCR)
- Risk Share per stock

### 5. Rebalancing Rule
At each monthly rebalance, stocks exceeding the 5% risk share cap are scaled down iteratively until all risk contributions are within the budget.

### 6. Backtest
Period: Jan 2018 to Dec 2023 with monthly rebalancing.
Comparison: Equal-weight static portfolio vs. GARCH risk-budgeted dynamic portfolio.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- Jupyter Notebook / Google Colab

### Installation

```bash
git clone https://github.com/hariharan123-byte/risk-optimisation.git
cd risk-optimisation
pip install -r requirements.txt
```

### Run

Open the notebook in Jupyter or Google Colab:

```bash
jupyter notebook Risk_optimisation.ipynb
```

Note: The notebook downloads historical data via yfinance. An internet connection is required.

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| yfinance | Download NSE stock price data |
| pandas | Data manipulation |
| numpy | Numerical computations |
| arch | GARCH model fitting |
| matplotlib | Plotting and visualisation |
| scipy | Scientific computing |
| statsmodels | Statistical models |

---

## ⚠️ Disclaimer

This project is for educational and research purposes only. It does not constitute financial advice.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👤 Author

**hariharan123-byte**
GitHub: https://github.com/hariharan123-byte
