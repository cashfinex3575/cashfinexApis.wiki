# Public API Endpoints
## Terminology
* `totalAmount=price*volume`,.

## Market Data endpoints
### Exchange information
```
GET https://api.cashfinex.com/api/currency/exchangeInfo
```
Current exchange trading rules and symbol information

**Parameters:**
NONE

**Response:**
```javascript
 "currencies": [
        {
            "currencyName": "Litecoin",
            "currencySymbol": "LTC",
            "minDepositAmt": 0.01,
            "maxDepositAmt": 100,
            "minWithdrawalAmt": 0.0001,
            "maxWithdrawalAmt": 500,
            "withdrawalFee": 0.25,
            "updated": "2018-11-09T11:37:01.048Z",
            "active": true,
            "created": "2017-12-19T12:20:21.725Z",
            "type": "Crypto",
            "decimalLimit": 8
        },
```

### Recent trades list
```
GET https://api.cashfinex.com/api/trades/latestTrades
```
Get recent trades (up to last 500).

**Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
pair | STRING | YES |
limit | INT | NO | Default 100; max 500.

**Response:**
```javascript
Example: https://api.cashfinex.com/api/trades/latestTrades?pair=BUX/EUR&limit=100

  "trades": [
               { "_id":"5be093197899d27ea51d77e5",   //TradeId
                 "amount":2e-8,
                 "price":0.28,
                 "totalAmount":5.6000000000000005e-9,
                 "type":"Trade",
                 "created":"2018-06-10T10:21:36.587Z",
                 "pair":"BUX/EUR"},...],"pagination":{"limit":2}},
```

### Recent orders list
```
GET https://api.cashfinex.com/api/orders/getLatestOrders
```
Get recent orders (up to last 500).

**Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
pair | STRING | NO |
limit | INT | NO | Default 1; max 500.

**Response:**
```javascript
Example: https://api.cashfinex.com/api/orders/getLatestOrders?pair=BUX/EUR&limit=1

  [
    {
      "_id":"5df579fdd6dc3326249a7345",
      "orderId":"1002615547",
      "type":"BUY",
      "pair":"BUX/EUR",
      "orderType":"Limit",
      "created":1576368637854,
      "amount":158.5207,
      "price":1.76016,
      "totalAmount":279.0218,
      "totalAmountWithFee":279.71935
    }
 ]
```

### order book
```
GET https://api.cashfinex.com/api/orders/getBidsAndAsks?pair=BTC/USD
```

**Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
pair | STRING | YES |
limit | INT | NO | Default 10 Valid limits:[10, 100]

**Response:**
```javascript
Example: /api/orders/getBidsAndAsks?pair=BTC/USD

{
  "asks": [
    [  
       8638.19,
       10.28380756
    ]
  ],
  "bids": [
    [
      8639.09,
      0.15522202
    ]
  ]
}
```

### 24hr ticker price change statistics
```
GET https://api.cashfinex.com/api/trades/tradeStats
```
24 hour rolling window price change statistics. **Careful** when accessing this with no `pair`.

**Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
pair | STRING | NO |

* If the pair is not sent, tickers for all pairs will be returned in a map.

**Response:**
```javascript
Example: /api/trades/tradeStats?pair=BTC/USDT

{
    "first": "27.84", // Price before 24 hours
    "Last": "26.87", // current price
    "high": "27.33", // high price
    "low": "26.75", // low price
    "amount": "4449349.207", // BTC
    "volume": "164679.4", // USD
    "count": 7368  // Trades executed count
}
```
OR
```javascript
Example: /api/trades/tradeStats

{
    "BTC/USDT": 
    {
       "first": "27.84", // Price before 24 hours
       "Last": "26.87", // current price
       "high": "27.33", // high price
       "low": "26.75", // low price
       "amount": "4449349.207", // BTC
       "volume": "164679.4", // USD
       "count": 7368  // Trades executed count
    },
    "BTC/BUX": 
    {
         "first": "27.84", // Price before 24 hours
         "Last": "26.87", // current price
         "high": "27.33", // high price
         "low": "26.75", // low price
         "amount": "4449349.207", // BTC
         "volume": "164679.4", // BUX
         "count": 7368  // Trades executed count
    },
    ...
}
```