<h3><pre>CodeCallback_OnPlayerShoot( <a href="">Player</a> player )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Called every time players shoot their weapon.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">Player</a> player</b>
<div>&emsp;The player who shot.</div>
</h4>

<br>
<h3>Example</h3>

```js
CodeCallback_OnPlayerShoot(ePlayer)
{	
	weapon = ePlayer getweaponslotinfo( ePlayer getweaponindex() ); // Get info about the weapon
	
	iprintln("[" + weapon["number"] + "] " + weapon["name"] + " - " + weapon["clip"] + "/" + weapon["reserve"]);
}
```