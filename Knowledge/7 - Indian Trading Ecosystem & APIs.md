# 7.1 What is a Stock Broker API?

An API (Application Programming Interface) allows two software applications to communicate with each other.

A stock broker API allows developers to interact programmatically with a broker's trading infrastructure.

Instead of manually opening a broker's application and placing orders, you can write software that performs these operations.

### Example

Suppose you have an application written in Python.

You want to:

- Retrieve the current price of Reliance.
- Get historical price data.
- Check your account balance.
- Place a buy order.
- Check your order status.
- Retrieve your holdings.

You can perform these operations using your broker's API, provided the broker supports them.

### Popular Indian Brokers Offering APIs

|Broker|API Offering|
|---|---|
|Zerodha|Kite Connect|
|Upstox|Upstox API|
|Angel One|SmartAPI|
|Dhan|DhanHQ API|
|Fyers|Fyers API|

Official documentation:

- [Zerodha Kite Connect](https://kite.trade/docs/connect/v3/)
- [Upstox Developer API](https://upstox.com/developer/api-documentation/)
- [Angel One SmartAPI](https://smartapi.angelone.in/docs)
- [DhanHQ API](https://dhanhq.co/docs/v2/)
- [Fyers API](https://myapi.fyers.in/docsv3)

### What Can You Do With Broker APIs?

Common API capabilities include:

|Functionality|Description|
|---|---|
|Authentication|Authenticate your application|
|Market Quotes|Retrieve current market prices|
|Historical Data|Retrieve historical OHLC data|
|Live Data|Receive streaming market updates|
|Order Placement|Place buy and sell orders|
|Order Modification|Modify eligible pending orders|
|Order Cancellation|Cancel eligible pending orders|
|Order Book|Retrieve order information|
|Trade Book|Retrieve executed trades|
|Holdings|Retrieve delivery holdings|
|Positions|Retrieve current trading positions|
|Funds|Retrieve available account funds|

**Important:** API functionality varies between brokers.

---

# 7.2 Market Data APIs vs Trading APIs

This is an important distinction.

Most broker APIs provide two broad categories of functionality.

## A. Market Data APIs

Market data APIs provide information about the financial markets.

They allow applications to retrieve:

- Last Traded Price (LTP).
- Open, High, Low and Close.
- Trading Volume.
- Historical candles.
- Bid and Ask prices.
- Market Depth.

Example:

You want to retrieve Reliance's current market price.

Your application sends a request:

```
GET /market-quote
```

The broker API might return:

```json
{
  "symbol": "RELIANCE",
  "exchange": "NSE",
  "last_price": 1450.50,
  "volume": 250000,
  "open": 1440.00,
  "high": 1460.00,
  "low": 1435.00
}
```

This is an illustrative response, not a specific broker's API schema.

Your application can then use this information to calculate indicators, generate charts or evaluate screening conditions.

## B. Trading APIs

Trading APIs allow applications to interact with the broker's order-management functionality.

Typical operations include:

- Place orders.
- Modify orders.
- Cancel orders.
- Retrieve order status.
- Retrieve positions.
- Retrieve holdings.

Example:

Your application wants to purchase 10 shares of Reliance.

It sends an order request:

```json
{
  "symbol": "RELIANCE",
  "exchange": "NSE",
  "transaction_type": "BUY",
  "quantity": 10,
  "order_type": "MARKET",
  "product": "CNC"
}
```

The broker processes the request and returns an order acknowledgement or error.

The acknowledgement does not necessarily mean that the trade has been executed.

You must subsequently check the order status.

### Comparison

|Market Data API|Trading API|
|---|---|
|Retrieves market information|Executes trading operations|
|Provides price and volume|Places buy/sell orders|
|Provides historical candles|Modifies/cancels orders|
|Used for analysis|Used for trade execution|

**Remember:** Market data tells your application what's happening in the market. Trading APIs allow your application to interact with the market through a broker.

---

# 7.3 Broker Integrations, Authentication and WebSockets

Now let's understand three important technical concepts.

## A. API Authentication

Before accessing a broker's API, your application must authenticate itself.

Authentication establishes that the API request is associated with an authorised user or application.

Different brokers use different authentication mechanisms.

A typical authentication flow looks like this:

```
       USER
         |
         v
   BROKER LOGIN
         |
         v
  AUTHENTICATION
         |
         v
  ACCESS TOKEN
         |
         v
   API REQUESTS
         |
         v
    BROKER API
```

### What is an Access Token?

An access token is a credential used to authenticate API requests.

For example:

```
GET /portfolio/holdings
Authorization: Bearer ACCESS_TOKEN
```

The broker validates the token before processing the request.

Some important considerations:

- Tokens may expire.
- Some brokers require periodic reauthentication.
- Tokens must be stored securely.
- Never expose API credentials in frontend code or public repositories.

The exact authentication flow depends on the broker.

## B. REST APIs

REST APIs are commonly used for request-response interactions.

For example:

You send a request to retrieve your holdings.

The broker processes it and returns a response.

```
       YOUR APPLICATION
              |
              |
         HTTP REQUEST
              |
              v
         BROKER API
              |
              |
        PROCESS REQUEST
              |
              v
         HTTP RESPONSE
              |
              v
       YOUR APPLICATION
```

Common HTTP methods:

|Method|Purpose|
|---|---|
|GET|Retrieve information|
|POST|Create or submit information|
|PUT|Replace or update information|
|PATCH|Partially update information|
|DELETE|Delete or cancel a resource, depending on API design|

Examples of REST API operations:

- GET: Retrieve holdings.
- POST: Place an order.
- DELETE: Cancel an order.

The actual HTTP methods and endpoint structures depend on the broker.

## C. WebSockets

WebSockets provide a persistent, bidirectional communication connection between two systems.

They are particularly useful for receiving live market updates.

Imagine you want to monitor Reliance's price continuously.

Using ordinary REST requests, your application would repeatedly request the latest price.

For example:

```
Request price
     |
Wait for response
     |
Request price again
     |
Wait for response
     |
Request price again
```

This is polling.

With WebSockets, your application establishes a persistent connection.

```
       YOUR APPLICATION
              |
              |
       WEBSOCKET CONNECTION
              |
              v
          BROKER API
              |
              |
       LIVE MARKET UPDATES
              |
              v
       YOUR APPLICATION
```

The broker can push market updates through the connection as they become available.

Example of an illustrative market-data message:

```json
{
  "symbol": "RELIANCE",
  "last_price": 1450.50,
  "volume": 250000,
  "timestamp": "2026-12-02T10:30:00"
}
```

### REST vs WebSockets

|Feature|REST API|WebSocket|
|---|---|---|
|Communication|Request-response|Persistent connection|
|Connection|Typically individual HTTP requests|Persistent connection|
|Data Flow|Client requests data|Server can push updates|
|Common Usage|Orders, holdings, historical data|Live market prices|
|Communication|Primarily client-initiated|Bidirectional|

Not every broker exposes every functionality through the same protocol.

---

# Chapter 7: Quick Revision

|Concept|Meaning|
|---|---|
|Broker API|Interface for interacting with broker infrastructure|
|Market Data API|Retrieves financial market information|
|Trading API|Performs trading operations|
|Authentication|Verifies authorised API access|
|Access Token|Credential used for API authentication|
|REST API|Request-response communication interface|
|WebSocket|Persistent bidirectional communication|
|Polling|Repeatedly requesting updated information|
|Order Placement|Submitting a buy or sell order|
|Order Acknowledgement|Broker's response acknowledging an order request|

## Developer Perspective: How Everything Connects

Consider a basic automated trading application:

```
             YOUR APPLICATION
                     |
           +---------+---------+
           |                   |
           v                   v
      MARKET DATA          TRADING API
           |                   |
           v                   v
      PRICE DATA          ORDER PLACEMENT
           |                   |
           v                   v
      INDICATORS           BROKER SYSTEM
           |
           v
      STRATEGY LOGIC
           |
           v
       BUY / SELL
           |
           +-------------------+
```

A real implementation also needs order-status reconciliation, risk controls, error handling, logging and compliance checks.

---

