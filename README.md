# 📊 Market Alpha: Quantitative Portfolio & Volatility Analysis

## 🏢 Project Overview

This project simulates the role of a Junior Quantitative Analyst at a hedge fund.  
The objective is to analyze historical price movements of major tech stocks to identify volatility patterns, correlation structures, and risk-adjusted return opportunities.

The goal is to recommend a defensive vs aggressive portfolio allocation strategy using quantitative financial metrics.

---

## 📂 Dataset

Source: Kaggle – Stock Market Dataset  
Files Used: AAPL, MSFT, GOOG, AMZN, NFLX  
Focus Metric: Adjusted Close Price (true investor return)

Time Range: 1980 – 2020

---

## 🛠 Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📈 Phase 1 – Data Preparation

- Loaded multiple ticker CSV files into a master dataframe
- Converted Date column to datetime index
- Sorted by Ticker and Date
- Checked and handled missing values
- Ensured time-series continuity

---

## 📊 Phase 2 – Feature Engineering

The following financial metrics were engineered:

- Daily Return (% change)
- 50-Day Moving Average (Short-term trend)
- 200-Day Moving Average (Long-term trend)
- 30-Day Rolling Volatility (Risk proxy)

---

## 📉 Phase 3 – Exploratory Data Analysis

### 1️⃣ Return Distribution
- Daily returns exhibit fat tails
- Not perfectly normally distributed
- Presence of extreme crash events

### 2️⃣ Moving Average Trend Analysis
- Identified Golden Cross and Death Cross signals
- AAPL showed sustained bullish structure in selected years

### 3️⃣ Cumulative Return Comparison
- MSFT delivered the strongest long-term compounded returns
- AMZN and AAPL showed strong growth
- GOOG lower cumulative return due to later IPO timing

---

## 🔥 Phase 4 – Advanced Quant Analysis

### Correlation Matrix
- Moderate correlation (0.4–0.5) among mega-cap tech stocks
- Limited diversification within tech sector
- NFLX showed relatively lower correlation

### Risk vs Reward Analysis
- NFLX and AMZN: High risk, high reward (Aggressive)
- MSFT: Strong risk-adjusted return (Defensive Core)
- GOOG: Lower volatility, moderate return

Sharpe-style risk-adjusted evaluation highlights MSFT as the most efficient asset per unit of risk.

---

## 🏦 Portfolio Strategy Recommendation

### 🛡 Defensive Portfolio
- Overweight MSFT
- Moderate allocation to AAPL
- Smaller allocation to GOOG
- Minimal exposure to NFLX

### 🚀 Aggressive Portfolio
- Higher weight in NFLX and AMZN
- Supplemented by AAPL for growth stability

---

## 📌 Key Takeaways

- Mega-cap tech stocks are moderately correlated
- True diversification requires cross-sector allocation
- Risk-adjusted metrics are superior to raw return comparison
- Moving averages provide strong trend-following signals

---

## 🎯 Conclusion

This project demonstrates practical application of:

- Time-series analysis
- Rolling statistical modeling
- Volatility estimation
- Correlation analysis
- Risk-return optimization
- Quantitative portfolio construction logic

It reflects real-world quantitative finance methodology applied using Python.

