# Change the KNX/IP Settings on the fly using setGatewayConfig

## PROGRAMMATICALLY CHANGE THE KNX/IP INTERFACE OR ROUTER PARAMETER ON THE FLY
With **msg.setGatewayConfig**, you can change the IP, Port, Physical Address and so on of your KNX/IP Interface or Router, previously set in the Config-Node<br/>
The Config-Node will change the settings and reconnect with new parameters.<br/>
Be careful, if you restart node-red, the new settings are reverted to the settings specified in the Config-Node.<br/>
ALL parameters are OPTIONAL <br>

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/setGatewayConfig.png" width="90%"><br/>

```javascript
// IP: IP of your KNX/IP Router or Interface
// Port: Port of your KNX/IP Router or Interface
// PhysicalAddress: Physical address your KNX/IP Router or Interface (this is not a Group Address, this is a physical address indicating the physical device in your KNX installation)
// BindToEthernetInterface: If you've set the config node to bind to one of your local Ethernet cards, you can reset it to "Auto" select the ethernet interface.
msg.setGatewayConfig={IP:"224.0.23.12",Port:3671,PhysicalAddress:"15.15.1",BindToEthernetInterface:"Auto"};
return msg;
```

**Copy this code and paste it into your flow**

<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[{"id":"2436d78a.f1c9b","type":"knxUltimate","z":"6899b9c9.1fbef","server":"123ea2c2.4a920d","topic":"0/0/10","dpt":"1.001","initialread":false,"notifyreadrequest":false,"notifyresponse":false,"notifywrite":true,"notifyreadrequestalsorespondtobus":false,"notifyreadrequestalsorespondtobusdefaultvalueifnotinitialized":"0","listenallga":false,"name":"Plafoniera soggiorno [switch]","outputtype":"write","outputRBE":false,"inputRBE":false,"x":420,"y":360,"wires":[[]]},{"id":"6c823fb9.517dc","type":"inject","z":"6899b9c9.1fbef","name":"","topic":"","payload":"true","payloadType":"bool","repeat":"","crontab":"","once":true,"onceDelay":"30","x":110,"y":360,"wires":[["ae993041.41ee8"]]},{"id":"ae993041.41ee8","type":"function","z":"6899b9c9.1fbef","name":"","func":"// You can change the IP, Port, etc.. of the KNX/IP interface/router set in the config-node\n// All parameters are OPTIONAL. If you don't change a parameter, it remain as originally set in the config-node.\n// BindToEthernetInterface: Currently, you can only set it to \"Auto\".\nmsg.setGatewayConfig={IP:\"224.0.23.12\",Port:3671,PhysicalAddress:\"15.15.1\",BindToEthernetInterface:\"Auto\"};\nreturn msg;","outputs":1,"noerr":0,"x":230,"y":360,"wires":[["2436d78a.f1c9b"]]},{"id":"6fdff2ff.9c5434","type":"comment","z":"6899b9c9.1fbef","name":"Change the configuration of the KNX/IP interface/router on the fly","info":"","x":270,"y":320,"wires":[]},{"id":"123ea2c2.4a920d","type":"knxUltimate-config","z":"","host":"224.0.23.12","port":"3671","physAddr":"15.15.22","suppressACKRequest":false,"csv":"\"Group name\"\t\"Address\"\t\"Central\"\t\"Unfiltered\"\t\"Description\"\t\"DatapointType\"\t\"Security\"\n\"Attuatori luci\"\t\"0/-/-\"\t\"\"\t\"\"\t\"\"\t\"\"\t\"Auto\"\n\"Luci primo piano\"\t\"0/0/-\"\t\"\"\t\"\"\t\"\"\t\"\"\t\"Auto\"\n\"Luce camera da letto\"\t\"0/0/1\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-8\"\t\"Auto\"\n\"Luce loggia camera da letto\"\t\"0/0/2\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce camera armadi\"\t\"0/0/3\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce bagno grande\"\t\"0/0/4\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce loggia bagno grande\"\t\"0/0/5\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce specchio bagno grande (switch)\"\t\"0/0/6\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce lavanderia\"\t\"0/0/7\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce specchio lavanderia (switch)\"\t\"0/0/8\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce studio\"\t\"0/0/9\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Plafoniera soggiorno (switch)\"\t\"0/0/10\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"","KNXEthInterface":"Auto","KNXEthInterfaceManuallyInput":"","statusDisplayLastUpdate":false,"statusDisplayDeviceNameWhenALL":false,"statusDisplayDataPoint":false}]
</code>
</details>

