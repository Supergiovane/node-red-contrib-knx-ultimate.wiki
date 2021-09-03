# SCENE CONTROLLER NODE SAMPLES

The scene controller works like a real KNX scene controller.<br/>
It can Recall a pre-defined scene, either via a value received from a KNX Bus, or via message flow.<br/>
It can Save a scene as well, by reading the values of KNX devices and saving it to a file. The "Save scene" can be triggered either via a value received from a KNX Bus, or via message flow.<br/>

## Use of stand alone scene controller

**Remember**: You should normally use the datapoint 18.001 to handle scenes (for example using payload: **{save_recall:0, scenenumber:1}** to recall scene number 1 and **{save_recall:1, scenenumber:1}** to save scene number 1). But you can trigger a scene with any datapoint. For example to trigger a scene or save a scene via a DIM command, put in the scene recall or scene save **trigger value**, the correct object for dimming ({decr_incr:1,data:5} for dim increase, {decr_incr:0,data:5} for dim decrease)<br/>
***The scene node saves the updated values of all actuators belonging to the scene.***

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/SceneControllerSample1.png" width="90%"><br/>


**Copy this code and paste it into your flow**

<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[
    {
        "id": "ed211117.1dfac",
        "type": "knxUltimateSceneController",
        "z": "06cf8c6fe851b22f",
        "server": "67308f4f.15f4e8",
        "name": "Recall: Gira pushbutton 1/Save: MDT tastsensor 2",
        "outputtopic": "",
        "topic": "0/0/7",
        "dpt": "18.001",
        "topicTrigger": "{save_recall:0, scenenumber:1}",
        "topicSave": "0/0/8",
        "dptSave": "18.001",
        "topicSaveTrigger": "{save_recall:1, scenenumber:1}",
        "propertyType": {},
        "rules": [
            {
                "topic": "0/1/1",
                "devicename": "Table licht",
                "dpt": "1.001",
                "send": "true"
            },
            {
                "topic": "wait",
                "devicename": "Wait some time",
                "dpt": "1.001",
                "send": "2000"
            },
            {
                "topic": "0/1/2",
                "devicename": "Applique Wohnzimmer",
                "dpt": "1.001",
                "send": "false"
            },
            {
                "topic": "0/0/22",
                "devicename": "Licht Kuche brightness value",
                "dpt": "5.001",
                "send": "70"
            }
        ],
        "x": 610,
        "y": 160,
        "wires": [
            [
                "7e65bfe1.c34ac8"
            ]
        ]
    },
    {
        "id": "7e65bfe1.c34ac8",
        "type": "debug",
        "z": "06cf8c6fe851b22f",
        "name": "",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "x": 870,
        "y": 160,
        "wires": []
    },
    {
        "id": "1545cdc3.fb4baa",
        "type": "inject",
        "z": "06cf8c6fe851b22f",
        "name": "",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 80,
        "y": 140,
        "wires": [
            [
                "a530b939.63497"
            ]
        ]
    },
    {
        "id": "a530b939.63497",
        "type": "function",
        "z": "06cf8c6fe851b22f",
        "name": "Recall",
        "func": "msg.recallscene=true;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 310,
        "y": 140,
        "wires": [
            [
                "ed211117.1dfac"
            ]
        ]
    },
    {
        "id": "adc44bc0.d07bd8",
        "type": "function",
        "z": "06cf8c6fe851b22f",
        "name": "Save",
        "func": "msg.savescene=true;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 310,
        "y": 180,
        "wires": [
            [
                "ed211117.1dfac"
            ]
        ]
    },
    {
        "id": "7cc52443.c559c4",
        "type": "inject",
        "z": "06cf8c6fe851b22f",
        "name": "",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 80,
        "y": 180,
        "wires": [
            [
                "adc44bc0.d07bd8"
            ]
        ]
    },
    {
        "id": "aeea8d70.9331a",
        "type": "comment",
        "z": "06cf8c6fe851b22f",
        "name": "Other than KNX Bus Telegram trigger, you can also trigger the Recall and Save by a flow message.",
        "info": "",
        "x": 340,
        "y": 100,
        "wires": []
    },
    {
        "id": "af84c3d3.aca22",
        "type": "function",
        "z": "06cf8c6fe851b22f",
        "name": "Store actuator's value",
        "func": "msg.savevalue = true; \nmsg.topic = \"0/0/22\";\nmsg.payload = 30;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 260,
        "y": 220,
        "wires": [
            [
                "ed211117.1dfac"
            ]
        ]
    },
    {
        "id": "84621f6f.4b30e8",
        "type": "inject",
        "z": "06cf8c6fe851b22f",
        "name": "",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 80,
        "y": 220,
        "wires": [
            [
                "af84c3d3.aca22"
            ]
        ]
    },
    {
        "id": "67308f4f.15f4e8",
        "type": "knxUltimate-config",
        "host": "emulate",
        "port": "3671",
        "physAddr": "15.15.22",
        "suppressACKRequest": false,
        "csv": "\"Group name\"\t\"Address\"\t\"Central\"\t\"Unfiltered\"\t\"Description\"\t\"DatapointType\"\t\"Security\"\n\"Attuatori luci\"\t\"0/-/-\"\t\"\"\t\"\"\t\"\"\t\"\"\t\"Auto\"\n\"Luci primo piano\"\t\"0/0/-\"\t\"\"\t\"\"\t\"\"\t\"\"\t\"Auto\"\n\"Luce camera da letto\"\t\"0/0/1\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-8\"\t\"Auto\"\n\"Luce loggia camera da letto\"\t\"0/0/2\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce camera armadi\"\t\"0/0/3\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce bagno grande\"\t\"0/0/4\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce loggia bagno grande\"\t\"0/0/5\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce specchio bagno grande (switch)\"\t\"0/0/6\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce lavanderia\"\t\"0/0/7\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce specchio lavanderia (switch)\"\t\"0/0/8\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce studio\"\t\"0/0/9\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"",
        "KNXEthInterface": "Auto",
        "KNXEthInterfaceManuallyInput": "",
        "statusDisplayLastUpdate": true,
        "statusDisplayDeviceNameWhenALL": true,
        "statusDisplayDataPoint": false,
        "stopETSImportIfNoDatapoint": "skip",
        "loglevel": "error",
        "name": "Emulated",
        "localEchoInTunneling": false,
        "delaybetweentelegrams": "",
        "delaybetweentelegramsfurtherdelayREAD": "",
        "ignoreTelegramsWithRepeatedFlag": false,
        "keyringFileXML": ""
    }
]
</code>
</details>


## Stand alone scene controller, plus control via message flow and manually store an actuator's value

**Remember**: You should normally use the datapoint 18.001 to handle scenes (for example using payload: **{save_recall:0, scenenumber:1}** to recall scene number 1 and **{save_recall:1, scenenumber:1}** to save scene number 1). But you can trigger a scene with any datapoint. For example to trigger a scene or save a scene via a DIM command, put in the scene recall or scene save **trigger value**, the correct object for dimming ({decr_incr:1,data:5} for dim increase, {decr_incr:0,data:5} for dim decrease)

***The scene node already saves the updated values of all actuators belonging to the scene.***
Sometimes it is useful to be able to save the current value of a group address that is different from the one entered in the scene, as the real value of the scene actuator.
For example, a shutter actuator usually has a command group address and a status one.
The node saves the scene by taking command group address values, which may not be aligned with the true state value.
However, you can work around this by manually updating the command group address value, taking it from the status group address.
Think this: if you have a blind actuator, having a group address for move, a group address for step, a group address for absolute height etc... the only group address knowing the exact position of the blind, is the **absolute height value status** group address. <br/>
With this status group address, you can update the command group addresses of the blind actuators belonging to the scene. 

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/SceneControllerSample2.png" width="90%"><br/>

**Copy this code and paste it into your flow**

<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[
    {
        "id": "ed211117.1dfac",
        "type": "knxUltimateSceneController",
        "z": "ee826406.0e9c48",
        "server": "67308f4f.15f4e8",
        "name": "Recall: Gira pushbutton 1/Save: MDT tastsensor 2",
        "outputtopic": "",
        "topic": "0/0/7",
        "dpt": "18.001",
        "topicTrigger": "{save_recall:0, scenenumber:1}",
        "topicSave": "0/0/8",
        "dptSave": "18.001",
        "topicSaveTrigger": "{save_recall:1, scenenumber:1}",
        "propertyType": {},
        "rules": [
            {
                "topic": "0/1/1",
                "devicename": "Table licht",
                "dpt": "1.001",
                "send": "true"
            },
            {
                "topic": "0/1/2",
                "devicename": "Applique Wohnzimmer",
                "dpt": "1.001",
                "send": "false"
            },
            {
                "topic": "0/0/22",
                "devicename": "Licht Kuche brightness value",
                "dpt": "5.001",
                "send": "70"
            }
        ],
        "x": 650,
        "y": 640,
        "wires": [
            [
                "7e65bfe1.c34ac8"
            ]
        ]
    },
    {
        "id": "7e65bfe1.c34ac8",
        "type": "debug",
        "z": "ee826406.0e9c48",
        "name": "",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "x": 910,
        "y": 640,
        "wires": []
    },
    {
        "id": "1545cdc3.fb4baa",
        "type": "inject",
        "z": "ee826406.0e9c48",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 120,
        "y": 620,
        "wires": [
            [
                "a530b939.63497"
            ]
        ]
    },
    {
        "id": "a530b939.63497",
        "type": "function",
        "z": "ee826406.0e9c48",
        "name": "Recall",
        "func": "msg.recallscene=true;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 350,
        "y": 620,
        "wires": [
            [
                "ed211117.1dfac"
            ]
        ]
    },
    {
        "id": "adc44bc0.d07bd8",
        "type": "function",
        "z": "ee826406.0e9c48",
        "name": "Save",
        "func": "msg.savescene=true;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 350,
        "y": 660,
        "wires": [
            [
                "ed211117.1dfac"
            ]
        ]
    },
    {
        "id": "7cc52443.c559c4",
        "type": "inject",
        "z": "ee826406.0e9c48",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 120,
        "y": 660,
        "wires": [
            [
                "adc44bc0.d07bd8"
            ]
        ]
    },
    {
        "id": "aeea8d70.9331a",
        "type": "comment",
        "z": "ee826406.0e9c48",
        "name": "Other than KNX Bus Telegram trigger, you can also trigger the Recall and Save by a flow message.",
        "info": "",
        "x": 380,
        "y": 580,
        "wires": []
    },
    {
        "id": "af84c3d3.aca22",
        "type": "function",
        "z": "ee826406.0e9c48",
        "name": "Store actuator's value",
        "func": "msg.savevalue = true; \nmsg.topic = \"0/0/22\";\nmsg.payload = 30;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 300,
        "y": 700,
        "wires": [
            [
                "ed211117.1dfac"
            ]
        ]
    },
    {
        "id": "84621f6f.4b30e8",
        "type": "inject",
        "z": "ee826406.0e9c48",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 120,
        "y": 700,
        "wires": [
            [
                "af84c3d3.aca22"
            ]
        ]
    },
    {
        "id": "67308f4f.15f4e8",
        "type": "knxUltimate-config",
        "z": "",
        "host": "224.0.23.12",
        "port": "3671",
        "physAddr": "15.15.22",
        "suppressACKRequest": false,
        "csv": "\"Group name\"\t\"Address\"\t\"Central\"\t\"Unfiltered\"\t\"Description\"\t\"DatapointType\"\t\"Security\"\n\"Attuatori luci\"\t\"0/-/-\"\t\"\"\t\"\"\t\"\"\t\"\"\t\"Auto\"\n\"Luci primo piano\"\t\"0/0/-\"\t\"\"\t\"\"\t\"\"\t\"\"\t\"Auto\"\n\"Luce camera da letto\"\t\"0/0/1\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-8\"\t\"Auto\"\n\"Luce loggia camera da letto\"\t\"0/0/2\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce camera armadi\"\t\"0/0/3\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce bagno grande\"\t\"0/0/4\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce loggia bagno grande\"\t\"0/0/5\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce specchio bagno grande (switch)\"\t\"0/0/6\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce lavanderia\"\t\"0/0/7\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce specchio lavanderia (switch)\"\t\"0/0/8\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"\n\"Luce studio\"\t\"0/0/9\"\t\"\"\t\"\"\t\"\"\t\"DPST-1-1\"\t\"Auto\"",
        "KNXEthInterface": "Auto",
        "KNXEthInterfaceManuallyInput": "",
        "statusDisplayLastUpdate": true,
        "statusDisplayDeviceNameWhenALL": true,
        "statusDisplayDataPoint": false,
        "stopETSImportIfNoDatapoint": "skip",
        "loglevel": "error"
    }
]
</code>
</details>