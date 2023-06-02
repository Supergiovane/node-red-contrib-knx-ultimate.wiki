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


```javascript

msg = {
  "topic": "Home Total Consumption", // Node Name
  "operation": "Increase Shedding" or "Decrease Shedding" or operation reflecting the input message (disable, enable, reset), // Operation
  "device": "Washing machine", // Device shedded
  "ga": "", // Group address of the shedded device
  "totalPowerConsumption": 3100, // Current power consumption
  "wattLimit": 3000, // Limit you set in the config window
  "payload": 1, // Current shedding stage
}

```

<br/>
<br/>

## INPUT MSG


```javascript
msg.readstatus = true
```

强制从列表中每个设备的KNX总线读取值。 ***节点本身已经完成了所有操作***, 但如有必要，可以使用此命令强制重新读取当前值（瓦特）.


```javascript
msg.enable = true
```

启用这个节点。


```javascript
msg.disable = true
```

禁用这个节点。


```javascript
msg.reset = true
```

重置节点状态并重新打开所有设备。

<br/>
<br/>

## 案例

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleLoadControl">CLICK HERE FOR THE EXAMPLE</a>

<br/>
<br/>
<br/>