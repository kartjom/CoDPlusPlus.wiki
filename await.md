<h3><pre>await( <a href="">int</a> handle )</pre></h3>
<br><br>

<h2><a href="">Description</a></h2>
<p>
<div>Used to wait for and obtain data from asynchronous task. Used closely with <a href="http_get">http_get</a>.</div>
<div>When completed, result must be read within 3 seconds as it will be auto disposed after this time.</div>
</p>
<br>

<h2><a href="">Arguments</a></h2>

<h4>
<b>1. <a href="">int</a> handle</b>
<div>&emsp;Handle to the resource.</div>
</h4>

<br>
<h2><a href="">Returns</a></h2>
<h4>
<b>1. <a href="">array</a>[ ]</b>
<div>&emsp;Available keys: </div>
<div>&emsp;</div>
<div>&emsp;• pending</div>
<div>&emsp;• ...rest depends on the task type</div>
</h4>