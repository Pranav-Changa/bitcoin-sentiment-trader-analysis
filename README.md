# Bitcoin Market Sentiment and Trader Performance Analysis

## Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using two datasets:

1. Bitcoin Fear & Greed Index Dataset
2. Hyperliquid Historical Trader Data

The objective is to identify patterns between market sentiment and trading outcomes, uncover behavioral trends, and derive insights that can support smarter trading decisions.

---

## Dataset Description

### 1. Bitcoin Fear & Greed Index

Features:

* Date
* Sentiment Value (0–100)
* Classification

  * Extreme Fear
  * Fear
  * Neutral
  * Greed
  * Extreme Greed

### 2. Hyperliquid Historical Trader Data

Features:

* Account
* Coin
* Execution Price
* Size Tokens
* Size USD
* Side
* Direction
* Closed PnL
* Fee
* Timestamp

---

## Project Workflow

### Data Preprocessing

* Loaded both datasets using Pandas
* Converted timestamp columns to datetime format
* Extracted date information from trade timestamps
* Merged sentiment and trading datasets using date

### Exploratory Data Analysis

The following analyses were performed:

1. Sentiment Distribution Analysis
2. Average Closed PnL by Sentiment
3. Win Rate Analysis
4. Trading Volume Analysis
5. Long vs Short Position Analysis
6. PnL Distribution Analysis
7. Top Trader Performance Analysis
8. Sentiment Score vs Profitability Correlation

---

## Visualizations

The project includes multiple visualizations:

* Sentiment Distribution Count Plot
* Average PnL by Sentiment
* Win Rate by Sentiment
* Trading Volume by Sentiment
* Long vs Short Position Analysis
* PnL Distribution Boxplot
* Top 10 Traders by Total PnL
* Sentiment Score vs Closed PnL Scatter Plot

---

## Key Findings

* Market sentiment influences trader behavior and performance.
* Extreme Greed periods generally demonstrate stronger profitability compared to Fear-driven periods.
* Trading activity varies significantly across sentiment categories.
* Trader positioning behavior changes under different market conditions.
* A small group of traders contributes a significant portion of overall profits.
* Sentiment indicators can provide valuable context for risk management and decision-making.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

---

## Project Structure

```text
├── Pranav_Changa_Bitcoin_Sentiment_Analysis.ipynb
├── Pranav_Changa_Bitcoin_Sentiment_Report.pdf
├── README.md
└── requirements.txt
```

---

## Conclusion

This analysis demonstrates the impact of market sentiment on trading performance and behavior. By combining sentiment indicators with historical trading data, traders and analysts can gain deeper insights into market psychology and improve strategic decision-making.

---

### Author

Pranav Changa
