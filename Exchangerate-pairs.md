# Public API Endpoints

## Market Data endpoints
### Exchange information
```
GET https://api.cashfinex.com/api/exchangerates/pairs
```
Current exachange rate pairs with active

**Parameters:**
NONE

**Response:**
```javascript
 "exchangerates": [
        {
             "fee": 0.2,
            "pair": "BUX/LTC",
            "sellRate": 0.055046,
            "buyRate": 0.05503,
            "fromCurrency": "BUX",
            "toCurrency": "LTC",
            "minimum": 0.002,
            "maximum": 100000,
            "minAmount": 10,
            "maxAmount": 200,
            "minVariationPercentage": 10,
            "maxVariationPercentage": 10,
            "totalAmountLimit": "enabled",
            "amountLimit": "enabled",
            "priceLimit": "enabled",
            "__v": 0,
            "updated": "2018-11-10T16:05:17.065Z",
            "active": true,
            "created": "2018-11-09T06:54:46.000Z",
            "type": "local"
        },
```
