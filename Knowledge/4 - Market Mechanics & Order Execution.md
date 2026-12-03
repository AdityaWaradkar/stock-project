# 4.1 Market Orders vs Limit Orders

When you want to buy or sell a stock, you place an order through your broker.

There are different types of orders, each specifying how the trade should be executed.

### A. Market Order

A market order instructs the broker to execute your order immediately at the best available market price.

Example:

Suppose Infosys has the following available sell orders:

|Seller|Price|Quantity|
|---|--:|--:|
|Seller A|₹1,500|100|
|Seller B|₹1,502|200|
|Seller C|₹1,505|300|

You place a market buy order for 100 shares.

The exchange matches your order with Seller A at ₹1,500.

Your purchase:

100 × ₹1,500 = ₹1,50,000.

**Important:** A market order prioritizes execution, not price certainty. In volatile or illiquid markets, the actual execution price can differ from the displayed price.

### B. Limit Order

A limit order allows you to specify the maximum price you're willing to pay when buying or the minimum price you're willing to accept when selling.

Example:

Infosys is trading at ₹1,500.

You want to purchase 100 shares, but only at ₹1,490 or lower.

You place a limit buy order at ₹1,490.

Possible outcomes:

- If a seller is available at ₹1,490 or lower, your order may execute.
- If no suitable seller is available, your order remains pending.
- If the order expires or is cancelled, it will not execute.

### Comparison

|Feature|Market Order|Limit Order|
|---|---|---|
|Price specified|No fixed limit price|Yes|
|Execution priority|Execution at available prices|Only at specified price or better|
|Price certainty|No|Yes, subject to execution|
|Execution guarantee|No absolute guarantee|No|
|Common use|Immediate execution|Price-controlled execution|

---

# 4.2 Stop-Loss Orders and Trigger Prices

A stop-loss is an order mechanism used to limit potential losses.

Suppose you purchase Reliance shares at ₹1,000.

You don't want to hold them if the price falls below ₹950.

You can place a stop-loss order.

### A. Stop-Loss Market (SL-M)

You specify a trigger price.

When the market reaches the trigger, a market order is generated.

Example:

- Purchase price: ₹1,000.
- Trigger price: ₹950.

When the trigger condition is met, a market sell order is generated.

The actual execution price may be below ₹950 if the market moves quickly.

**Note:** SL-M availability depends on the broker and exchange rules. In Indian equity markets, brokers may restrict certain stop-loss market orders.

### B. Stop-Loss Limit (SL)

You specify both a trigger price and a limit price.

Example:

- Trigger price: ₹950.
- Limit price: ₹945.

When the trigger is reached, a limit sell order at ₹945 is placed.

This means the order can execute at ₹945 or higher, but it may remain unexecuted if the market moves below your limit.

### Comparison

|Feature|SL-M|SL|
|---|---|---|
|Trigger Price|Required|Required|
|Limit Price|Not specified|Required|
|Execution|Market order after trigger|Limit order after trigger|
|Price Control|No|Yes|
|Execution Risk|Slippage|May remain unexecuted|

### C. Trigger Price

A trigger price is the price level at which a conditional order becomes active.

For example:

```
Current Stock Price: ₹1,000

Stop-Loss Trigger: ₹950

Market reaches ₹950
        |
        v
Trigger Condition Met
        |
        v
Stop-Loss Order Activated
        |
        v
Order Sent for Execution
```

Understanding trigger prices is particularly important when working with broker APIs.

---

# 4.3 Bid Price, Ask Price and Spread

These three concepts explain how buyers and sellers interact in a stock market.

### A. Bid Price

The bid price is the highest price a buyer is currently willing to pay.

### B. Ask Price

The ask price is the lowest price a seller is currently willing to accept.

### Example

Suppose a stock has the following order book:

|Type|Price|Quantity|
|---|--:|--:|
|Best Ask|₹101|500|
|Ask|₹102|300|
|Ask|₹103|200|
|Best Bid|₹100|400|
|Bid|₹99|600|
|Bid|₹98|800|

Here:

- Best Bid = ₹100.
- Best Ask = ₹101.

### C. Bid-Ask Spread

The difference between the best ask and best bid is called the bid-ask spread.

Formula:

`Spread = Best Ask − Best Bid`

In our example:

₹101 − ₹100 = ₹1.

A narrower spread generally indicates lower immediate trading costs and often better liquidity.

### D. Order Book

An order book contains outstanding buy and sell orders waiting to be matched.

It generally displays:

- Bid prices.
- Bid quantities.
- Ask prices.
- Ask quantities.

Simplified representation:

```
          SELL ORDERS
       ------------------
         ₹103   200 Qty
         ₹102   300 Qty
         ₹101   500 Qty
       ------------------
         ₹100   400 Qty
          ₹99   600 Qty
          ₹98   800 Qty
       ------------------
          BUY ORDERS
```

The highest bid and lowest ask are the best available prices.

**Developer relevance:** Market-data APIs frequently provide order-book information, quotes and bid-ask data.

---

# 4.4 Trading Volume, Liquidity and Order Matching

### A. Trading Volume

Trading volume represents the number of shares or contracts traded during a particular period.

Example:

Suppose 10,000 shares of Infosys are traded during one trading session.

The trading volume is 10,000 shares.

Volume helps traders understand market activity.

Higher volume generally indicates greater trading activity.

### B. Liquidity

Liquidity describes how easily an asset can be bought or sold without significantly affecting its market price.

Consider two stocks:

|Feature|Stock A|Stock B|
|---|---|---|
|Trading Volume|10 lakh shares|1,000 shares|
|Bid-Ask Spread|₹0.10|₹5|
|Liquidity|Generally higher|Generally lower|

Stock A is likely easier to trade because it has more trading activity and a narrower spread.

However, volume alone does not determine liquidity. Order-book depth and market conditions also matter.

### C. Order Matching

Stock exchanges use electronic matching engines to match compatible buy and sell orders.

Consider this example:

**Existing Sell Order:**

- Quantity: 100 shares.
- Price: ₹500.

**New Buy Order:**

- Quantity: 100 shares.
- Price: ₹500.

The orders are compatible.

The exchange matches them and executes the trade.

### How Does Price-Time Priority Work?

In a typical exchange order book, orders are prioritised based on:

1. Price priority.
2. Time priority.

For example, consider two buy orders:

|Order|Price|Arrival Time|
|---|--:|---|
|A|₹500|10:00:01|
|B|₹501|10:00:02|

Order B has higher price priority because it offers a higher buying price.

Now consider:

|Order|Price|Arrival Time|
|---|--:|---|
|A|₹500|10:00:01|
|B|₹500|10:00:03|

Order A has priority because it arrived earlier.

This is a simplified explanation of price-time priority.

---

# Chapter 4: Quick Revision

|Concept|Meaning|
|---|---|
|Market Order|Order executed at available market prices|
|Limit Order|Order with a specified price limit|
|Stop-Loss|Order mechanism intended to limit losses|
|Trigger Price|Price that activates a conditional order|
|Bid Price|Highest available buying price|
|Ask Price|Lowest available selling price|
|Spread|Difference between best ask and best bid|
|Order Book|Collection of outstanding buy and sell orders|
|Trading Volume|Quantity of securities traded|
|Liquidity|Ease of buying or selling an asset|
|Order Matching|Process of matching compatible buy and sell orders|
|Slippage|Difference between expected and actual execution price|

---

## Developer Perspective: Why This Chapter Matters

When you eventually work with OpenAlgo and broker APIs, you'll encounter parameters and responses such as:

```JSON
{
  "symbol": "RELIANCE",
  "exchange": "NSE",
  "transaction_type": "BUY",
  "quantity": 10,
  "order_type": "LIMIT",
  "price": 1000,
  "trigger_price": 0,
  "product": "CNC"
}
```

This is an illustrative order payload, not a guaranteed schema for any particular broker.

You should now understand what these parameters represent:

- `symbol`: Instrument being traded.
- `exchange`: Exchange where the instrument is traded.
- `transaction_type`: BUY or SELL.
- `quantity`: Number of shares or contracts.
- `order_type`: MARKET, LIMIT, etc.
- `price`: Specified limit price.
- `trigger_price`: Conditional order activation price.
- `product`: Trading product category.

These concepts will make understanding trading APIs considerably easier.

---

