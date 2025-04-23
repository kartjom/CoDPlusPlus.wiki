<h3><pre>CodeCallback_OnPlayerVoteCall( <a href="">Player</a> player, <a href="">string</a> voteType, <a href="">string</a>[] params )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Called when player calls a new vote.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">Player</a> player</b>
<div>&emsp;The player that called the vote.</div>
</h4>

<h4>
<b>2. <a href="">string</a> voteType</b>
<div>&emsp;Type of the vote, e.g. map_restart, map_rotate.</div>
</h4>

<h4>
<b>3. <a href="">string</a>[] params</b>
<div>&emsp;Array of remaining parameters.</div>
</h4>

<br>
<h2><a href="">Returns</a></h2>
<h4>
<b>1. <a href="">bool</a> allow</b>
<div>&emsp;Return 'false' to reject the vote.</div>
</h4>

<br>
<h3>Example</h3>

```js
CodeCallback_OnPlayerVoteCall(ePlayer, sVoteType, aVoteInfo)
{
	if (sVoteType == "map_restart")
	{
		iprintln("Vote canceled");
		return false; // Vote will not happen
	}
}
```