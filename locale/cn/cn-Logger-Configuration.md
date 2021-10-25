<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
# KNX 日志节点

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

**节点的功能**

日志节点记录所有电报内容并将其输出到 ETS 的总线监视器 XML 兼容文件中。 <br/>
例如，你可以将文件保存在磁盘上或将其发送到 FTP 服务器。 然后使用 ETS 可以读取该文件，例如用于诊断或重播电报。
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


## 查看更多
* [从节点输出的消息](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Messages-from-the-node)
* [输出消息到节点](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Messages-to-the-node)
* *参考案例*
    * [日志节点参考案例](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample)