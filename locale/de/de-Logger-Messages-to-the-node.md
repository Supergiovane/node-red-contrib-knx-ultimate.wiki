# FLOW MESSAGE

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

You can control the Logger in some ways.

## ETS XML compatible BUS monitor file

**START TIMER** <br/>
<pre>
// Start the timer
msg.etsstarttimer = true;
return msg;
</pre>

**STOP TIMER** <br/>
<pre>
// Start the timer
msg.etsstarttimer = false;
return msg;
</pre>

**IMMEDIATELY OUTPUT A PAYLOAD WITH THE ETS FILE** <br/>
<pre>
// Output payload. Restart timer as well (in case the timer was active)
msg.etsoutputnow = true;
return msg;
</pre>



## KNX TELEGRAM COUNTER

**START TIMER** <br/>
<pre>
// Start the timer
msg.telegramcounterstarttimer = true;
return msg;
</pre>

**STOP TIMER** <br/>
<pre>
// Start the timer
msg.telegramcounterstarttimer = false;
return msg;
</pre>

**IMMEDIATELY OUTPUT TELEGRAM COUNT MESSAGE** <br/>
<pre>
// Output payload. 
msg.telegramcounteroutputnow = true;
return msg;
</pre>



