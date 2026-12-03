# 8.1 What is Algorithmic Trading?

Algorithmic Trading (Algo Trading) is the process of using computer programs and predefined rules to analyse financial markets and execute trading operations.

Instead of manually analysing stocks and placing orders, software performs these operations based on programmed logic.

### Example

Suppose you want to buy a stock whenever:

1. Its 20-day moving average crosses above its 50-day moving average.
2. Trading volume is higher than its average volume.
3. The stock belongs to the NSE equity segment.

You can write a program that:

- Retrieves market data.
- Calculates moving averages.
- Checks trading volume.
- Evaluates the conditions.
- Generates a buy signal.
- Places an order through a broker API, subject to configured controls.

This is an example of algorithmic trading.

### How Does an Algo Trading System Work?

```
         MARKET DATA
              |
              v
       DATA PROCESSING
              |
              v
     INDICATOR CALCULATION
              |
              v
       STRATEGY ENGINE
              |
              v
      CONDITION EVALUATION
              |
              v
        SIGNAL GENERATION
              |
              v
        RISK MANAGEMENT
              |
              v
       ORDER MANAGEMENT
              |
              v
          BROKER API
              |
              v
       ORDER EXECUTION
```

### Important Components

|Component|Responsibility|
|---|---|
|Market Data|Retrieves market information|
|Data Processing|Prepares market data|
|Indicator Engine|Calculates technical indicators|
|Strategy Engine|Evaluates trading rules|
|Signal Generation|Produces BUY, SELL or HOLD signals|
|Risk Management|Applies position and loss limits|
|Order Management|Handles order placement and tracking|
|Broker API|Communicates with broker infrastructure|

### Types of Algorithmic Trading

A few common categories:

|Type|Description|
|---|---|
|Trend Following|Trades based on market trends|
|Momentum Trading|Trades based on price momentum|
|Mean Reversion|Attempts to benefit from prices reverting towards an average|
|Arbitrage|Attempts to exploit price differences between related markets or instruments|
|High-Frequency Trading|Executes a large number of trades at very high speeds|

You only need a basic understanding of these categories for now.

---

# 8.2 Trading Strategies, Automation and Backtesting

### A. What is a Trading Strategy?

A trading strategy is a predefined set of rules that determines when to enter, exit or manage a trading position.

Example:

Consider a simple moving-average strategy.

**Entry Condition:**

- 20-day SMA crosses above 50-day SMA.

**Exit Condition:**

- 20-day SMA crosses below 50-day SMA.

The software continuously evaluates these conditions and generates trading signals.

A strategy should also define position sizing, risk limits and execution rules.

### B. What is Backtesting?

Backtesting is the process of evaluating a trading strategy using historical market data.

Instead of deploying a strategy directly in the live market, you simulate how it would have performed historically.

Example:

You develop a moving-average strategy and test it using historical NIFTY data from the previous five years.

The backtesting engine evaluates:

- Historical entry signals.
- Historical exit signals.
- Simulated trade results.
- Profit and loss.
- Drawdowns.
- Win rate.

### Important Backtesting Terminology

|Term|Meaning|
|---|---|
|P&L|Profit and Loss|
|Win Rate|Percentage of profitable trades|
|Drawdown|Decline from a previous portfolio or strategy peak|
|Slippage|Difference between expected and actual execution price|
|Brokerage|Fee charged by the broker|
|Transaction Costs|Costs associated with executing trades|
|Backtesting|Testing a strategy against historical data|
|Paper Trading|Simulating trades without using real money|

**Important:** A profitable backtest does not guarantee future profitability. Backtests must account for realistic execution assumptions, transaction costs and potential overfitting.

### C. Paper Trading

Paper trading allows you to test a trading strategy in simulated market conditions without risking actual capital.

For example:

Your strategy generates a buy signal for Reliance at ₹1,450.

Instead of placing a real order, your application records a simulated purchase.

You can subsequently monitor its hypothetical performance.

Paper trading is useful for testing strategy logic and order workflows, although simulated execution may differ from live market execution.

### D. Live Algorithmic Trading

Once a strategy has been developed and tested, it can be connected to a broker API to execute real orders.

A simplified workflow:

```
      STRATEGY DEVELOPMENT
                |
                v
            BACKTESTING
                |
                v
           PAPER TRADING
                |
                v
         RISK VALIDATION
                |
                v
          BROKER INTEGRATION
                |
                v
          LIVE EXECUTION
```

In India, automated trading through broker APIs must comply with applicable SEBI and exchange requirements. These requirements should be considered during system design, not added as an afterthought.

---
