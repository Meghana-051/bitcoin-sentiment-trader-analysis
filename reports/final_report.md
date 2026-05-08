# Final Report: Bitcoin Fear & Greed x Hyperliquid Trader Analysis

## Executive Summary

This project analyzes the relationship between Bitcoin market sentiment and trader performance using two datasets: the Bitcoin Fear & Greed Index and Hyperliquid historical trader data. The main goal is to determine whether market sentiment influences trader profitability, leverage behavior, liquidation risk, and trading decisions.

The analysis follows a complete data science workflow: data loading, cleaning, feature engineering, merging, exploratory data analysis, visualization, machine learning, and business insight generation.

## Problem Statement

Crypto markets are strongly affected by investor psychology. During Fear periods, traders may panic-sell or reduce exposure. During Greed periods, traders may take more risk and enter larger positions. This project investigates whether such sentiment patterns are visible in real trader behavior and performance.

## Datasets

### Bitcoin Fear & Greed Index Dataset

This dataset contains daily sentiment information. Important fields include date, index value, and classification such as Fear, Neutral, Greed, Extreme Fear, or Extreme Greed.

### Hyperliquid Historical Trader Dataset

This dataset contains trade-level records from Hyperliquid. Important fields include account, symbol, execution price, size, side, timestamp, start position, event, closedPnL, and leverage.

## Methodology

### 1. Data Understanding

Both datasets are inspected for shape, data types, missing values, duplicate rows, and important columns. Numerical summaries are generated for trading-related variables.

### 2. Data Cleaning

Duplicate records are removed. Timestamp fields are converted into proper datetime format. Trade timestamps are normalized to daily dates so that each trade can be matched with the corresponding daily sentiment value.

### 3. Feature Engineering

Several new features are created:

- profitable: 1 if closedPnL is positive, otherwise 0
- abs_pnl: absolute profit or loss
- notional: execution price multiplied by trade size
- hour: trade execution hour
- leverage category: grouped leverage ranges
- sentiment bucket: Fear, Neutral, or Greed

### 4. Data Merging

The trader dataset is merged with the Fear & Greed dataset using date as the common key. This allows every trade to be analyzed under the sentiment condition of that day.

### 5. Exploratory Data Analysis

The EDA focuses on profitability, win rate, leverage risk, symbol-level performance, trader rankings, time trends, and correlation patterns.

### 6. Machine Learning

A Random Forest Classifier is trained to predict whether a trade will be profitable. The model uses trading and sentiment features such as leverage, side, symbol, size, execution price, notional value, and sentiment classification.

## Key Insights

### 1. Sentiment and Profitability

Trader profitability can vary across Fear, Neutral, and Greed market conditions. By grouping closedPnL by sentiment, the project identifies whether traders perform better during optimistic or pessimistic markets.

### 2. Win Rate Behavior

Win rate is calculated as the proportion of profitable trades. Comparing win rate across sentiment classes helps understand whether market sentiment improves or reduces the probability of success.

### 3. Leverage Risk

Leverage is one of the most important risk factors. Higher leverage may increase short-term gains but also increases loss magnitude and liquidation risk, especially during Fear periods.

### 4. Symbol-Level Performance

Different symbols may react differently to sentiment. BTC and ETH may show stronger alignment with general market psychology, while smaller altcoins may show more volatile or independent behavior.

### 5. Trader-Level Patterns

Trader ranking helps identify consistently profitable accounts and high-risk traders. This can support trader segmentation, risk monitoring, and strategy evaluation.

### 6. Time-Based Trading Patterns

Analyzing trade activity by date and hour can reveal periods of higher profitability, increased activity, or risk concentration.

## Machine Learning Summary

The Random Forest model predicts profitable versus non-profitable trades. The purpose of this model is not to create a production trading bot, but to test whether features like sentiment, leverage, side, and symbol contain predictive information.

Important evaluation metrics include accuracy, precision, recall, F1-score, ROC-AUC, and feature importance.

## Business Recommendations

1. Use market sentiment as a risk filter before entering trades.
2. Reduce leverage during Fear and Extreme Fear periods.
3. Monitor high-leverage traders closely because they carry higher liquidation risk.
4. Analyze BTC and ETH separately from smaller altcoins because their sentiment behavior may differ.
5. Use trader-level analytics to identify consistent performers and risky accounts.
6. Combine sentiment signals with technical indicators before making trading decisions.

## Limitations

- Fear & Greed Index is daily, while trades may happen minute-by-minute.
- Sentiment is not the only factor affecting trade profitability.
- Correlation does not prove causation.
- The ML model should be considered exploratory and not used directly for real trading without further validation.

## Conclusion

This project demonstrates how market sentiment can be combined with trading data to uncover meaningful behavioral and performance patterns. The analysis provides useful insights into profitability, leverage risk, trader psychology, and strategy design. It also shows how machine learning can be applied to predict trade outcomes using both market sentiment and trade-level features.
