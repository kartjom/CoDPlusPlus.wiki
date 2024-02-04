<h3><pre>CodeCallback_OnPlayerSay( <span color="blue">Player</span> player, <span color="blue">string</span> text, <span color="blue">int</span> mode, <span color="blue">bool</span> console )</pre></h3>
<br><br>

<h2 color="blue">Description</h2>
<p>Called when a player dispatches a chat message.</p>
<br>

<h2 color="blue">Arguments</h2>

<div>
<b><span>1. <span color="blue">Player</span> player</span></b>
<div>&emsp;The player which sent the message.</div>
<br>
</div>

<div>
<b><span>2. <span color="blue">string</span> text</span></b>
<div>&emsp;The message's content.</div>
<br>
</div>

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