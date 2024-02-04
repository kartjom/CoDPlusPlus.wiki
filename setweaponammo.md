<h3><pre>setweaponammo( <a href="">int</a> weaponIndex, <a href="">int</a> clip, <a href="">int</a> reserve )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Sets the clip and reserve ammo for player's specific weapon.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">int</a> weaponIndex</b>
<div>&emsp;Index of the weapon.</div>
</h4>

<h4>
<b>2. <a href="">int</a> clip</b>
<div>&emsp;Amount of clip ammo to set.</div>
</h4>

<h4>
<b>3. <a href="">int</a> reserve</b>
<div>&emsp;Amount of reserve ammo to set.</div>
</h4>

<br>
<h3>Example</h3>

```js
ePlayer setweaponammo( getweaponindexbyname("thompson_mp"), 360, 420 ); // Sets clip ammo to 360 and reserve ammo to 420 for Thompson
```