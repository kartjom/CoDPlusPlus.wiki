<h3><pre>http_get( <a href="">string</a> host, <a href="">string</a> endpoint )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>
<div>Launches an asynchronous <b>GET</b> request to a HTTP(s) server.</div>
<div>This operation is blocking and should be used together with <a href="await">await</a> on a separate thread.</div>
</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">string</a> host</b>
<div>&emsp;Host name of the server.</div>
</h4>

<h4>
<b>2. <a href="">string</a> endpoint</b>
<div>&emsp;Endpoint with query params.</div>
</h4>

<br>
<h2><a href="">Returns</a></h2>
<h4>
<b>1. <a href="">array</a>[ ]</b>
<div>&emsp;Available keys: </div>
<div>&emsp;</div>
<div>&emsp;• pending</div>
<div>&emsp;• status</div>
<div>&emsp;• body</div>
</h4>

<br>
<h3>Example</h3>

```js
do_async_http_request(host, endpoint)
{
	handle = http_get(host, endpoint); // At this point the request has started
	
	while( await(handle)["pending"] ) wait 0.1; // Awaiting completion of the task
	
	result = await(handle); // Obtain the result
	iprintln("[" + result["status"] + "] - " + result["body"]); // Print request status and body
}

CodeCallback_OnPlayerSay(ePlayer, sText, iMode, bConsole)
{
	if (sText == "http")
	{
		thread do_async_http_request("https://someimportantwebsite.com", "/?num=5"); // http_get is blocking, so start new thread
	}
}
```