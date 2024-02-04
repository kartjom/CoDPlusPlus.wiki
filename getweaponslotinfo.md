<h3><pre>getweaponslotinfo( <a href="">int</a> index )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Returns info about the weapon slot.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">int</a> index</b>
<div>&emsp;Index of the weapon.</div>
</h4>

<br>
<h2><a href="">Returns</a></h2>
<h4>
<b>1. <a href="">array</a>[ ]</b>
<div>&emsp;Available keys: </div>
<div>&emsp;</div>
<div>&emsp;• number</div>
<div>&emsp;• name</div>
<div>&emsp;• clip</div>
<div>&emsp;• reserve</div>
</h4>

<br>
<h3>Example</h3>

```js
weapon = ePlayer getweaponslotinfo( ePlayer getweaponindex() );
iprintln("[" + weapon["number"] + "] " + weapon["name"] + " - " + weapon["clip"] + "/" + weapon["reserve"]);
```