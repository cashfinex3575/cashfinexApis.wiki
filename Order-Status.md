<div class="markdown-body">
          <h2>
<a id="user-content-post-placeOrder" class="anchor" href="#post-placeOrder" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api/orders/orderId</h2>
<p><strong>Permission</strong></p>
<p>Trade APIs are private. When using trade APIs, you need to sign with email and password.</p>
<h3>
<a id="user-content-response-sample" class="anchor" href="#response-sample" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Response Sample</h3>
<p><strong>GET v1/orders</strong></p>
<pre><code>
{
    "respCode": 200,
    "details": {
        "_id": "5d7bc1c2f5e38135a1f62e5e",
        "orderId": "1000015176",
        "amountDecimalLimit": 8,
        "status": "Pending",
        "emailid": "roja@yopmail.com",
        "userName": "roja p",
        "userId": "5beace8cc0414765a4fe01cb",
        "pair": "BTC/USD",
        "orderType": "Limit",
        "type": "SELL",
        "fromCurrency": "BTC",
        "toCurrency": "USD",
        "__v": 0,
        "createdBy": {
            "user": "5beace8cc0414765a4fe01cb"
        },
        "active": true,
        "isPackageBot": false,
        "isBot": false,
        "created": "2019-09-13T16:20:18.223Z",
        "fee": 0.25,
        "adminCharge": 0.05471954,
        "matchedOrders": [],
        "orders": [],
        "matchTotalTradeAmountWithFee": 0,
        "matchTotalTradeAmount": 0,
        "matchTradeAmount": 0,
        "newTotalAmountWithFee": 0,
        "newTotalAmount": 0,
        "newPrice": 0,
        "newAmount": 0,
        "tradeLeftAmount": 0.002,
        "amount": 0.002,
        "price": 10943.9085,
        "totalAmount": 21.887817,
        "totalAmountWithFee": 21.83309746
    }
}
</code></pre>
<h3>
<a id="user-content-error-code" class="anchor" href="#error-code" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Error Code</h3>
<ul>
<li>Did not use POST method</li>
</ul>
<pre><code>{
    "description":"Invalid Request Method.",
    "status":"error",
    "timestamp":1516801104095
}
</code></pre>