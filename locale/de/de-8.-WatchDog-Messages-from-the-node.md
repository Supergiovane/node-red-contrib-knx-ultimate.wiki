## MESSAGE OUTPUT FROM THE WATCHDOG

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

The WatchDog node outs a message whenever it receives an error from one of your knx-ultimate node in your flows, or whenever the internal Watchdog intercepts a KNX Bus communication error.<br />

**In case of Watchdog self connection problem**

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-7.-WatchDog-Configuration" target="_blank">Please see here.</a>

```javascript
msg = {
        type:"BUSError" 
        checkPerformed: "Ethernet" for basic check, or "Eth+KNX" for full check. 
        nodeid: "23HJ.2355" // (The node ID causing the error, so you can find it using node-red "search" funtion)
        payload: true
        description: // (whatever error description)
    } 
```
<br/>

**In case of one of your KNX-Ultimate nodes is in trouble**

```javascript
msg = {
        type:"NodeError" 
        checkPerformed: "Self KNX-Ultimate node reporting a red color status"
        nodeid: "23HJ.2355" // (The node ID causing the error, so you can find it using node-red "search" funtion)
        payload: true
        description: // (KNX-Ultimate node reports his error here)
        completeError:{
            nodeid: "23HJ.2355" // (The node ID causing the error, so you can find it using node-red "search" funtion)
            topic: "0/1/1" // (or the custom topic you set in the knx-ultimate node)
            devicename: "Kitchen Light"
            GA: "0/1/1"

        }
    }
```
<br/>

**In case of a new gateway configuration is called via setGatewayConfig**

```javascript
msg = {
        type:"setGatewayConfig" 
        checkPerformed: "The Watchdog node changed the gateway configuration."
        nodeid: "23HJ.2355" // (The node ID issuing the setGatewayConfig, so you can find it using node-red "search" funtion)
        payload: true
        description: "New Config issued to the gateway. IP:224.0.23.12 Port:3671 PhysicalAddress:15.15.1 BindLocalInterface:Auto"
        completeError:""
    }
```
<br/>

**Forced connection/disconnection**

```javascript
msg = {
        type:"connectGateway" 
        checkPerformed: "The Watchdog issued a connection/disconnection to the gateway."
        nodeid: "23HJ.2355" // (The node ID issuing the connection/disconnection request, so you can find it using node-red "search" funtion)
        payload: true // true if you requested the connection, false if you requested the disconnection
        description: "Connection"
        completeError:""
    } 
```
<br/>
