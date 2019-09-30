<div class="markdown-body">
          <h2>
<a id="user-content-post-" class="anchor" href="#Get-userOpenOrders" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api/orders/userOpenOrders</h2>
<p><strong>Permission</strong></p>
<p>Trade APIs are private. When using trade APIs, you need to sign with email and password.</p>
<h3>
<a id="user-content-response-sample" class="anchor" href="#response-sample" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Response Sample</h3>
<p><strong>POST v1/orders/userOpenOrders</strong></p>
<pre><code>

{
  respCode: 200,
  respMessage: "Records found successfully",
  details:
     [{
         active: true,
         adminCharge: 0.2,
         amount: 0.02,
         created: "2018-11-13T13:18:19.694Z",
         createdBy: {user: "5beace8cc0414765a4fe01cb"},
         fee: 0.25,
         fromCurrency: "BTC",
         isBot: false,
         isPackageBot: false,
         matchTotalTradeAmount: 0,
         matchTotalTradeAmountWithFee: 0,
         matchTradeAmount: 0,
         matchedOrders: [],
         newAmount: 0,
         newPrice: 0,
         newTotalAmount: 0,
         newTotalAmountWithFee: 0,
         orderId: "1000004135",
         orderType: "Limit",
         orders: [],
         pair: "BTC/USD",
         price: 4000,
         status: "Pending",
         toCurrency: "USD",
         totalAmount: 80,
         totalAmountWithFee: 80.2,
         tradeLeftAmount: 0.02,
         type: "SELL",
         userId: "5beace8cc0414765a4fe01cb",
         userName: "roja p",
         _id: "5beacf1bc0414765a4fe22a9",
    }]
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
<ul>
<li>Trying to get open order but orders not available in the system giving below error</li>
</ul>
<pre><code>
{
  errorCode: "9001", 
  errorMessage: "Records not found"
}
</code></pre>