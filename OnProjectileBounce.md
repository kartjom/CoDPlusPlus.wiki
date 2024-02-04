<h3><pre>CodeCallback_OnProjectileBounce( <a href="">Entity</a> projectile )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Called when projectiles like grenades and rockets bounce off a surface.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">Entity</a> projectile</b>
<div>&emsp;The projectile that bounced.</div>
</h4>

<br>
<h3>Example</h3>

```js
CodeCallback_OnProjectileBounce(eProjectile)
{
	weapondef = getweapondef( eProjectile getweaponindex() ); // Get info about the projectile (classname, etc.)
	owner = eProjectile getowner(); // Get owner of the entity (most often it's a player)

	iprintln("bounce: " + weapondef["name"] + " | owner_class: " + owner.classname);
}
```