<h3><pre>addclientcommand( <a href="">string</a> name, <a href="">function</a> callback )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Creates a server-sided client console command that runs a function in Gsc.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">string</a> name</b>
<div>&emsp;The command name to be used in console.</div>
<p>&emsp;This cannot be a name of existing console command or console variable. It will silently fail if it is.</p>
</h4>

<h4>
<b>2. <a href="">function</a> callback</b>
<div>&emsp;The function to run when command is executed.</div>
<p>&emsp;Caller and array of string arguments are passed on each call.</p>
</h4>

<br>
<h3>Example</h3>

```js
client_hello(ply, args)
{
	ply iprintln( format("Hello {}!", ply) );

	for (i = 0; i < args.size; i++)
	{
		iprintln( args[i] );
	}
}

...
addclientcommand("client_hello", ::client_hello); // Register new client command
```