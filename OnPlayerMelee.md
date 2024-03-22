<h3><pre>CodeCallback_OnPlayerMelee( <a href="">Player</a> player, <a href="">Entity</a>? target )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Called every time players melee attack.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">Player</a> player</b>
<div>&emsp;The player who melee attacked.</div>
</h4>

<h4>
<b>2. <a href="">Entity</a>? target</b>
<div>&emsp;Target that was hit during raycast. If none, will be undefined.</div>
</h4>

<br>
<h3>Example</h3>

```js
CodeCallback_OnPlayerMelee(ePlayer, eTarget)
{
	weapon = ePlayer getweaponslotinfo( ePlayer getweaponindex() ); // Get info about the weapon

	iprintln("melee: " + ePlayer.name + " | " + weapon["name"]);
}
```