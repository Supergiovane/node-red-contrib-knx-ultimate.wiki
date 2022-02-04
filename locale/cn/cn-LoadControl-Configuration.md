<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## 负载控制节点配置案例

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

通过负载控制节点，当电流消耗超过某个阈值时，您可以自动管理负载设备（洗衣机、烤箱等）的断开。 <br/>
通过检测设备的消耗功率，以确定是否要关闭相关的设备，这样就可以让设备变得更智能化 <br/>
这个节点可以自动激活负载 <br/>
该节点根据您选择的顺序一次关闭一个设备（或多个设备）。<br/>


- **网关配置**

> 已的选择KNX网关。也可以不选择任何网关；在这种情况下，只考虑发送到节点的传入消息。


- **监控功率Wh**

> 在这里输入监控功率的组地址

- **限制功率Wh**

> 在这里输入电表能够承受的最大阈值。当超过此阈值时，节点开始关闭设备。

- **延时关闭 (s)**

> 该值（以秒为单位）表示节点评估消耗并关闭每个设备的频率。

- **延时打开 (s)**

> 该值（以秒为单位）表示节点评估消耗并打开每个设备的频率



## 负载控制节点
在这里，您可以添加设备，以便在过载时关闭。 <br/>

- **第一行**
  
> 选择要关闭的设备，输入设备的名称或者组地址. <br/>
 

- **第二行**
  
>  在这里，您必须输入任何指示第一行中所选设备消耗量的组地址。** 这是一个可选参数 **. 如果设备耗电超过一定数量的瓦特, 这意味着它正在使用中. 如果它消耗的少, 该设备将被视为“未使用”，此设备和下一设备将立即关闭。 <br/>


- **自动恢复**
 
> 如果启用，设备将在“重置延迟”到期时自动重新激活.
 
<br/>
<br/>

## OUTPUT MSG

<pre>
msg = {
  "topic": "Home Total Consumption", // Node Name
  "operation": "Increase Shedding" or "Decrease Shedding" or operation reflecting the input message (disable, enable, reset), // Operation
  "device": "Washing machine", // Device shedded
  "ga": "", // Group address of the shedded device
  "totalPowerConsumption": 3100, // Current power consumption
  "wattLimit": 3000, // Limit you set in the config window
  "payload": 1, // Current shedding stage
}
</pre>

<br/>
<br/>

## INPUT MSG

<code>msg.readstatus = true</code>

强制从列表中每个设备的KNX总线读取值。 ***节点本身已经完成了所有操作***, 但如有必要，可以使用此命令强制重新读取当前值（瓦特）.

<code>msg.enable = true</code>

启用这个节点。

<code>msg.disable = true</code>

禁用这个节点。

<code>msg.reset = true</code>

重置节点状态并重新打开所有设备。

<br/>
<br/>

## 案例

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/LoadControl.png" width="90%"><br/>

在这个案例中，你可以学习到节点是如何运作的.

**复制这段代码并将其导入到你的**

<details><summary>查看代码</summary>

> 根据你的需求调整节点配置

<code>
[{"id":"a3a1f9a93681b9c1","type":"knxUltimateLoadControl","z":"e2999439eaab99b3","server":"5e540685a6f45bf0","name":"Home Total Consumption","topic":"5/4/2","dpt":"14.056","wattLimit":"3000","sheddingCheckInterval":"15","sheddingRestoreDelay":"60","GA1":"0/1/1","DPT1":"1.001","Name1":"Washing machine","autoRestore1":false,"MonitorGA1":"5/4/3","MonitorDPT1":"14.056","MonitorName1":"Wh Washing machine","GA2":"0/1/8","DPT2":"1.001","Name2":"Oven","autoRestore2":true,"MonitorGA2":"5/4/4","MonitorDPT2":"14.056","MonitorName2":"Wh Oven","GA3":"0/1/9","DPT3":"1.001","Name3":"Thermal Inverter","autoRestore3":true,"MonitorGA3":"","MonitorDPT3":"1.001","MonitorName3":"","GA4":"","DPT4":"1.001","Name4":"","autoRestore4":false,"MonitorGA4":"","MonitorDPT4":"1.001","MonitorName4":"","GA5":"","DPT5":"1.001","Name5":"","autoRestore5":false,"MonitorGA5":"","MonitorDPT5":"1.001","MonitorName5":"","x":350,"y":180,"wires":[["57cc07b3164dacb3"]]},{"id":"57cc07b3164dacb3","type":"debug","z":"e2999439eaab99b3","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","targetType":"full","statusVal":"","statusType":"auto","x":550,"y":180,"wires":[]},{"id":"d0519ab4fdd98f9e","type":"inject","z":"e2999439eaab99b3","name":"Reset","props":[{"p":"reset","v":"true","vt":"bool"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","x":110,"y":140,"wires":[["a3a1f9a93681b9c1"]]},{"id":"c1484c7288602eb3","type":"inject","z":"e2999439eaab99b3","name":"Read Status","props":[{"p":"readstatus","v":"true","vt":"bool"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","x":130,"y":180,"wires":[["a3a1f9a93681b9c1"]]},{"id":"5c92c8f0b5f689ae","type":"inject","z":"e2999439eaab99b3","name":"Enable","props":[{"p":"enable","v":"true","vt":"bool"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","x":110,"y":220,"wires":[["a3a1f9a93681b9c1"]]},{"id":"8e692908ddf5eb12","type":"inject","z":"e2999439eaab99b3","name":"Disable","props":[{"p":"disable","v":"true","vt":"bool"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","x":110,"y":260,"wires":[["a3a1f9a93681b9c1"]]},{"id":"52aed36938991e9a","type":"comment","z":"e2999439eaab99b3","name":"Load control with shedding stages","info":"","x":190,"y":100,"wires":[]},{"id":"5e540685a6f45bf0","type":"knxUltimate-config","host":"224.0.23.12","port":"3671","physAddr":"15.15.22","hostProtocol":"Multicast","suppressACKRequest":false,"csv":"","KNXEthInterface":"Auto","KNXEthInterfaceManuallyInput":"","statusDisplayLastUpdate":true,"statusDisplayDeviceNameWhenALL":true,"statusDisplayDataPoint":false,"stopETSImportIfNoDatapoint":"stop","loglevel":"error","name":"KNX Gateway","localEchoInTunneling":true,"delaybetweentelegrams":"50","delaybetweentelegramsfurtherdelayREAD":"1","ignoreTelegramsWithRepeatedFlag":false,"keyringFileXML":"","autoReconnect":"yes"}]
</code>
</details>


<br/>
<br/>
<br/>
