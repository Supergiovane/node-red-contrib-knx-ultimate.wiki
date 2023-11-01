<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## 警报节点配置说明

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

使用 Alerter 节点，如果设备收到警报，可以向手机APP或 node-red-contrib-tts-ultimate 节点（音频反馈）发出信号.
节点以指定的时间间隔（一次一条消息）发布消息，其中包含每个警报设备的详细信息。 例如，节点可以告诉您打开了多少个窗户以及打开了哪些窗户。 <br/>
节点直接从 KNX 总线上接收设备的值。 此外，您可以向节点发送个性化消息，而不是链接到 KNX 设备。 <br/>
示例页面解释了如何使用警报节点。 <br/>

- **网关**

> 选择KNX网关


- **名称**

> 节点的名称

- **警报周期启动类型**

> 您可以在此处选择将跳过从警报设备开始发送消息的事件。

- **每个消息之间的间隔（秒）**

> 从节点发出的每个传出消息之间的时间间隔。

## 监控的设备

可以在此处添加要监控的设备。 <br/>
输入设备名称或其组地址。 <br/>

- **在连接/重新连接时读取每个设备的值**

> 在连接/重新连接时，节点将向属于列表的每个设备发送“读取”请求。

- **添加按钮**

> 在列表中添加一行。

- **编写设备的行**

> 第一个字段是组地址（也可以输入任何文本，可用于入站消息，请参阅示例页面），第二个字段是设备名称 **(最多14个字符)**，第三个是 长设备名称。

- **删除按钮**

> 从列表中删除设备。


<br/>
<br/>

## 节点的输出消息

输出1: 节点以可选择的时间间隔为每个警报设备发出一条消息。<br/>
输出2: 该节点发出一条包含所有警报设备消息。<br/>
输出3: 该节点发出一条仅包含最后一个警报设备的消息。<br/>

**输出1**

```javascript

msg = {
    "topic":"0/1/12",
    "count":3, // 总共报警的设备
    "devicename":"Bedroom window",
    "longdevicename":"Bedroom main window",
    "payload":true
}

```

**输出2**

```javascript

msg = {
    "topic":"door, 0/0/11, 0/1/2, 0/0/9",
    "devicename":"Main Door, Applique soggiorno, Applique taverna, Luce studio",
    "longdevicename":"Main entry Door, Applique sinistra soggiorno, Applique destra taverna, Luce soffitto studio",
    "count":4,
    "payload":true
    }

```

**输出3**

```javascript

msg = {
    "topic":"0/1/12",
    "count":3, // 总共报警的设备
    "devicename":"Bedroom window",
    "longdevicename":"Bedroom main window",
    "payload":true
}

```

所有设备都处于未报警状态时的传出消息

**输出1, 输出2, 输出3**

```javascript

msg = {
    "topic":"",
    "count":0,
    "devicename":"",
    "longdevicename":"",
    "payload":false
}

```

<br/>
<br/>

## 向节点发送消息


```javascript
msg.readstatus = true
```

读取属于列表的每个设备的值。


```javascript
msg.start = true
```

所有收到警报的设备的发送周期开始。 循环以最后一个发出警报的设备结束。 要重复循环，请再次发送此入站消息。

<br/>

**自定义设备报警** <br/>

要更新自定义设备的 true/false 值，您可以发送此入站消息


```javascript

msg = {
    "topic":"door",
    "payload":true // false是重置报警设备
}

```

<br/>

## 案例

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleAlerter">参考案例</a>

<br/>
<br/>
<br/>
