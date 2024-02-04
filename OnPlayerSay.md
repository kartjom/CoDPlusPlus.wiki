<h3><pre>CodeCallback_OnPlayerSay( <a href="">Player</a> player, <a href="">string</a> text, <a href="">int</a> mode, <a href="">bool</a> console )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Called when a player dispatches a chat message.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">Player</a> player</b>
<div>&emsp;The player which sent the message.</div>
</h4>

<h4>
<b>2. <a href="">string</a> text</b>
<div>&emsp;The message's content.</div>
</h4>

<h4>
<b>3. <a href="">int</a> mode</b>
<div>&emsp;Enum for chat type.</div>
<div>&emsp;All = 0, Team = 1, VChat = 2</div>
</h4>

<h4>
<b>4. <a href="">bool</a> console</b>
<div>&emsp;True if message was sent via 'say' or 'say_team' commands.</div>
</h4>

<br>
<h2><a href="">Returns</a></h2>

<h4>
<b>1. <a href="">string</a> text</b>
<div>&emsp;What to show instead of original text. Set to "" to stop the message from displaying.</div>
<div>&emsp;Not returning will show original text.</div>
</h4>

<br>
<h3>Example</h3>

```js
CodeCallback_OnPlayerSay(ePlayer, sText, iMode, bConsole)
{	
	if (string_startswith(sText, "ignore"))
	{
		iprintln("Message blocked");
		return ""; // Message won't show up in chat
	}
	
	if (string_startswith(sText, "replace"))
	{
		iprintln("Message replaced");
		return "text replaced"; // Original message will be replaced
	}

	// If nothing is returned, original message will show up without changes
}
```