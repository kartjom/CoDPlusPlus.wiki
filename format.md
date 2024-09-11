<h3><pre>format( <a href="">string</a> format, ... )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Formats specified values into the string.</p>
<p>Internally uses <a href="https://github.com/fmtlib/fmt">{fmt}</a> library. Follow this format: <a href="https://fmt.dev/latest/index.html">https://fmt.dev/latest/index.html</a></p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">string</a> format</b>
<div>&emsp;The string to be formatted.</div>
</h4>

<h4>
<b>2. <a href="">vararg</a> formatParameters</b>
<div>&emsp;Values to be formatted into the string.</div>
</h4>

<br>
<h2><a href="">Returns</a></h2>

<h4>
<b>1. <a href="">string</a></b>
<div>&emsp;The formatted string</div>
</h4>

<br>
<h3>Example</h3>

```js
iprintln( format("{}, {}!", "Hello", "world") );
// prints "Hello, world!"

format("{} {} {} {:.4f} {} {} {}", undef, "str", (1, 2, 3), 13.84, 360, ePlayer, ::my_custom_function);
// e.g result: "undefined str (1.00 2.00 3.00) 13.8400 360 kartjom <function 505>"
```