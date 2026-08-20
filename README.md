# Apple (AAPL) Stock Market Analysis Using Python

## 📌 Project Overview

This project analyzes Apple Inc. (AAPL) historical stock performance using Python. The analysis covers stock price movements, daily returns, moving averages, volatility, trading volume, and monthly performance.

The goal is to identify important trends and provide meaningful insights into Apple's stock performance over time.

## 🎯 Objectives

The key objectives of this project were to:

- Analyze Apple's historical stock prices.
- Examine daily price and percentage changes.
- Calculate 7-day and 30-day moving averages.
- Measure 30-day stock price volatility.
- Analyze monthly stock returns.
- Examine trading volume.
- Identify the best and worst monthly performances.
- Generate key performance statistics and insights.

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- yfinance
- Jupyter Notebook
- VS Code

## 📊 Dataset

Historical Apple stock market data was retrieved using the `yfinance` Python library.

**Ticker:** AAPL  
**Period:** January 2015 – August 2026  
**Trading Days:** 2,923

The dataset contains:

- Open Price
- High Price
- Low Price
- Close Price
- Trading Volume

## 🔍 Analysis Performed

### 1. Stock Price Analysis

The historical closing prices were analyzed to understand Apple's long-term price movement.

### 2. Daily Returns

Daily price changes and percentage changes were calculated to examine short-term stock performance.

### 3. Moving Averages

Two moving averages were calculated:

- 7-day moving average
- 30-day moving average

These were used to identify short-term and medium-term price trends.

### 4. Volatility Analysis

A 30-day rolling volatility measure was calculated using daily percentage changes to examine fluctuations in Apple's stock performance.

### 5. Monthly Returns

Monthly percentage returns were calculated to identify periods of strong and weak performance.

## 📈 Key Performance Statistics

| Metric | Result |
|---|---:|
| Highest Closing Price | $339.79 |
| Lowest Closing Price | $20.55 |
| Average Closing Price | $115.51 |
| Highest Trading Volume | 648,825,200 |
| Average Trading Volume | 108,144,245 |
| Best Monthly Return | 21.66% |
| Best Month | August 2020 |
| Worst Monthly Return | -18.12% |
| Worst Month | November 2018 |
| Average Daily Return | 0.10% |

## 💡 Key Insights

1. Apple recorded a highest closing price of **$339.79** during the analysis period.
2. The lowest closing price recorded was **$20.55**.
3. The average closing price over the period was **$115.51**.
4. The strongest monthly performance was **21.66% in August 2020**.
5. The weakest monthly performance was **-18.12% in November 2018**.
6. The average daily return was approximately **0.10%**.
7. The moving average analysis provides insight into short-term and medium-term price trends.
8. The volatility analysis shows how the level of price fluctuations changed over time.

## 📊 Visualizations

The project includes visualizations showing:

- AAPL historical closing price
- Moving average trends
- Daily returns and volatility
- Monthly stock performance

## 📁 Project Structure

```text
AAPL_Stock_Analysis/
│
├── AAPL_Stock_Analysis.ipynb
├── README.md
└── visuals/
