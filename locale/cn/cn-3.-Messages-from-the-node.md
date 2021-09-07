## 从设备节点接收消息

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>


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