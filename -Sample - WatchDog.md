# WATCHDOG NODE

## Email Notification if the BUS connection is broken and useful samples

You can enjoy using wht WatchDog by notify you if a KNX Bus error occurs. You can start/stop the watchdog manually, or you can switch to a backup KNX/IP Router in case the main fails.<br/>
Please read the WatchDog related Wiki (points 7, 8, and 9 on the right wiki navigation's panel).<br/>
In this sandbox example, you can learn how to manually start/stop the watchdog, how to manually change the knx-ultimate gateway configuration and how to send, for example, an email in case of KNX connection problem and how to, for example, change the KNX Gateway configuration to a backup Gateway.<br/>


<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/setGatewayConfig_WatchDog2.png" width="90%"><br/>

**Copy this code and paste it into your flow**

<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[{"id":"edf47b8a.16d5","type":"debug","z":"fa6939af.dfcdf8","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","targetType":"full","x":810,"y":200,"wires":[]},{"id":"c2e8450c.5b98c","type":"inject","z":"fa6939af.dfcdf8","name":"Start Watchdog","topic":"","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":320,"wires":[["6caa4aa5.253a64"]]},{"id":"35f30ac4.4606ae","type":"inject","z":"fa6939af.dfcdf8","name":"Switch to main","topic":"","payload":"true","payloadType":"bool","repeat":"","crontab":"","once":false,"onceDelay":"30","x":140,"y":140,"wires":[["8b9f12fe.4bafc8"]]},{"id":"8b9f12fe.4bafc8","type":"function","z":"fa6939af.dfcdf8","name":"Main KNX/IP Router","func":"// You can change the IP, Port, etc.. of the KNX/IP interface/router set in the config-node\n\n// IP: IP of your KNX/IP Router or Interface\n// Port: Port of your KNX/IP Router or Interface\n// PhysicalAddress: Physical address your KNX/IP Router or Interface (this is not a Group Address, this is a physical address indicating the physical device in your KNX installation)\n// BindToEthernetInterface: \"Auto\" (for automatic detection) or the ethernet interface name, for example \"en0\".\n// All parameters are OPTIONAL. If you don't change a parameter, it remain as originally set in the config-node.\n\nmsg.setGatewayConfig={IP:\"192.168.1.22\",Port:3671,PhysicalAddress:\"15.15.1\",BindToEthernetInterface:\"en0\"};\nreturn msg;","outputs":1,"noerr":0,"x":360,"y":140,"wires":[["aa2ff2e0.fe8038"]]},{"id":"b8699eb4.206698","type":"comment","z":"fa6939af.dfcdf8","name":"Adjust the KNX/IP params in the functions, manually switch KNX/IP Router and see what appens","info":"","x":370,"y":100,"wires":[]},{"id":"3b33507e.5c71f","type":"function","z":"fa6939af.dfcdf8","name":"Backup KNX/IP Router","func":"// You can change the IP, Port, etc.. of the KNX/IP interface/router set in the config-node\n\n// IP: IP of your KNX/IP Router or Interface\n// Port: Port of your KNX/IP Router or Interface\n// PhysicalAddress: Physical address your KNX/IP Router or Interface (this is not a Group Address, this is a physical address indicating the physical device in your KNX installation)\n// BindToEthernetInterface: If you've set the config node to bind to one of your local Ethernet cards, you can reset it to \"Auto\" select the ethernet interface.\n\n// All parameters are OPTIONAL. If you don't change a parameter, it remain as originally set in the config-node.\n// BindToEthernetInterface: Currently, you can only set it to \"Auto\".\nmsg.setGatewayConfig={IP:\"224.0.23.12\",Port:3671,PhysicalAddress:\"15.15.1\",BindToEthernetInterface:\"Auto\"};\nreturn msg;","outputs":1,"noerr":0,"x":360,"y":180,"wires":[["aa2ff2e0.fe8038"]]},{"id":"12bf0748.dfcde9","type":"inject","z":"fa6939af.dfcdf8","name":"Switch to backup","topic":"","payload":"true","payloadType":"bool","repeat":"","crontab":"","once":false,"onceDelay":"30","x":140,"y":180,"wires":[["3b33507e.5c71f"]]},{"id":"8e4a5055.e5857","type":"comment","z":"fa6939af.dfcdf8","name":"Start/Stop the Watchdog. Enjoy.","info":"","x":170,"y":280,"wires":[]},{"id":"aa2ff2e0.fe8038","type":"knxUltimateWatchDog","z":"fa6939af.dfcdf8","server":"d5e285cc.d63828","topic":"12/0/0","maxRetry":6,"retryInterval":"5","name":"","autoStart":true,"x":620,"y":240,"wires":[["edf47b8a.16d5","ed5f94ad.b38a4","1e4a0b.61ea55f6"]]},{"id":"71c80bf1.20d52c","type":"inject","z":"fa6939af.dfcdf8","name":"Stop Watchdog","topic":"","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":360,"wires":[["4c18ebe.98ca514"]]},{"id":"6caa4aa5.253a64","type":"function","z":"fa6939af.dfcdf8","name":"Start","func":"return {start:true};","outputs":1,"noerr":0,"x":410,"y":320,"wires":[["aa2ff2e0.fe8038"]]},{"id":"4c18ebe.98ca514","type":"function","z":"fa6939af.dfcdf8","name":"Stop","func":"return {start:false};","outputs":1,"noerr":0,"x":410,"y":360,"wires":[["aa2ff2e0.fe8038"]]},{"id":"ed5f94ad.b38a4","type":"function","z":"fa6939af.dfcdf8","name":"Email","func":"// You can send an Email to your KNX installer\nreturn msg;","outputs":1,"noerr":0,"x":810,"y":240,"wires":[[]]},{"id":"1e4a0b.61ea55f6","type":"function","z":"fa6939af.dfcdf8","name":"Backup KNX/IP Router","func":"// You can switch to a backup KNX/IP Router\nmsg.setGatewayConfig={IP:\"224.0.23.12\",Port:3671,PhysicalAddress:\"15.15.1\",BindToEthernetInterface:\"Auto\"};\nreturn msg;","outputs":1,"noerr":0,"x":860,"y":280,"wires":[[]]},{"id":"d5e285cc.d63828","type":"knxUltimate-config","z":"","host":"224.0.23.12","port":"3671","physAddr":"15.15.23","suppressACKRequest":false,"csv":"","KNXEthInterface":"en9","KNXEthInterfaceManuallyInput":"pera","statusDisplayLastUpdate":true,"statusDisplayDeviceNameWhenALL":false,"statusDisplayDataPoint":false}]
</code>
</details>

## Change the KNX/IP Settings on the fly using setGatewayConfig of the WatchDog Node

With **msg.setGatewayConfig**, you can change the IP, Port, Physical Address and so on of your KNX/IP Interface or Router, previously set in the Config-Node<br/>
The Config-Node will change the settings and reconnect with new parameters.<br/>
Be careful, if you restart node-red, the new settings are reverted to the settings specified in the Config-Node.<br/>
ALL parameters are OPTIONAL <br/>
Please use the **WatchDog** node for that.<br/>


<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/setGatewayConfig_WatchDog.png" width="90%"><br/>

```javascript
// IP: IP of your KNX/IP Router or Interface
// Port: Port of your KNX/IP Router or Interface
// PhysicalAddress: Physical address your KNX/IP Router or Interface (this is not a Group Address, this is a physical address indicating the physical device in your KNX installation)
// BindToEthernetInterface: "Auto" (for automatic detection) or the ethernet interface name, for example "en0".
// All these parameters are optional

msg.setGatewayConfig={IP:"224.0.23.12",Port:3671,PhysicalAddress:"15.15.1",BindToEthernetInterface:"Auto"};
return msg;
```

**Copy this code and paste it into your flow**

<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[{"id":"39b1ef7.17d501","type":"inject","z":"9502b3c8.f19e3","name":"","topic":"","payload":"true","payloadType":"bool","repeat":"","crontab":"","once":true,"onceDelay":"30","x":130,"y":460,"wires":[["2ce4d708.ba5de8"]]},{"id":"2ce4d708.ba5de8","type":"function","z":"9502b3c8.f19e3","name":"","func":"// You can change the IP, Port, etc.. of the KNX/IP interface/router set in the config-node\n\n// IP: IP of your KNX/IP Router or Interface\n// Port: Port of your KNX/IP Router or Interface\n// PhysicalAddress: Physical address your KNX/IP Router or Interface (this is not a Group Address, this is a physical address indicating the physical device in your KNX installation)\n// BindToEthernetInterface: \"Auto\" (for automatic detection) or the ethernet interface name, for example \"en0\".\n// All parameters are OPTIONAL. If you don't change a parameter, it remain as originally set in the config-node.\n\nmsg.setGatewayConfig={IP:\"224.0.23.12\",Port:3671,PhysicalAddress:\"15.15.1\",BindToEthernetInterface:\"Auto\"};\nreturn msg;","outputs":1,"noerr":0,"x":250,"y":460,"wires":[["2e1e57a9.763a5"]]},{"id":"9b756bbc.46205","type":"comment","z":"9502b3c8.f19e3","name":"Change the configuration of the KNX/IP interface/router on the fly","info":"","x":290,"y":420,"wires":[]},{"id":"2e1e57a9.763a5","type":"knxUltimateWatchDog","z":"9502b3c8.f19e3","server":"d5e285cc.d63828","topic":"12/0/0","maxRetry":6,"retryInterval":"5","name":"","x":420,"y":460,"wires":[[]]},{"id":"d5e285cc.d63828","type":"knxUltimate-config","z":"","host":"224.0.23.12","port":"3671","physAddr":"15.15.23","suppressACKRequest":false,"csv":"","KNXEthInterface":"en9","KNXEthInterfaceManuallyInput":"pera","statusDisplayLastUpdate":true,"statusDisplayDeviceNameWhenALL":false,"statusDisplayDataPoint":false}]
</code>
</details>

