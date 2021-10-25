<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
# KNX 日志节点

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

**节点的功能**

日志节点记录所有电报内容并将其输出到 ETS 的总线监视器 XML 兼容文件中。 <br/>
例如，你可以将文件保存在磁盘上或将其发送到 FTP 服务器。 然后使用 ETS 可以读取该文件，例如用于诊断或重播电报。
<br/>
The node can also count telegrams per second (or any interval you want).
<br/> <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample" target="_blank">参考案例</a>


## 设置说明

* **网关**
> 选择那你的KNX网关

* **主题**
> 节点的主题

* **名称**
> 节点的名称

## ETS 兼容总线诊断文件
***

* **自动启动定时器**
> 在部署或node-red启动时自动启动计时器。

* **每隔（分）输出新的 XML文件**
> Logger 将输出 ETS XML 总线监视器兼容文件的时间（分）。

* **XML文件中的最大行数（0 = 无限制）**
> 这表示 XML 文件在上面指定的间隔中可以包含的最大行数。 设置 0 则为不限制文件中的行数。

<br/>
<br/>

## KNX Telegram Counter
***

* **Auto start timer**
> Starts the timer automatically on deploy or on node-red start.

* **Count interval (in seconds)**
> How often emit a msg to the flow, containing the KNX telegrams count. In Seconds.

<br/>
<br/>

---


# 从日志节点输出的消息

**PIN 1: XML ETS 总线监视器兼容文件**

您可以使用文件节点将这些信息保存到文件系统，或者也可以将其发送到例如 FTP 服务器。

<pre>
msg = {
        topic:"MyLogger" 
        payload: "CommunicationLog xmlns=http://knx.org/xml/telegrams/01 Telegram Timestamp=2020-03-27T07:32:39.470Z Service=L_Data.ind...." (A String containing the XML file)
    } 
</pre>
<br/>

**PIN 2: KNX Telegram Counter**

Each count, the node will emit a telegram like this:

<pre>
msg = {
        topic:"",
        payload:10,
        countIntervalInSeconds:5,
        currentTime:"25/10/2021, 11:11:44"
    } 
</pre>
<br/>


---

# 发送消息到日志节点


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







## 查看更多
* *参考案例*
    * [日志节点参考案例](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample)