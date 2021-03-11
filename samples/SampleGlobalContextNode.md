# Global Context Node Sample

This node exposes the group address received from the bus, to a **global variable**<br/>
You can write to the KNX BUS by simply update the global variable!<br/>

## Overview
Put a Global Context Node into the flow, then give it a name.<br/>
The name you give to the node, will become the global context variable's name.<br/>
That's all. For security reasons, please **change the default node name**<br/>
You can access the global variable by adding the suffix _READ to the node's name.<br/>
You can enable/disable the global context variable, or enable READONLY or READ/WRITE in the configuration window.<br/>
You can issue a KNX BUS write command, by simply modify the global variable name with suffix _WRITE and pass this object to it:<br/>

```javascript
{
    address,
    dpt, 
    payload
}
```

***After the commands have been executed, the global variable with suffix _WRITE is automatically emptied, not to infinitely repeat the commands.***

<br/>
<br/>

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/globalcontextnode.png" width="90%"><br/>


**Get the variable**
```javascript
// This function reads the variable
// Remember: add the string "_READ" after the node name to read the variable
let GroupAddresses = global.get("KNXContextBanana_READ") || [];

// Outputs the array, as example
node.send({payload:GroupAddresses});

// Get the Group Address object, having address 0/0/10
let Ga = GroupAddresses.find(a => a.address === "0/0/10");

// Outputs the object, as example
node.send({address: Ga.address, dpt:Ga.dpt, payload:Ga.payload});

// Do some testing and output some stuffs.
if (Ga.payload === true) return {payload : "FOUND AND TRUE"};
if (Ga.payload === false) return {payload : "FOUND AND FALSE"};
```

**Send KNX telegram via global variable**
```javascript
// This function writes the value to the KNX bus
let GroupAddressesSend = [];
GroupAddressesSend.push({address: "0/0/10", dpt:"1.001", payload:msg.payload});

// You can also avoid setting datapoint.
// This works gread if you have imported the ETS file, otherwise it'll guess the datapoint type by analyzing the payload
GroupAddressesSend.push({address: "0/0/11", payload:msg.payload});

// Remember: add the string "_WRITE" after the node name to write to the bus
global.set("KNXContextBanana_WRITE",GroupAddressesSend);
```


<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[{"id":"ababb834.9073","type":"knxUltimateGlobalContext","z":"8b3e8c9.35062f","server":"b60c0d73.1c02b","name":"KNXContextBanana","exposeAsVariable":"exposeAsVariableREADWRITE","x":130,"y":180,"wires":[]},{"id":"2954e7ea.f53988","type":"function","z":"8b3e8c9.35062f","name":"Write to the KNXContextBanana variable","func":"// This function writes the value to the KNX bus\nlet GroupAddresses = [];\nGroupAddresses.push ({address: \"0/0/10\", dpt:\"1.001\", payload:msg.payload});\n\n// You can also avoid setting datapoint.\n// This works gread if you have imported the ETS file, otherwise it'll guess the datapoint type by analyzing the payload\nGroupAddresses.push ({address: \"0/0/11\", payload:msg.payload});\n\n// Remember: add the string \"_WRITE\" after the node name to write to the bus\nglobal.set(\"KNXContextBanana_WRITE\",GroupAddresses);\n","outputs":0,"noerr":0,"initialize":"","finalize":"","x":360,"y":260,"wires":[]},{"id":"bd4380e3.8c1ea","type":"inject","z":"8b3e8c9.35062f","name":"True","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"true","payloadType":"bool","x":110,"y":240,"wires":[["2954e7ea.f53988"]]},{"id":"6fe61ccf.faa2f4","type":"inject","z":"8b3e8c9.35062f","name":"False","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"false","payloadType":"bool","x":110,"y":280,"wires":[["2954e7ea.f53988"]]},{"id":"269bf86a.34e9f8","type":"comment","z":"8b3e8c9.35062f","name":"Exposing the Group Addresses to the global context variable","info":"","x":260,"y":140,"wires":[]},{"id":"f9a6ff93.086a","type":"function","z":"8b3e8c9.35062f","name":"Read the KNXContextBanana variable","func":"// This function reads the variable\n// Remember: add the string \"_READ\" after the node name to read the variable\nlet GroupAddresses = global.get(\"KNXContextBanana_READ\") || [];\n\n// Outputs the array, as example\nnode.send({payload:GroupAddresses});\n\n// Get the Group Address object, having address 0/0/10\nlet Ga = GroupAddresses.find(a => a.address === \"0/0/10\");\n\n// Outputs the object, as example\nnode.send({address: Ga.address, dpt:Ga.dpt, payload:Ga.payload});\n\n// Do some testing and output some stuffs.\nif (Ga.payload === true) return {payload : \"FOUND AND TRUE\"};\nif (Ga.payload === false) return {payload : \"FOUND AND FALSE\"};\n\n","outputs":1,"noerr":0,"initialize":"","finalize":"","x":350,"y":380,"wires":[["f4109aa5.270e08"]]},{"id":"64c9e0f0.b13178","type":"inject","z":"8b3e8c9.35062f","name":"Read","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"true","payloadType":"bool","x":110,"y":380,"wires":[["f9a6ff93.086a"]]},{"id":"f4109aa5.270e08","type":"debug","z":"8b3e8c9.35062f","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","targetType":"full","statusVal":"","statusType":"auto","x":570,"y":380,"wires":[]},{"id":"bf16d5a9.073b6","type":"comment","z":"8b3e8c9.35062f","name":"Check global variable and do some stuffs","info":"","x":200,"y":340,"wires":[]},{"id":"b60c0d73.1c02b","type":"knxUltimate-config","host":"224.0.23.12","port":"3671","physAddr":"15.15.22","suppressACKRequest":false,"csv":"","KNXEthInterface":"Auto","KNXEthInterfaceManuallyInput":"","statusDisplayLastUpdate":false,"statusDisplayDeviceNameWhenALL":true,"statusDisplayDataPoint":true,"stopETSImportIfNoDatapoint":"fake","loglevel":"error","name":"Multicast","localEchoInTunneling":true,"delaybetweentelegrams":"","delaybetweentelegramsfurtherdelayREAD":""}]
</code>
</details>