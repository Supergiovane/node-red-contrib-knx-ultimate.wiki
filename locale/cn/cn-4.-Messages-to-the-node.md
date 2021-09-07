# FLOW MESSAGE

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

## 发送消息到设备节点
节点既可以接收来自knx总线上的消息，同样也可以发送消息到knx总线上。
如果你导入了ETS群组文件，节点会自动解析数据类型和组地址，这样你就不用手动去输入了，非常方便<br/>

**msg.destination**<br/> 组地址
例如, "0/0/1". 

**msg.payload**<br/> 数据
例如, true/false/21/"Hello". 

**msg.event**<br/>
"GroupValue_Write": 将消息写入到总线<br/>
"GroupValue_Response": 发送一个响应数据到总线<br/>
"Update_NoWrite": 不发送消息到总线上，只更新节点的消息<br/>
注意: 如果使用 *msg.event = "Update_NoWrite"* 具有相同组地址的节点都会写流程发送出这样的消息:
```javascript
{
  topic: '5/0/1',
  payload: true,
  devicename: 'Light Status',
  event: 'Update_NoWrite',
  eventdesc: "The value has been updated from another node and hasn't been received from KNX BUS",
  previouspayload: true
}
```
如果你想发送“读取”的消息，请使用“读取状态”（见下文）。<br/>

**msg.readstatus = true**<br/> 读取
发送“读取”的消息到总线上

**msg.dpt**<br/> 数据类型
例如 "1.001". 设置 <b>数据类型</b>. (格式参考: 9 , "9" , "9.001" or "DPT9.001")

**msg.writeraw**<br/>
**msg.bitlenght**<br/>
写入未解析数据（RAW DATA）到总线上. 请参考下面的案例.<br/>

<br/>

## 通过编写MSG来更改节点配置

通过将 msg.setConfig 对象发送到节点，可以以编程方式更改 KNX-Ultimate 节点配置。<br/>
[请在此处查看示例页面。](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample-setConfig)

<br/>
<br/>
<br/>


# 快速上手

[这里有更多得案例](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-SamplesHome)

**开灯** <br/>
<pre>
msg.payload = true; 
return msg;
</pre>

**绝对调光** <br/>
<pre>
msg.payload = 30; 
return msg;
</pre>

**发送文本消息到显示界面** <br/>
<pre>
msg.payload = "Output Tem. 35°C"; 
return msg;
</pre>

**读取状态** <br/>
<pre>
// 你需要勾选 **反馈响应事件** 的选项，这样才会从总线上收到响应的消息.
msg.readstatus = true;
return msg;
</pre>

**向总线发送原始值（RAW DATA）** <br/>

如果要发送原始数据到总线上, 在发送的消息内需要使用 ***writeraw*** 和 ***bitlenght*** 属性。<br/>
在这个案例中, 在属性窗口中设置的 *数据类型* 将被忽略<br/>
在knx-ultimate前面放置一个函数节点，粘贴下面的代码:
<pre>
// 对于 bitlenght 不等于缓冲区 bytelenght * 8 的数据点类型，bitlenght 是必需的。 dpt 1（bitlength 1）、2（bitlenght 2）和 3（bitlenght 4）。
// 将原始缓冲区写入位长为 1 的 dpt 为 1 的组地址（例如开灯 = true = Buffer<01>）
msg.writeraw = Buffer.from('01', 'hex'); // Put '00' instead of '01' to switch off the light.
msg.bitlenght = 1;
return msg;

// 发送温度数据的案例 (uncomment below and comment above)
// 使用数据类型 dpt 9 将组地址写入原始缓冲区 (e.g temperature 18.4 °C = Buffer<0730>) 
// msg.writeraw = Buffer.from('0730', 'hex');
// msg.bitlenght = 1;
// return msg;
</pre>

**只更新节点的数据不发送到总线上** <br/>
<pre>
msg.event = "Update_NoWrite";
msg.payload = true;
return msg;
</pre>

## 将节点设置为“通用模式”控制 KNX 设备（监听所有组地址）
有两种案例，一种是导入ETS CSV文件的，另一种是没有导入. <br/>

**在导入ETS CSV文件关灯的案例** <br/>
<pre>
msg.destination = "0/0/1"; 
msg.payload = false; 
return msg;
</pre>

**在没导入ETS CSV文件关灯的案例** <br/>
<pre>
msg.destination = "0/0/1"; 
msg.dpt = "1.001"; 
msg.payload = false; 
return msg;
</pre>

**在导入ETS CSV文件读取所有设备节点的案例** <br/>
如果不导入 ETS CSV文件，则无法向所有组发出读取请求，因为节点无法知道要向哪个设备发送读取请求。
<pre>
msg.readstatus = true; 
return msg;
</pre>




