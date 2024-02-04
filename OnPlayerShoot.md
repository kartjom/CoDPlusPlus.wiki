<h3><pre>CodeCallback_OnPlayerInactivity( <a href="">Player</a> player )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Called when player is about to be kicked for inactivity. This only works when <b>g_inactivity</b> is properly set.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b><span>1. <a href="">Player</a> player</span></b>
<div>&emsp;The player to be kicked.</div>
</h4>

<br>
<h2><a href="">Returns</a></h2>

<h4>
<b><span>1. <a href="">bool</a> shouldKick</span></b>
<div>&emsp;Return 'false' to reset inactivity timer for this player. Player will not be kicked.</div>
</h4>