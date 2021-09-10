# 全局变量节点的案例

该节点将从总线接收到的组地址暴露给一个**全局变量**<br/>
您只需更新全局变量即可写入 KNX BUS！<br/>

## 概述
将全局变量节点放入流中，然后为其命名。<br/>
为节点指定的名称将成为全局变量的名称。<br/>
由于一些安全原因, 请 **改变默认的节点名称**<br/>
您可以通过将后缀 _READ 添加到节点名称来访问全局变量。<br/>
您可以启用/禁用全局变量，或在配置窗口中启用 READONLY 或 READ/WRITE。<br/>
您可以发出 KNX BUS 写入命令，只需修改带有后缀 _WRITE 的全局变量名称并将此对象传递给它：<br/>

```javascript
{
    address,
    dpt, 
    payload
}
```

***命令执行完毕后，后缀_WRITE的全局变量会自动清空，不会无限重复命令。***

<br/>
<br/>

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/globalcontextnode.png" width="90%"><br/>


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
node.send({address: Ga.address, dpt:Ga.dpt, payload:Ga.payload});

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


**复制这段代码然后粘贴到你的流程里**

<details><summary>查看代码</summary>

> 根据你的需求自行调整

<code>
[{"id":"ababb834.9073","type":"knxUltimateGlobalContext","z":"8b3e8c9.35062f","server":"b60c0d73.1c02b","name":"KNXContextBanana","exposeAsVariable":"exposeAsVariableREADWRITE","x":130,"y":180,"wires":[]},{"id":"2954e7ea.f53988","type":"function","z":"8b3e8c9.35062f","name":"Write to the KNXContextBanana variable","func":"// This function writes the value to the KNX bus\nlet GroupAddresses = [];\nGroupAddresses.push ({address: \"0/0/10\", dpt:\"1.001\", payload:msg.payload});\n\n// You can also avoid setting datapoint.\n// This works gread if you have imported the ETS file, otherwise it'll guess the datapoint type by analyzing the payload\nGroupAddresses.push ({address: \"0/0/11\", payload:msg.payload});\n\n// Remember: add the string \"_WRITE\" after the node name to write to the bus\nglobal.set(\"KNXContextBanana_WRITE\",GroupAddresses);\n","outputs":0,"noerr":0,"initialize":"","finalize":"","x":360,"y":260,"wires":[]},{"id":"bd4380e3.8c1ea","type":"inject","z":"8b3e8c9.35062f","name":"True","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"true","payloadType":"bool","x":110,"y":240,"wires":[["2954e7ea.f53988"]]},{"id":"6fe61ccf.faa2f4","type":"inject","z":"8b3e8c9.35062f","name":"False","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"false","payloadType":"bool","x":110,"y":280,"wires":[["2954e7ea.f53988"]]},{"id":"269bf86a.34e9f8","type":"comment","z":"8b3e8c9.35062f","name":"Exposing the Group Addresses to the global context variable","info":"","x":260,"y":140,"wires":[]},{"id":"f9a6ff93.086a","type":"function","z":"8b3e8c9.35062f","name":"Read the KNXContextBanana variable","func":"// This function reads the variable\n// Remember: add the string \"_READ\" after the node name to read the variable\nlet GroupAddresses = global.get(\"KNXContextBanana_READ\") || [];\n\n// Outputs the array, as example\nnode.send({payload:GroupAddresses});\n\n// Get the Group Address object, having address 0/0/10\nlet Ga = GroupAddresses.find(a => a.address === \"0/0/10\");\n\n// Outputs the object, as example\nnode.send({address: Ga.address, dpt:Ga.dpt, payload:Ga.payload});\n\n// Do some testing and output some stuffs.\nif (Ga.payload === true) return {payload : \"FOUND AND TRUE\"};\nif (Ga.payload === false) return {payload : \"FOUND AND FALSE\"};\n\n","outputs":1,"noerr":0,"initialize":"","finalize":"","x":350,"y":380,"wires":[["f4109aa5.270e08"]]},{"id":"64c9e0f0.b13178","type":"inject","z":"8b3e8c9.35062f","name":"Read","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"true","payloadType":"bool","x":110,"y":380,"wires":[["f9a6ff93.086a"]]},{"id":"f4109aa5.270e08","type":"debug","z":"8b3e8c9.35062f","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","targetType":"full","statusVal":"","statusType":"auto","x":570,"y":380,"wires":[]},{"id":"bf16d5a9.073b6","type":"comment","z":"8b3e8c9.35062f","name":"Check global variable and do some stuffs","info":"","x":200,"y":340,"wires":[]},{"id":"b60c0d73.1c02b","type":"knxUltimate-config","host":"224.0.23.12","port":"3671","physAddr":"15.15.22","suppressACKRequest":false,"csv":"","KNXEthInterface":"Auto","KNXEthInterfaceManuallyInput":"","statusDisplayLastUpdate":false,"statusDisplayDeviceNameWhenALL":true,"statusDisplayDataPoint":true,"stopETSImportIfNoDatapoint":"fake","loglevel":"error","name":"Multicast","localEchoInTunneling":true,"delaybetweentelegrams":"","delaybetweentelegramsfurtherdelayREAD":""}]
</code>
</details>