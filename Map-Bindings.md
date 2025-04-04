<h1>What are Map Bindings?</h1>
<div>CoDPlusPlus introduces something called <b>'Map Bindings'</b>. It allows for dynamic mod switching without the need for a server restart.</div>
<div>You can specify which mod will be used for specific maps, as well as default fallback if the map is not listed in the file.</div>

<h1>Usage</h1>
<div>In your CoD root directory create new folder and name it <b>codplusplus</b>. Inside, create <b>map_bindings.txt</b> file.</div>
<br></br>

<div>This file needs to follow strict syntax: <b>map_name=path_to_mod</b>. Any parsing errors will be shown in the console.</div>
<br></br>

<div>You can also specify <b>default</b> binding. If the map is not listed here, it will act as a fallback. Without it, the mod simply won't change and it will use the current one from <b>fs_game</b> cvar.</div>
<br></br>

<div>Map Bindings are initialized once after the game loads. You can reload them anytime with <b>reload_map_bindings</b> command.</div>

<br></br>
<div>Example bindings:</div>
<br></br>

```
mp_carentan=mods/jump_mod
mp_rhinevalley=mods/whatever
default=uo
```