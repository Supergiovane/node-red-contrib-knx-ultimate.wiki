<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->

## KNX-ULTIMATE 设备节点配置说明
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **网关**

  > 选择 KNX IP 网关.

- **组地址.**

  > 组地址。 示例 0/0/1，要读/写的 KNX 组地址。也可以通过传递输入 msg 来覆盖它 
```javascript
msg.destination</code>

- **数据类型**

  > KNX 定义的数据类型 (DPT). 可以通过使用 
```javascript
msg.dpt</code>自定义组地址.</dd>

- **通用模式（监听所有组地址）**

  > 该节点将对所有组地址做出反应。 作为输入，将通知一条消息，其中包含使用 ETS csv 文件中指定的数据点正确解码的有效负载。 作为输出，它使用 ETS csv 文件中指定的正确数据点自动解码数据。
  > **如果您尚未导入 ETS csv 文件**，则该节点充当盲接收器/发射器。 在这种情况下，除了有效数据之外，您还需要指定要传输到 KNX 总线的数据类型。 一旦来自 KNX 总线的电报到达，除了 RAW 数据报，节点将尝试自动解码数据报并输出有效数据。

- **节点名称**

  > 给节点起个别名，方便记忆

- **主题**
  > 节点的主题. 如果为空，将使用 _组地址_ 值。

## 高级选项

---

- **输入直通**

  > <code>NO</code> 输入的信息不会直通到输出<br/>
  > <code>Yes</code> 输入的信息会直通到输出<br/>
  > <code>Yes, 但将输入消息放入输出消息的 msg.inputmessage 属性中</code> 输入消息将与输出消息合并，但会合并到单独的 msg.inputmessage 属性中。 如果输入消息的属性名称与 knx-ultimte 输出消息属性冲突，这将非常有用。


### 输出（发送 KNX 数据报至总线）

- **输出类型**

  > <code>写入</code><br/> 节点会将
```javascript
msg.payload
```作为“写入”消息（标准）发送到 KNX 总线。 <br/>
  > <code>响应</code><br/> 节点会将 
```javascript
msg.payload</code>作为“响应”消息发送到 KNX 总线（如果您希望创建自己的“响应”，以响应读取请求）。<br/>
  > <code>读取</code><br/> 节点将向 KNX 总线发送“读取”请求（然后您将期望来自被查询设备的“响应”类型的电报）。<br/>
  > <code>没有输出. 仅更新（更新值而不向 KNX 总线发送任何电报）
```：<br/>不会向 KNX 总线发送任何内容。 只有属于同一组地址的所有节点的数据才会被更新。 这在虚拟设备中很有用。 请参阅 wiki 中的示例。<br/>
  

- **仅在更改时才将数据发送到 KNX 总线（RBE 过滤器）**

  > RBE (异常报告) 过滤器，仅当数据发生变化时才传递数据。 仅当接收到的
```javascript
msg.payload
```与当前值不同时，设备节点才会写入到 KNX 总线。 例如，如果厨房灯亮起 (true) 并且您再次向节点发送 msg.payload=true ，则该值将不会再次写入总线。 这对于避免发生数据循环很有用。


### 输入 (监听来自 KNX 总线的数据报)

- **在连接/重新连接时发送 GrpValue 读取一次数据**
  > 在连接/重新连接时，节点将向 <b>组地址</b> 上指定的组地址发送“读取”请求，或者，如果 <i>通用模式（监听所有组地址）（使用 ETS 文件） </i> 被选中，在 ETS csv 文件中所有的组地址都会被读取。
  > KNX-Ultimate 将组地址的所有值保存在文件中，并且在 node-red 断开/重新连接/重新启动时，它们将再次可供所有节点使用。 您可以选择是从总线上读取还是从文件中读取节点值，或者从文件中读取节点值，如果没有文件，则从总线上读取。 如果您还选择了“GroupValue 响应事件”，则该值会从节点中发送出去。

- **仅当 KNX 总线的数据发生变化时才做出反应（RBE 过滤器）**

  > RBE（异常报告）过滤器仅在来自总线上的 KNX 电报发生更改时才传递流上的数据。 仅当接收到的 KNX 电报与当前节点中的数据（msg.payload）不同时，节点才会接收数据。 这对于避免数据循环很有用。

- **反馈组地址写入的事件**

  > 当选中时，节点会传输总线上的写入的事件数据（默认选项，经常用）

- **反馈组地址响应的事件**

  > 当选中时，节点会传输总线上的响应的事件数据（最好选上，配合读取一起用，用以更新状态）

- **反馈组地址读取的事件**

  > 当选中时，节点会传输总线上的读取事件的数据（这个一般不常用）

- **自动发送节点值作为对 KNX 总线的响应**
  > 仅在未选择“通用模式（侦听所有组地址）”时启用，它与 **反馈组地址读取的事件** 一起使用。 选中时，每当节点收到来自总线的读取请求时，它都会向 KNX 总线发送一个响应，其中包含存储的输出。 如果该值未知/未初始化，它会发送您在文本框中选择的默认值。

---

## 自定义 KNX 数据格式

此部分允许操作来自 KNX总线上的数据并且可以格式化输出到流。</p>
### 数值 

- **乘**

    > 乘以或除以该值。

- **小数**

    > 选择要保留的小数位数。（四舍五入）

- **负数**

    > 如果这些没有意义，有时可能需要操纵负值。 例如，如果您有一台关闭的洗衣机，并且连接了一个功率计，有时功率计会显示负值，例如 -0.4 瓦。 使用此选项，您可以在每次值为负时发送 0。

<br/>
<br/>

---

# 从设备节点接收消息


假设已经给节点填好了组地址和数据类型，下面是节点接收消息的模板


```javascript

msg = {
    topic: "0/1/2" // (节点的主题，如果没有设置则为组地址)
    payload: false 
    previouspayload: true // (上一个数据.)
    payloadmeasureunit: "%" // (数据单位)
    payloadsubtypevalue: "Start" // (子类型解析, 例如, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm)
    devicename: "Dinning table lamp" // (节点的名称)
    knx: 
        event: "GroupValue_Write" // (也可以是 "GroupValue_Response",  "GroupValue_Read")
        dpt: "1.001"
        dptdesc: "Humidity" // (数据单位介绍)
        source: "15.15.22"
        destination: "0/1/2" // (组地址)
        rawValue: buffer[1]raw // (如果为 "GroupValue_Read"则为null)
            0: 0x0 // (这是未解析的数据)
    }},
    emulate : true // 如果网关地址填写的是emulate，则这里是true
 
```
<br/>

## 从设备节点接收消息 "通用模式 (监听所有组地址)"
有两种方式: 导入ETS里群组地址文件或者没有导入 <br/>
 <b>强烈建议</b>导入群组文件。 如果导入文件以后，节点会自动解析设备的名称和数据类型，看起来更加直观<br/>
如果没有导入，节点不会解析数据，只显示输出结果，这样就很混乱，不知道这个数据代表什么意义<br/>


```javascript

msg = {
    topic: "0/1/2" // (Contains the Group Address of the incoming telegram)
    payload: false // (Automatically decoded telegram. If you've <b>not imported the ETS file</b>, the node will try to decode the telegram <b>but you can obtain an erroneus value</b>)
    payloadmeasureunit: "%" // (payload's measure unit)
    payloadsubtypevalue: "Start" // (Subtype's decoded value, for exampe, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm.)
    devicename: "(First Floor->Dinning Room) Dinning table lamp" // (the node will output the complete path of your house, including the device name, or the node's name in case you've <b>not imported the ETS file</b> )) 
    knx: 
        event: "GroupValue_Write" // (or "GroupValue_Response", or "GroupValue_Read")
        dpt: "1.001" // (If you've <b>not imported the ETS file</b>, this represents the datapoint used to try to decode the telegram)
        dptdesc: "Humidity" // (payload's measure unit description)
        source: "15.15.22"
        destination: "0/1/2" // (Contains the Group Address of the incoming telegram, same as topic)
        rawValue: buffer[1]raw // (or null, if "GroupValue_Read")
            0: 0x0 // (This is the RAW undecoded value)
    }},
    emulate : true // If the gateway is in simulation mode (see the gateway documentation), otherwise this property is not present.
 
```
<br/>

## 输出信息到虚拟设备

这是一个案例 [Virtual Device](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Virtual-Device)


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


---

# INPUT FLOW MESSAGE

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

**msg.resetRBE**<br/> pass msg.resetRBE = true to a device node, to reset both input and output RBE filter on that particular node.<br/>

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

```javascript

msg.payload = true; 
return msg;

```

**绝对调光** <br/>

```javascript

msg.payload = 30; 
return msg;

```

**发送文本消息到显示界面** <br/>

```javascript

msg.payload = "Output Tem. 35°C"; 
return msg;

```

**读取状态** <br/>

```javascript

// 你需要勾选 **反馈响应事件** 的选项，这样才会从总线上收到响应的消息.
msg.readstatus = true;
return msg;

```

**向总线发送原始值（RAW DATA）** <br/>

如果要发送原始数据到总线上, 在发送的消息内需要使用 ***writeraw*** 和 ***bitlenght*** 属性。<br/>
在这个案例中, 在属性窗口中设置的 *数据类型* 将被忽略<br/>
在knx-ultimate前面放置一个函数节点，粘贴下面的代码:

```javascript

// 对于 bitlenght 不等于缓冲区 bytelenght * 8 的数据点类型，bitlenght 是必需的。 dpt 1（bitlength 1）、2（bitlenght 2）和 3（bitlenght 4）。
// 将原始缓冲区写入位长为 1 的 dpt 为 1 的组地址（例如开灯 = true = Buffer<01>）
msg.event = "GroupValue_Write";
msg.writeraw = Buffer.from('01', 'hex'); // Put '00' instead of '01' to switch off the light.
msg.bitlenght = 1;
return msg;

// 发送温度数据的案例 (uncomment below and comment above)
// 使用数据类型 dpt 9 将组地址写入原始缓冲区 (e.g temperature 18.4 °C = Buffer<0730>) 
msg.event = "GroupValue_Write";
// msg.writeraw = Buffer.from('0730', 'hex');
// msg.bitlenght = 1;
// return msg;

```

**只更新节点的数据不发送到总线上** <br/>

```javascript

msg.event = "Update_NoWrite";
msg.payload = true;
return msg;

```

## 将节点设置为“通用模式”控制 KNX 设备（监听所有组地址）
有两种案例，一种是导入ETS CSV文件的，另一种是没有导入. <br/>

**在导入ETS CSV文件关灯的案例** <br/>

```javascript

msg.destination = "0/0/1"; 
msg.payload = false; 
return msg;

```

**在没导入ETS CSV文件关灯的案例** <br/>

```javascript

msg.destination = "0/0/1"; 
msg.dpt = "1.001"; 
msg.payload = false; 
return msg;

```

**在导入ETS CSV文件读取所有设备节点的案例** <br/>
如果不导入 ETS CSV文件，则无法向所有组发出读取请求，因为节点无法知道要向哪个设备发送读取请求。

```javascript

msg.readstatus = true; 
return msg;

```


## 其他文章
* [网关配置](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/1.-Gateway-configuration)
* [设备节点数据保护 CIRCULAR REFERENCE PROTECTION and FLOOD PROTECTION](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)
* *案例*
  * [设备节点案例](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-SamplesHome)

<br/>
<br/>
<p>
    <table style="font-size:12px">
        <tr>
        <th colspan="2" style="font-size:14px">节点状态颜色说明</th>
        </tr>
        <tr>
        <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greendot.png"></img></td>
        <td> GroupValue 写入</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greenring.png"></img></td>
            <td>数据循环保护。 <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Protections" target="_blank">请参阅这个页面</a></td>
        </tr>
        <tr>
        <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/bluedot.png"></img></td>
        <td>GroupValue 响应</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/bluering.png"></img></td>
            <td>自动发送节点值作为对 BUS 的响应。 <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Virtual-Device" target="_blank">请参阅虚拟设备。</a></td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greudot.png"></img></td>
            <td>GroupValue 读取</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greyring.png"></img></td>
            <td>RBE 过滤器: 没有发送电报。</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/reddot.png"></img></td>
            <td>错误或断开连接。</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/redring.png"></img></td>
            <td>由于循环引用组地址，节点已禁用。 <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Protections" target="_blank">请参阅这个页面。</a></td>
        </tr>
    </table>
</p>