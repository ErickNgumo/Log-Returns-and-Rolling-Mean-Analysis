# Log Returns and Rolling Mean Analysis

This project explores **logarithmic returns** and their statistical properties using **NumPy** (and optionally Pandas). It is designed as a learning exercise in quantitative finance and algorithmic trading.

---

## 📌 What’s inside
- Generation of synthetic returns using NumPy’s random normal distribution.
- Construction of price series (for practice).
- Calculation of **log returns**:
  \[
  r_t = \ln\left(\frac{P_t}{P_{t-1}}\right)
  \]
- Computation of key statistics:
  - Mean of returns
  - Standard deviation (volatility)
  - Cumulative return (total growth)
- Implementation of a **rolling mean (moving average)** on returns.

---

## 🛠️ Requirements
- Python 3.x  
- NumPy  
- Pandas (optional, for working with real market data)  
- Jupyter Notebook (recommended)

Install dependencies:
```bash
pip install numpy pandas jupyter
