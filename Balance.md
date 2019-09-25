<div class="markdown-body">
          <h2>
<a id="user-content-post-placeOrder" class="anchor" href="#post-placeOrder" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api/users/walletBalance</h2>
<p><strong>Permission</strong></p>
<p>Trade APIs are private. When using trade APIs, you need to sign with email and password.</p>
<h3>
<a id="user-content-response-sample" class="anchor" href="#response-sample" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Response Sample</h3>
<p><strong>GET v1/users/walletBalance</strong></p>
<pre><code>
{
    "balance": {
        "_id": "5beace8cc0414765a4fe01cb",
        "wallet": {
            "BUXMT4HoldAmount": 0,
            "USDTHoldAmount": 0,
            "ETCHoldAmount": 0,
            "DASHHoldAmount": 0,
            "XMRHoldAmount": 0,
            "ZECHoldAmount": 0,
            "GBPHoldAmount": 0,
            "USDHoldAmount": 4367.4915,
            "EURHoldAmount": 0,
            "ETHHoldAmount": 0,
            "LTCHoldAmount": 0,
            "BTCHoldAmount": 2.2419428,
            "BUXHoldAmount": 70,
            "MT4USDHoldAmount": 0,
            "XRPHoldAmount": 0,
            "CEURHoldAmount": 0,
            "BCHHoldAmount": 0,
            "CEUR": 0,
            "ETC": 0,
            "MYRHoldAmount": 0,
            "MYR": 0,
            "DASH": 0,
            "USDT": 0,
            "XMR": 0,
            "ZEC": 0,
            "MT4USD": 0,
            "BUXMT4": 0,
            "BCH": 0,
            "XRP": 0,
            "BUX": 890.67804301,
            "GBP": 0,
            "USD": 6235.535528,
            "EUR": 100077.68544408,
            "ETH": 0,
            "LTC": 1,
            "BTC": 7.78358598
        }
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
