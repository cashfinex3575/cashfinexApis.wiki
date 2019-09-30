<div class="markdown-body">
          <h2>
<a id="user-content-post-Withdrawal" class="anchor" href="#post-Withdrawal" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /api/transactions</h2>
<p><strong>Permission</strong></p>
<p>Trade APIs are private. When using trade APIs, you need to sign with email and password.</p>
<p><strong>Parameters</strong></p>
<table>
<thead>
<tr>
<th align="left">parameter</th>
<th align="left">type</th>
<th align="left">mandatory</th>
<th align="left">value(s)</th>
<th align="left">remarks</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">amount</td>
<td align="left">number</td>
<td align="left">true</td>
<td align="left">1</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">currency</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left">BTC</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">address</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left">2MvbikeR3Y7Ezznqt7uqSQLf</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">type</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left">Withdrawal</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">paymentMethod</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left">upaycard</td>
<td align="left"></td>
</tr>
</tbody>
</table>
<h3>
<a id="user-content-response-sample" class="anchor" href="#response-sample" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Response Sample</h3>
<p><strong>POST v1/transactions</strong></p>
<pre><code>{
   respCode: 204,
   respMessage: "Transaction created successfully",
   address: "2MvbikeR3Y7Ezznqt7uqSQLfyeDbzeCDeUC",
   transactionId: "5d9207876ddb1e0ad36f15da"
}
</code></pre>
<h3>
<a id="user-content-error-code" class="anchor" href="#error-code" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Error Code</h3>
<ul>
<li>Did not use GET method</li>
</ul>
<pre><code>{
    "description":"Invalid Request Method.",
    "status":"error",
    "timestamp":1516801104095
}
</code></pre>
<ul>
<li>invalid Amount in wallet</li>
</ul>
<pre><code>{
   errorCode: "9001"
   errorMessage: "Do not have enough amount in your wallet."
}
</code></pre>
<ul>
<li>Trying to withdraw more than the limit</li>
</ul>
<pre><code>{
  errorCode: "9001"
  errorMessage: "Upaycard withdrawal week limit exceeded"
}
</code></pre>
<ul>
<li>Trying to withdraw other than limits</li>
</ul>
<pre><code>{
    errorCode: "9001"
    errorMessage: "Withdrawl amount should be in between 50 and 100"
}
</code></pre>