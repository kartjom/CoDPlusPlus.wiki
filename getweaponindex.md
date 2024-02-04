<h3><pre>getweaponindex()</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Returns index of the player's active weapon.</p>
<br>

<h2><a href="">Returns</a></h2>
<h4>
<b>1. <a href="">int</a></b>
<div>&emsp;Weapon index.</div>
</h4>

<br>
<h3>Example</h3>

```js
weapon = ePlayer getweaponslotinfo( ePlayer getweaponindex() );
iprintln( weapon["name"] );
```