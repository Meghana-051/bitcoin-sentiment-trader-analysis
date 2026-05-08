# Bitcoin Fear & Greed x Hyperliquid Trader Analysis

This project analyzes the relationship between Bitcoin market sentiment and trader performance using the Bitcoin Fear & Greed Index and Hyperliquid historical trader data.

## Objective

The goal is to understand how market sentiment affects trader behavior, profitability, leverage usage, liquidation risk, and trading outcomes. The project includes data cleaning, merging, EDA, visualizations, advanced insights, and a machine learning model to predict whether a trade is profitable.

## Datasets

### 1. Bitcoin Fear & Greed Index
Expected columns:
- date or Date
- value
- classification or Classification

### 2. Hyperliquid Historical Trader Data
Expected columns:
- account
- symbol
- execution_price / execution price
- size
- side
- time
- start_position / start position
- event
- closedPnL
- leverage

## Project Structure

```text
bitcoin-sentiment-trader-analysis/
│
├── data/
│   ├── fear_greed.csv
│   └── trader_data.csv
│
├── notebooks/
│   └── btc_sentiment_analysis.ipynb
│
├── reports/
│   ├── final_report.md
│   └── final_report.pdf
│
├── images/
│   └── charts/
│
├── requirements.txt
├── README.md
├── SUBMISSION_CHECKLIST.md
├── INTERVIEW_QA.md
└── RESUME_DESCRIPTION.md
```

## Methodology

1. Load both datasets.
2. Clean missing values, duplicates, and incorrect data types.
3. Convert timestamp columns into date format.
4. Merge trader data with sentiment data using date.
5. Perform exploratory data analysis.
6. Study closedPnL, leverage, side, symbol, account-level behavior, liquidation events, and time patterns.
7. Build a Random Forest classifier to predict trade profitability.
8. Summarize trading insights and business recommendations.

## Key Analyses

- Profitability during Fear vs Greed
- Win rate by sentiment
- Leverage usage and risk
- Buy/Sell behavior by sentiment
- Symbol-wise performance
- Top profitable traders
- Riskiest traders
- Correlation heatmap
- Time-based trading patterns
- Sentiment-aware ML model

## How to Run

### 1. Clone or download the project

```bash
git clone <your-repo-link>
cd bitcoin-sentiment-trader-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add datasets

Place your real CSV files inside the `data/` folder and rename them as:

```text
data/fear_greed.csv
data/trader_data.csv
```

### 4. Run the notebook

```bash
jupyter notebook notebooks/btc_sentiment_analysis.ipynb
```

Run all cells from top to bottom.

## Machine Learning Model

A Random Forest Classifier is used to predict whether a trade will be profitable.

Features include:
- leverage
- side
- symbol
- sentiment
- size
- execution price
- notional value

Target:
- profitable: 1 if closedPnL > 0 else 0

## Business Value

This analysis helps trading teams understand how market sentiment changes trader behavior and risk exposure. It can support sentiment-aware strategy design, leverage control, risk monitoring, and trader segmentation.

## Author

Meghana Chowdary
