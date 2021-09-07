## 从看门狗节点的输出的消息

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

每当 WatchDog 节点从流中的 knx-ultimate 节点之一收到错误时，或者每当内部 Watchdog 拦截 KNX 总线通信错误时，它都会发出一条消息。<br />

**看门狗节点自连接问题**

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/7.-WatchDog-Configuration" target="_blank">Please see here.</a>

```javascript
msg = {
        type:"BUSError" 
        checkPerformed: "Ethernet" for basic check, or "Eth+KNX" for full check. 
        nodeid: "23HJ.2355" // (这个node ID导致错误,因此可以在node-red的搜索框里搜索这个id)
        payload: true
        description: 
    } 
```
<br/>

**如果 KNX-Ultimate 节点之一出现问题**

```javascript
msg = {
        type:"NodeError" 
        checkPerformed: "Self KNX-Ultimate node reporting a red color status"
        nodeid: "23HJ.2355" // (这个node ID导致错误,因此可以在node-red的搜索框里搜索这个id)
        payload: true
        description: // (KNX-Ultimate 会在这里报告错误)
        completeError:{
            nodeid: "23HJ.2355" // (这个node ID导致错误,因此可以在node-red的搜索框里搜索这个id)
            topic: "0/1/1" // (你也可以在knx-ultimate中设置主题名)
            devicename: "Kitchen Light"
            GA: "0/1/1"

        }
    }
```
<br/>

**通过 setGatewayConfig 调用新的网关配置**

```javascript
msg = {
        type:"setGatewayConfig" 
        checkPerformed: "The Watchdog node changed the gateway configuration."
        nodeid: "23HJ.2355" 
        payload: true
        description: "New Config issued to the gateway. IP:224.0.23.12 Port:3671 PhysicalAddress:15.15.1 BindLocalInterface:Auto"
        completeError:""
    }
```
<br/>

**强制连接/断开**

```javascript
msg = {
        type:"connectGateway" 
        checkPerformed: "The Watchdog issued a connection/disconnection to the gateway."
        nodeid: "23HJ.2355" // (这个node ID发出链接和断开的消息,因此可以在node-red的搜索框里搜索这个id)
        payload: true //  如果请求链接则为true,  如果请求断开链接则为false
        description: "Connection"
        completeError:""
    } 
```
<br/>

