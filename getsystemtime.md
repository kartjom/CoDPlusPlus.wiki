<h3><pre>getsystemtime( <a href="">string</a>? format )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Formats current system time into the string.</p>
<p>Internally uses <b>std::put_time</b>. Follow this format: <a href="https://cplusplus.com/reference/iomanip/put_time/">https://cplusplus.com/reference/iomanip/put_time/</a></p>
<p>If <b>format</b> is not specified, returns Unix timestamp as integer.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">string</a>? format</b>
<div>&emsp;Format specifiers for the date.</div>
</h4>

<br>
<h2><a href="">Returns</a></h2>

<h4>
<b>1. <a href="">int</a> or <a href="">string</a></b>
<div>&emsp;Unix timestamp or formatted string</div>
</h4>

<br>
<h3>Example</h3>

```js
iprintln( getsystemtime() );
// e.g. prints: "1711102812"

iprintln( getsystemtime("%d.%m.%Y %H:%M:%S") );
// e.g. prints: "22.03.2024 11:21:26"
```