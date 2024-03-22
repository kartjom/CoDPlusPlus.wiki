<h3><pre>addcommand( <a href="">string</a> name, <a href="">function</a> callback )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>Creates a server-sided console command that runs a function in gsc.</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">string</a> name</b>
<div>&emsp;The function to run when the command is executed.</div>
<p>&emsp;This cannot be a name of existing console command or console variable. It will silently fail if it is.</p>
</h4>

<h4>
<b>2. <a href="">function</a> callback</b>
<div>&emsp;The function to run when command is executed.</div>
<p>&emsp;Array of string arguments is passed on each call.</p>
</h4>

<br>
<h3>Example</h3>

```js
print_hello(args)
{
	iprintln( format("{}, {}!", "Hello", "world") );
	
	for (i = 0; i < args.size; i++)
	{
		iprintln( args[i] );
	}
}

...
addcommand("print_hello", ::print_hello); // Register new console command
```