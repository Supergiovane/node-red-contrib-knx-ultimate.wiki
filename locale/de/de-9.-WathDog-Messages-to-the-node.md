# FLOW MESSAGE

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

The WatchDog node accepts flow's input and transmits flow's output. Below, an explanation of the message's format to be sent to or trasmitted from the node.


## START AND STOP THE WATCHDOG
To start and stop the watchdog, you can pass this as message to the node<br/>

**START WATCHDOG** <br/>
<pre>
// Start the WatchDog
msg.start = true;
return msg;
</pre>

**STOP WATCHDOG** <br/>
<pre>
// Start the WatchDog
msg.start = false;
return msg;
</pre>


## CHANGE THE KNX/IP ROUTER/INTERFACE SETTINGS ON THE FLY

With **msg.setGatewayConfig**, you can change the IP, Port, Physical Address and so on of your KNX/IP Interface or Router, previously set in the Config-Node<br/>
The Config-Node will change the settings and reconnect with new parameters.<br/>
Be careful, if you restart node-red, the new settings are reverted to the settings specified in the Config-Node.<br/>
ALL parameters are OPTIONAL <br/>
Please <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank">see here for other examples.</a>.

```javascript
// IP: IP of your KNX/IP Router or Interface
// Port: Port of your KNX/IP Router or Interface
// PhysicalAddress: Physical address your KNX/IP Router or Interface (this is not a Group Address, this is a physical address indicating the physical device in your KNX installation)
// BindToEthernetInterface: "Auto" (for automatic detection) or the ethernet interface name, for example "en0".
// All these parameters are optional
msg.setGatewayConfig={IP:"224.0.23.12",Port:3671,PhysicalAddress:"15.15.1",BindToEthernetInterface:"Auto"};
return msg;
```

All properties are optional. For example, to only change the IP:

```javascript
// IP: IP of your KNX/IP Router or Interface
msg.setGatewayConfig={IP:"224.0.23.12"};
return msg;
```

**FORCE GATEWAY'S DISCONNECTION AND DISABLE AUTO RECONNECTION ATTEMPTS** <br/>

```javascript
// Force the gateway's disconnection from the BUS and stop the reconnection's attempts.
msg.connectGateway = false;
return msg;
```

**FORCE GATEWAY'S CONNECTION AND ENABLE THE AUTO RECONNECTION ATTEMPTS** <br/>

```javascript
// Force the gateway's connection to the BUS and activate the reconnection's attempts.
msg.connectGateway = true;
return msg;
```




