# Trader Sentiment Analysis

This project explores the relationship between Bitcoin market sentiment and trader performance on Hyperliquid. The analysis is done in a Jupyter Notebook and uses two datasets:

- a Fear & Greed sentiment index
- historical trader execution data

## What this notebook does

- loads and inspects the two datasets
- cleans and prepares the data for merging
- joins trades to daily sentiment labels
- compares trader performance across sentiment regimes
- looks at metrics such as PnL, win rate, trade size, and margin behavior
- summarizes the main findings in a simple, readable way

## Files
- `fear_greed_index.csv` — daily sentiment data
- `historical_data.csv` — historical trade data (coundn't add because the file was large)

## Requirements

Install the following Python packages if needed:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

## How to run

1. Clone or download this repository
2. Open the notebook in Jupyter:

```bash
jupyter notebook
```

3. Open `trader_sentiment_analysis.ipynb` and run the cells
