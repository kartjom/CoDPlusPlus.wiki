<h3><pre>CodeCallback_OnPlayerSay( <a href="">Player</a> player, <a href="">string</a> text, <a href="">int</a> mode, <a href="">bool</a> console )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Called when a player dispatches a chat message.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b><span>1. <a href="">Player</a> player</span></b>
<div>&emsp;The player which sent the message.</div>
</h4>

<h4>
<b><span>2. <a href="">string</a> text</span></b>
<div>&emsp;The message's content.</div>
</h4>

<div>
<b><span>3. <span color="blue">int</span> mode</span></b>
<div>&emsp;Enum for chat type.</div>
<div>&emsp;<b>All = 0</b>, <b>Team = 1</b>, <b>VChat = 2</b></div>
<br>
</div>

<div>
<b><span>4. <span color="blue">bool</span> console</span></b>
<div>&emsp;True if message was sent via <b>say</b> or <b>say_team</b> commands.</div>
<br>
</div>

<h2 color="blue">Returns</h2>

<div>
<b><span>1. <span color="blue">string</span> text</span></b>
<div>&emsp;What to show instead of original text. Set to "" to stop the message from displaying. Not returning will show original text.</div>
<br>
</div>