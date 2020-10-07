# Unifi switch - POE On/Off

KNX-Ultimate can turn on or off POE on a single port or multiple port of an unifi switch<br/>
To make this possible, you need an unifi controller, an unifi switch and the node [node-red-contrib-unifi](https:flows.nodered.org/node/node-red-contrib-unifi)<br/>

## Switch on/off the port number 2 of an Unifi Flex Switch

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/UnifiPOE.png" width="80%"><br/>

Firs of all, configure the unifi node, by setting the IP, username and password of your unifi controller.
Then open the function node and do the following: 
Write the unifi switch "id" field, in the sDevice_id field. Then write the port number in the "port_idx" field. 

**Copy this code and paste it into your flow**

<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[{"id":"4ffefc3a.15ac24","type":"Unifi","z":"47ea2587.b20404","name":"","ip":"192.168.1.3","port":8443,"site":"default","command":"70","unifios":false,"x":270,"y":140,"wires":[["e7b6d123.c8b66"]]},{"id":"9edf64c6.6b8948","type":"inject","z":"47ea2587.b20404","name":"Discovery","topic":"","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":140,"wires":[["4ffefc3a.15ac24"]]},{"id":"e7b6d123.c8b66","type":"debug","z":"47ea2587.b20404","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","targetType":"full","x":390,"y":140,"wires":[]},{"id":"3a7720a1.d4016","type":"function","z":"47ea2587.b20404","name":"POE switch tavernetta true/false","func":"// Write the unifi switch \"id\" field, in the sDevice_id field.\n// Then write the port number in the \"port_idx\" field. \n// In this example, the port number is 2\nvar sDevice_id=\"5f7c38bec8e7bd15a8d20fdc\";\n\n// You can control more than one port at the same time, by\n// by replacing \"port_overrides:\" section of the JSON with\n// a comma separated list of ports, like this:\n// port_overrides: [\n// {\"port_idx\": 2, \"poe_mode\": sPOE },\n// {\"port_idx\": 3, \"poe_mode\": sPOE },\n// {\"port_idx\": 4, \"poe_mode\": sPOE }\n// ]\n\nvar sPOE = \"auto\";\nif (msg.payload === true){\n    // POE on\n     sPOE =\"auto\";\n}else\n{\n    // POE off\n    sPOE =\"off\";\n}\nmsg.payload = { command: \"setPortProfiles\",\ndevice_id: sDevice_id, \n\nport_overrides: [\n{\"port_idx\": 2, \"poe_mode\": sPOE }\n\n]}; // You can add many ports you want, just add another row, separated by a comma.\n\nreturn msg;","outputs":1,"noerr":0,"x":430,"y":260,"wires":[["4ffefc3a.15ac24"]]},{"id":"bd73c5c2.ba429","type":"comment","z":"47ea2587.b20404","name":"Press \"Discovery\" and see the debug message. Grab the switch \"ID\" field","info":"","x":300,"y":100,"wires":[]},{"id":"feed08b3.892208","type":"comment","z":"47ea2587.b20404","name":"Paste the Switch ID in the function and select the port number. Then attach a knx-ultimate. You're done.","info":"","x":390,"y":220,"wires":[]},{"id":"d963327e.7c3b3","type":"knxUltimate","z":"47ea2587.b20404","server":"be65063d.13f6d","topic":"12/0/1","outputtopic":"","dpt":"1.001","initialread":false,"notifyreadrequest":false,"notifyresponse":false,"notifywrite":true,"notifyreadrequestalsorespondtobus":false,"notifyreadrequestalsorespondtobusdefaultvalueifnotinitialized":"0","listenallga":false,"name":"Unifi switch, port 2","outputtype":"write","outputRBE":false,"inputRBE":false,"formatmultiplyvalue":1,"formatnegativevalue":"leave","formatdecimalsvalue":999,"passthrough":"no","x":130,"y":260,"wires":[["3a7720a1.d4016"]]},{"id":"be65063d.13f6d","type":"knxUltimate-config","z":"","host":"224.0.23.12","port":"3671","physAddr":"15.15.22","suppressACKRequest":false,"csv":"","KNXEthInterface":"Auto","KNXEthInterfaceManuallyInput":"","statusDisplayLastUpdate":true,"statusDisplayDeviceNameWhenALL":true,"statusDisplayDataPoint":false,"stopETSImportIfNoDatapoint":"stop","loglevel":"debug","name":"Multicast KNX Gateway","localEchoInTunneling":true,"delaybetweentelegrams":"50","delaybetweentelegramsfurtherdelayREAD":"1"}]
</code>
</details>