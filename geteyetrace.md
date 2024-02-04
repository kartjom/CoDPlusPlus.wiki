<h3><pre>geteyetrace( <a href="">float</a> range, <a href="">float</a> spread )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Returns an array with information of what the player is looking at. Identical to <b>bullettrace</b> but directly from player's perspective.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">float</a> range</b>
<div>&emsp;Maximum range of the trace.</div>
</h4>

<h4>
<b>2. <a href="">float</a> spread</b>
<div>&emsp;Spread of the trace.</div>
</h4>

<br>
<h2><a href="">Returns</a></h2>
<h4>
<b>1. <a href="">array</a>[ ]</b>
<div>&emsp;Available keys: </div>
<div>&emsp;</div>
<div>&emsp;• fraction</div>
<div>&emsp;• position</div>
<div>&emsp;• entity</div>
<div>&emsp;• normal</div>
<div>&emsp;• surfacetype</div>
</h4>

<br>
<h3>Example</h3>

```js
trace = ePlayer GetEyeTrace(10000, 0);
		
iprintln(trace["fraction"]);
iprintln(trace["position"] + " " + trace["normal"]);
iprintln(trace["surfacetype"]);
```