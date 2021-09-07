<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
# 看门狗

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>


**这个功能有什么用**
1. 通过定期发送电报、观察响应并在与 KNX 总线的连接中断时向流发送消息来检查 KNX 总线通信/连接的健康状况。 两个检查级别，见下文。
2. 以编程方式更改配置节点参数，从而连接到您的 KNX/IP 路由器/接口（例如，如果您有 2 个 KNX/IP 路由器并且您想在两者之间切换以进行连接备份）。<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank">参考案例</a>
3. 强制网关与 KNX 总线的连接/断开连接。<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank">参考案例</a>

**以太网级别和 KNX 双绞线级别检查**
看门狗节点有两个检查级别。 首先，只检查 knx-Ultimate 和 KNX/IP 接口之间的连接。 第二个，检查整个路由，从 knx-Ultimate 网关节点到以太网，然后到 KNX TP传输介质，反之亦然； 这意味着使用物理设备来响应读取请求。<br/><br/>


看门狗节点是具有处理信号错误和连接问题的功能节点。 <br/>
您可以向项目上 KNX 安装工程师发送电子邮件，也可以在您的安装中自动切换到备份 KNX/IP 路由器/接口，<a href="https://github.com/Supergiovane/node-red -contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank">参考案例</a>。


## 设置说明

* **网关**
> 选择KNX网关.

* **检查级别**
> ***以太网*** : *检查单播模式下的 knx-ultimate 网关和您的 KNX IP 接口之间的连接。<br/>
它使用“ping”来检查接口是否响应。

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/WatchDogEthernetLevel.png" width="90%"><br/>

> ***以太网和KNX TP*** : 完整检查。它适用于 KNX/IP 路由器和 KNX/IP 接口（以及 knxd）。 通过使用物理 KNX 设备响应读取请求（例如设置了状态组地址的灯执行器），它通过发出读取请求和等待响应电报来检查 KNX-Ultimate 与该物理 KNX 设备之间的连接 从这个设备。 以太网中继或 KNX 双绞线中继上的任何错误都会收到通知。 要设置此检查级别，您需要保留一个组地址并将其添加到 KNX 执行器的“状态”输出中。 例如，如果您有一个灯执行器，它肯定有一个“灯状态”输出，可以**响应** **读取请求**。<br/>
关于这张图片，在 ETS 中，将此 Gira KNX 执行器的一个输出分配给一个  **灯光状态**（例如 12/0/0）。 每次看门狗节点询问状态时，Gira KNX 执行器都会响应。 看门狗节点就会知道KNX 双绞线连接已启动并正在运行。<br/>
<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/WatchDogEthernetKNXTPLevel.png" width="90%"><br/>

* **要监控的组地址**
> 节点将向该地址发送电报并监视流经 KNX 总线的消息。

* **名称**
> 节点的名称

* **自动启动看门狗定时器**
> 看门狗计时器在node-red启动时自动启动。

## 高级选项
***

* **重试间隔 (秒)**
> 节点在此时间间隔（以秒为单位）向 KNX 总线发送电报。 例如，<b>6</b> 表示每 6 秒发送一次电报。

* **出错前的重试次数**
> 在电报发送了这么多次后，没有来自 KNX 总线的任何响应，节点在输出第二个引脚上会抛出一个错误。

<br/>
<br/>

## 查看更多
* [发送消息到节点]](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/8.-WatchDog-Messages-from-the-node)
* [从节点接收消息](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/9.-WathDog-Messages-to-the-node)
* *案例*
    * [看门狗节点案例](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog)