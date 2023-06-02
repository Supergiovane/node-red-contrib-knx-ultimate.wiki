<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## KNX 全局变量节点

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

This node exposes the group address received from the bus, to a **global variable**<br/>
You can write to the KNX BUS by simply update the global variable!<br/>

## Overview
Put a Global Context Node into the flow, then give it a name.<br/>
The name you give to the node, will become the global context variable's name.<br/>
That's all. For security reasons, please **change the default node name**<br/>
You can access the global variable by adding the suffix _READ to the node's name.<br/>
You can enable/disable the global context variable, or enable READONLY or READ/WRITE in the configuration window.<br/>
You can issue a KNX BUS write command, by simply modify the global variable name with suffix _WRITE. ***After the commands have been executed, the global variable with suffix _WRITE is automatically emptied, not to infinitely repeat the commands.*** <br/>

- **网关**

> KNX网关.

- **变量名**

> 全局变量的名称。将创建 2 个具有此名称的变量，一个带有 _READ 后缀（用于读取组地址），另一个带有 _WRITE 后缀（用于写入组地址）。 例如，如果变量名称是“KNXGlobalContext”，则创建两个变量 KNXGlobalContext_READ 和 KNXGlobalContext_WRITE。 由于全局变量对所有节点（甚至非 KNX-Ultimate 节点）都是可见的，出于安全原因，请设置一个不同于默认名称的名称。 单击页面底部的示例链接。


```javascript

// 变量的属性，包括读取和写入
{
    address : "0/0/1",
    dpt: "1.001", 
    payload: true,
    devicename:"Dinning Room->Table Light"
}


```


- **公开的全局变量**

> 选择是否以及如何公开全局变量。 如果不打算在 KNX BUS 上写入，为了安全起见，请保留“只读”。

- **总线写入间隔**

> 节点定期检查带有_WRITE 后缀的变量以写入KNX 总线。

<br/>
<br/>
<br/>


# 全局变量节点的案例

该节点将从总线接收到的组地址暴露给一个**全局变量**<br/>
您只需更新全局变量即可写入 KNX BUS！<br/>

## 概述
将全局变量节点放入流中，然后为其命名。<br/>
为节点指定的名称将成为全局变量的名称。<br/>
由于一些安全原因, 请 **改变默认的节点名称**<br/>
您可以通过将后缀 _READ 添加到节点名称来访问全局变量。<br/>
您可以启用/禁用全局变量，或在配置窗口中启用 READONLY 或 READ/WRITE。<br/>
您可以发出 KNX BUS 写入命令，只需修改带有后缀 _WRITE. ***命令执行完毕后，后缀_WRITE的全局变量会自动清空，不会无限重复命令。***<br/>

<br/>
<br/>

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/globalcontextnode.png" width="90%"><br/>

<br/>

**复制这段代码然后粘贴到你的流程里**

<details><summary>查看代码</summary>

> 根据你的需求自行调整


```javascript

[{"id":"ababb834.9073","type":"knxUltimateGlobalContext","z":"5ed79f4a958a1f20","server":"b60c0d73.1c02b","name":"KNXContextBanana","exposeAsVariable":"exposeAsVariableREADWRITE","writeExecutionInterval":"1000","x":230,"y":200,"wires":[]},{"id":"2954e7ea.f53988","type":"function","z":"5ed79f4a958a1f20","name":"Write to the KNXContextBanana variable","func":"// This function writes some values to the KNX bus\nlet GroupAddresses = [];\nGroupAddresses.push ({address: \"0/0/10\", dpt:\"1.001\", payload:true});\nGroupAddresses.push({ address: \"0/0/11\", dpt: \"1.001\", payload: true });\nGroupAddresses.push({ address: \"0/0/12\", dpt: \"1.001\", payload: false });\n\n// You can also avoid setting datapoint.\n// This works gread if you have imported the ETS file, otherwise it'll guess the datapoint type by analyzing the payload\nGroupAddresses.push ({address: \"0/0/14\", payload:false});\nGroupAddresses.push({ address: \"0/0/15\", payload: 50 });\n\n// Remember: add the string \"_WRITE\" after the node name to write to the bus\nglobal.set(\"KNXContextBanana_WRITE\",GroupAddresses);\n","outputs":0,"noerr":0,"initialize":"","finalize":"","libs":[],"x":480,"y":300,"wires":[]},{"id":"bd4380e3.8c1ea","type":"inject","z":"5ed79f4a958a1f20","name":"Call the function","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"true","payloadType":"bool","x":220,"y":300,"wires":[["2954e7ea.f53988"]]},{"id":"269bf86a.34e9f8","type":"comment","z":"5ed79f4a958a1f20","name":"Exposing the Group Addresses to the global context variable","info":"","x":360,"y":160,"wires":[]},{"id":"f9a6ff93.086a","type":"function","z":"5ed79f4a958a1f20","name":"Read the KNXContextBanana variable","func":"// This function reads the variable\n// Remember: add the string \"_READ\" after the node name to read the variable\nlet GroupAddresses = global.get(\"KNXContextBanana_READ\") || [];\n\n// Outputs the array, as example\nnode.send({payload:GroupAddresses});\n\n// Get the Group Address object, having address 0/0/10\nlet Ga = GroupAddresses.find(a => a.address === \"0/0/10\");\n\n// Outputs the object, as example\nnode.send({ Found: Ga });\n\n// Do some testing and output some stuffs.\nif (Ga.payload === true) return {payload : \"FOUND AND TRUE\"};\nif (Ga.payload === false) return {payload : \"FOUND AND FALSE\"};\n\n","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":410,"y":420,"wires":[["f4109aa5.270e08"]]},{"id":"64c9e0f0.b13178","type":"inject","z":"5ed79f4a958a1f20","name":"Read","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"true","payloadType":"bool","x":190,"y":420,"wires":[["f9a6ff93.086a"]]},{"id":"f4109aa5.270e08","type":"debug","z":"5ed79f4a958a1f20","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","targetType":"full","statusVal":"","statusType":"auto","x":630,"y":420,"wires":[]},{"id":"bf16d5a9.073b6","type":"comment","z":"5ed79f4a958a1f20","name":"Check global variable and do some stuffs","info":"","x":300,"y":380,"wires":[]},{"id":"85c342f08c9c4705","type":"comment","z":"5ed79f4a958a1f20","name":"This function writes some values to the bus","info":"","x":310,"y":260,"wires":[]},{"id":"b60c0d73.1c02b","type":"knxUltimate-config","host":"224.0.23.12","port":"3671","physAddr":"15.15.22","suppressACKRequest":false,"csv":"","KNXEthInterface":"Auto","KNXEthInterfaceManuallyInput":"","statusDisplayLastUpdate":false,"statusDisplayDeviceNameWhenALL":true,"statusDisplayDataPoint":true,"stopETSImportIfNoDatapoint":"fake","loglevel":"error","name":"Multicast","localEchoInTunneling":true,"delaybetweentelegrams":"","delaybetweentelegramsfurtherdelayREAD":"","ignoreTelegramsWithRepeatedFlag":false,"keyringFileXML":""}]

```
</details>

<br/>
<br/>

**获取变量**

```javascript

// 这是读取变量的功能
// 记住: 在节点名称后面添加 "_READ" 后缀是用来读这个变量的
let GroupAddresses = global.get("KNXContextBanana_READ") || [];

// 输出数组，例如
node.send({payload:GroupAddresses});

// 获取 Group Address 对象，地址为 0/0/10
let Ga = GroupAddresses.find(a => a.address === "0/0/10");

// 输出对象，例如
node.send({ Found: Ga });

// 做一些测试并输出一些东西。
if (Ga.payload === true) return {payload : "FOUND AND TRUE"};
if (Ga.payload === false) return {payload : "FOUND AND FALSE"};

```

**通过全局变量发送 KNX 电报**

```javascript

// 此函数将值写入 KNX 总线
let GroupAddressesSend = [];
GroupAddressesSend.push({address: "0/0/10", dpt:"1.001", payload:msg.payload});

// 您还可以避免设置数据类型。
// 如果您已导入 ETS 文件，这会非常有帮助，否则它会通过分析有效负载来猜测数据点类型
GroupAddressesSend.push({address: "0/0/11", payload:msg.payload});

// 记住: 在节点名称后面添加 "_WRITE" 后缀是将这个变量写入到总线上
global.set("KNXContextBanana_WRITE",GroupAddressesSend);

```
