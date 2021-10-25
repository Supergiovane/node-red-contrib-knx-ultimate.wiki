# 发送消息到日志节点

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

您可以通过某些方式控制 日志节点

## ETS XML 兼容总线监控文件

**启动定时器** <br/>
<pre>
msg.etsstarttimer = true;
return msg;
</pre>

**停止定时器** <br/>
<pre>
msg.etsstarttimer = false;
return msg;
</pre>

**立即把记录的数据发送到文件** <br/>
<pre>
// 输出记录的数据。 也重新启动计时器（如果计时器处于活动状态）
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



