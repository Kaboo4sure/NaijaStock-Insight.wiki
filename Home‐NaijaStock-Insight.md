# NaijaStock Insight: Automated Weekly Stock Signal System for the Nigerian Stock Market

## Overview

**NaijaStock Insight** is an automated data pipeline designed to collect daily stock data from the Nigerian Stock Exchange (NGX), process it using statistical and machine learning techniques, and generate weekly BUY signals every Friday evening. These signals are based on a predicted 15–25% growth potential for the next trading week. This system utilizes Python, free APIs, SQLite, GitHub Actions, and Tableau Public to automate data collection, signal generation, and visualization.

---

## Project Goals

- **Automated Daily Data Collection**: Collects stock data from the NGX without human input.
- **Historical Stock Data Update**: Appends new stock data to a historical dataset.
- **Weekly Signal Generation**: Generates and delivers weekly trading signals every Friday at 6 PM WAT.
- **Data-Driven Metrics for Stock Selection**: Uses machine learning and statistical models to calculate key stock metrics.
- **Backtesting of Model Strategies**: Validates the performance of trading signals with historical data.
- **Dashboard for Visualization**: Provides real-time tracking and visualization of stock metrics and signals.

---

## System Architecture

The **NaijaStock Insight** system is divided into distinct layers that interact with one another, forming a cohesive data pipeline and visualization tool.

![image](https://github.com/user-attachments/assets/6402214f-ea5c-4502-b456-bc3521cd7944)

### Architecture Components

#### **Data Layer**
- **Data Collection**: Yahoo Finance API (`yfinance`) pulls historical and live data of Nigerian stocks.
- **Data Storage**: SQLite database stores the data; CSV files are also used for signal outputs.

#### **Processing Layer**
- **Signal Generation**: Python scripts compute various stock metrics like volatility, momentum, RSI, MACD, and backtesting performance.
- **Backtesting Engine**: Simulates trading strategies on historical data and tracks portfolio performance.

#### **Orchestration Layer**
- **Automation**: GitHub Actions is used to schedule and automate data collection and signal generation jobs.

#### **Presentation Layer**
- **Dashboard**: Visualizes the top 10 trading signals, stock performance, and backtest results using Tableau or Streamlit.
- **Notification Service**: Sends weekly trading signals through email or WhatsApp Bot.

---

## Tech Stack

- **Data Collection**: `yfinance` (for stock data)
- **Data Storage**: SQLite (lightweight database), CSV files
- **Analysis & Signal Generation**: Python (Pandas, NumPy, Scikit-learn, Statsmodels)
- **Automation**: GitHub Actions (for scheduling scripts)
- **Visualization**: Tableau Public or Streamlit
- **Version Control**: GitHub
- **Notification**: Email / WhatsApp Bot (optional)

---

## Features & Functionality

### Data Collection
The system automatically fetches stock data from Yahoo Finance API for a set of Nigerian stocks. This is done every weekday at 6 PM WAT using GitHub Actions.

#### **Key Metrics Calculated**
- **Volatility**: Measures the standard deviation of daily returns.
- **Momentum**: Calculates the percentage change in stock price over the past 7 trading days.
- **5-day Return**: Computes the return over the past 5 days.
- **RSI (Relative Strength Index)**: A technical momentum indicator.
- **MACD**: Moving Average Convergence Divergence, used to identify trends.
- **Volume Spike**: Compares the current day’s trading volume with the average.

### Signal Generation Logic
The top 10 stocks with the highest growth potential (15%–25% return) are selected based on the following criteria:
- **Momentum**: The stock shows a positive return over the past 5 days.
- **RSI**: The stock's RSI should be below 70 (not overbought).
- **MACD**: The MACD line should be crossing upward (bullish signal).
- **Volume Spike**: A significant increase in trading volume is required to indicate market interest.

### Backtesting Strategy
Historical data is used to backtest the performance of the signals. The system simulates buying the top 10 stocks and holding them for one week. The backtesting engine tracks the return on each stock and computes the average return across all selected stocks for each week.

---

## Automation Schedule

| Task                          | Tool/Platform               | Frequency              |
|-------------------------------|-----------------------------|------------------------|
| **Daily Data Update**          | GitHub Actions + Python     | Monday to Friday, 6 PM  |
| **Weekly Signal Generation**   | GitHub Actions + Python     | Every Friday, 6 PM      |
| **Dashboard Update**           | Tableau Public              | Automatic after every signal generation |

---

## System Workflow

### Step-by-Step Execution Plan

#### Phase 1: Setup (Week 1)
- Set up GitHub repository, SQLite, and Streamlit.
- Finalize the list of stock tickers from NGX.
- Set up daily data collection script and automate it using GitHub Actions.

#### Phase 2: Signal Engine (Week 2)
- Implement metrics calculation logic.
- Test signal generation with historical data.
- Create weekly signal generation and backtesting scripts.

#### Phase 3: Dashboard (Week 3)
- Create Tableau Dashboard and connect it to the updated data source.
- Publish the dashboard to Tableau Public.

#### Phase 4: Notification (Optional)
- Set up Email or WhatsApp Bot to send signals to users.

---

## Dashboard Design

The dashboard provides a user-friendly interface for tracking stock performance and signals. It contains the following key pages:
- **Top Weekly Picks**: Displays the top 10 stocks with expected gains.
- **Stock History Chart**: Visualizes stock price history and growth.
- **Signal Confidence**: Displays the confidence level of the signal.
- **Portfolio Tracker**: Tracks the backtest results and portfolio growth over time.

---

## Backtesting & Portfolio Management

- **Initial Capital**: ₦200,000
- **Allocation Strategy**: Allocate ₦20,000 per stock (10% of total capital per selected stock).
- **Weekly Rebalancing**: The portfolio is rebalanced every week based on the new signals.
- **Backtest Results**: The system tracks and visualizes the performance of the portfolio each week.

---

## Reliability & Fail-Safe Mechanisms

- **GitHub Actions Cron Jobs**: Automate the daily and weekly tasks, ensuring no manual intervention is required.
- **Error Logging**: All scripts log errors and successes to avoid silent failures.
- **Versioned Signal Files**: Historical signals are maintained for easy review.

---

## Final Deliverables

- **Live Dashboard**: Interactive dashboard for stock signals and performance tracking (Streamlit or Tableau).
- **Stocks.db**: A database that stores historical stock data.
- **Weekly_signals.csv**: A CSV file containing the top 10 weekly stock signals.
- **Backtesting Engine**: A Python module for backtesting stock signals and tracking portfolio growth.
- **Full Automation**: All processes are automated and require zero manual input.

---

## Future Enhancements

- **Sentiment Analysis**: Integrate sentiment analysis from Twitter or news sources to improve signal generation.
- **Advanced ML Models**: Incorporate advanced machine learning models such as XGBoost, LSTM, or ARIMA for better predictions.
- **Trade Automation**: Use Nigerian brokers' APIs (e.g., Meritrade, Chaka) to automate the execution of trades based on signals.
- **Mobile App**: Build a mobile-friendly app using Streamlit or React Native to deliver signals to users.

---

## References

- Yahoo Finance API for stock data
- GitHub Actions for task automation
- Python Libraries: Pandas, Numpy, Scikit-learn, Statsmodels for data analysis
- Tableau Public for data visualization
- SQLite for data storage

---

This documentation provides an overview of **NaijaStock Insight**, detailing its architecture, functionalities, technology stack, and future enhancements. This will serve as a foundational reference for developers, stakeholders, and collaborators.



