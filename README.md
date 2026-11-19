# 📈 Crypto Trader Performance vs. Bitcoin Market Sentiment

[![Python](https://img.shields.io/badge/Python-v3.10+-3776AB?logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org)
[![Pandas](https://img.shields.io/badge/Pandas-v2.0+-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![SciPy](https://img.shields.io/badge/SciPy-Statistical_Inference-8CAAE6?logo=scipy&logoColor=white)](https://scipy.org)
[![Seaborn](https://img.shields.io/badge/Seaborn-Data_Visualization-4C72B0)](https://seaborn.pydata.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

An empirical quantitative research study exploring the correlation between macro crypto market sentiment (Alternative.me Crypto Fear & Greed Index) and individual decentralized perpetual trader performance on **Hyperliquid**.

---

## 🎯 Executive Summary & The "Sentiment Barbell"

Does aggregate crowd psychology predict individual trader profitability, or do retail traders fall victim to counter-cyclical sentiment traps?

By merging historical execution records from Hyperliquid with daily Fear & Greed sentiment classifications, this investigation uncovers a distinct **"Sentiment Barbell"**:

```mermaid
flowchart LR
    EF["Extreme Fear\n($34.0 Avg PnL | 76.2% Win)"] --- F["Fear\n($54.3 Avg PnL | 87.3% Win)"]
    F --- N["Neutral\n($34.1 Avg PnL | 78.4% Win)"]
    N --- G["Greed\n($42.5 Avg PnL | 76.9% Win)"]
    G --- EG["Extreme Greed\n($67.9 Avg PnL | 89.2% Win)"]

    style EF fill:#ff4d4d,color:#fff,stroke:#333
    style F fill:#ffa64d,color:#000,stroke:#333
    style N fill:#e6e600,color:#000,stroke:#333
    style G fill:#85e085,color:#000,stroke:#333
    style EG fill:#33cc33,color:#fff,stroke:#333
```

> **Key Discovery**: Trader profitability is **non-monotonic**. Retail and proprietary perpetual traders achieve peak performance at emotional extremes—most notably during **Extreme Greed** (average PnL $\approx \$67.90$, 89.2% win rate) and secondarily during **Fear** ($\approx \$54.30$, 87.3% win rate)—while stalling out during choppy, sideways **Neutral** and panic **Extreme Fear** regimes.

---

## 📊 Empirical Findings Matrix

| Market Sentiment Regime | Sample Trade Count | Average Closed PnL | Win Rate (%) | Return-to-Volatility (Sharpe Proxy) | Avg Trade Size |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Extreme Fear** | Rare ($<5\%$) | $\approx \$34.00$ | $76.2\%$ | $0.030$ | $\approx \$5,350$ (Max Size) |
| **Fear** | Moderate | $\approx \$54.30$ | $87.3\%$ | $0.058$ | $\approx \$4,620$ |
| **Neutral** | Low-Vol Choppiness | $\approx \$34.10$ | $78.4\%$ | $0.066$ | $\approx \$4,100$ |
| **Greed** | Dominant ($>50\%$) | $\approx \$42.50$ | $76.9\%$ | $0.052$ | $\approx \$3,840$ |
| **Extreme Greed** | Peak Euphoria | $\approx \$67.90$ | $\mathbf{89.2\%}$ | $\mathbf{0.089}$ | $\approx \$3,112$ (Min Size) |

---

## 🔬 Core Insights & Hypotheses

### 1. The Inverse Sizing Paradox (Euphoric Scalping vs. Panic Dumping)
Contrary to standard behavioral finance theory, trader position size **shrinks** as markets become euphoric:
* In **Extreme Fear**, average trade size reaches $\approx \$5,350$. Traders are caught in large, involuntary liquidation cascades or panic stop-loss market orders.
* In **Extreme Greed**, average position size drops to $\approx \$3,112$. Traders adopt high-frequency, opportunistic momentum scalping strategies with tight risk stops.

### 2. Statistical Significance (Non-Parametric Validation)
Because trade PnL distributions are heavily right-skewed with long tail windfalls, parametric t-tests fail Gaussian normality assumptions:
* **Mann-Whitney U Test (Fear vs. Greed)**: $p \approx 0.001$
* **Extreme Greed vs. Extreme Fear**: $p \approx 9.7 \times 10^{-133}$
* *Conclusion*: The performance advantage during Extreme Greed is statistically bulletproof and cannot be attributed to sampling variance.

### 3. Asset-Specific Divergence (BTC vs. Altcoins)
* **Bitcoin (BTC) & HYPE**: Demonstrate durable alpha and positive PnL across all sentiment spectrums.
* **Ethereum (ETH) & Solana (SOL)**: Exhibit severe performance degradation during Extreme Greed regimes, where rapid rotational profit-taking and late long liquidations punish retail traders.

### 4. Account-Level Robustness Check
To prove results were not warped by a handful of high-volume whale bots:
* Data was aggregated to the **account-day** level.
* **68.3% of unique trader-days were net-profitable** in Extreme Greed vs. **60.0% in Extreme Fear** ($\approx +8.3\%$ edge), proving whale-resistant systemic consistency.

---

## 🗂️ Repository Structure

```
trader-sentiment-analyses/
├── trader_sentiment_analysis.ipynb   # Master reproducible Jupyter Notebook
├── fear_greed_index.csv              # Historical daily Crypto Fear & Greed index
├── README.md                         # Quantitative research documentation
└── LICENSE                           # MIT License
```

---

## 🚀 Reproduction & Setup

### Environment Requirements
* Python 3.10+
* Jupyter Notebook or JupyterLab

### Installation
1. **Clone the repository**:
   ```bash
   git clone https://github.com/kaizxark/trader-sentiment-analyses.git
   cd trader-sentiment-analyses
   ```

2. **Install scientific computing dependencies**:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```

3. **Launch the interactive notebook**:
   ```bash
   jupyter notebook trader_sentiment_analysis.ipynb
   ```

4. **Execute all cells** (`Cell -> Run All`) to regenerate all distribution plots, boxplots, Mann-Whitney U test p-values, and correlation heatmaps.

---

## 📜 License & Citation

Authored by **Shaik Mohammed Ehtesham** ([@kaizxark](https://github.com/kaizxark)) under the **MIT License**.
