> [!NOTE]
> CoDPlusPlus will only work on <b>CoDUO MP v1.51</b> on <b>Windows</b>

<h1>Usage</h1>
<div>Download the <b>CoDPlusPlus.dll</b> file from <b>releases</b> or compile it yourself. Place the file in CoD root directory.</div>
<br/>

<div>Use dedicated <a href="https://github.com/kartjom/CoDPlusPlus/releases/tag/injector">injector</a> to run the library. Simply download it, put it in the same place as <b>CoDPlusPlus.dll</b> and <b>CoDUOMP.exe</b> and run it instead of original game executable.</div>

<h1>Callbacks</h1>
<div>To take advantage of new engine callbacks, you need to declare them in the <b>maps/mp/gametypes/_codplusplus.gsc</b> file. This is the entry point, thus they won't be recognized if declared elsewhere.</div>

<h1>Cracked clients</h1>
<div>You can enable or disable cracked clients at any time using the <b>sv_cracked</b> cvar.</div>

<h1>DevGui</h1>
<div>Client build has access to the debug menu through '<b>devgui</b>' console command for troubleshooting and utility options.</div>
<br/>
<div>Some options are only available when <b>uo_game_mp_x86.dll</b> is loaded.</div>