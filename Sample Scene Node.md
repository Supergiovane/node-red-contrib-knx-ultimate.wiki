# SCENE CONTROLLER NODE SAMPLES

The scene controller works like a real KNX scene controller.<br/>
It can Recall a pre-defined scene, either via a value received from a KNX Bus, or via message flow.<br/>
It can Save a scene as well, by reading the values of KNX devices and saving it to a file. The "Save scene" can be triggered either via a value received from a KNX Bus, or via message flow.<br/>

## Use of stand alone scene controller

**Remember**: to trigger a scene or save a scene via a DIM command, put in the scene recall or scene save **trigger value**, the correct object for dimming ({decr_incr:1,data:5} for dim increase, {decr_incr:0,data:5} for dim decrease)

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/SceneControllerSample1.png" width="90%"><br/>


**Copy this code and paste it into your flow**

<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[
    {
        "id": "9f76a680.5fb9",
        "type": "knxUltimateSceneController",
        "z": "5d16bb7.b4a2ec4",
        "server": "fcfadd4.487e92",
        "name": "Recall: Gira pushbutton 1/Save: MDT tastsensor 2",
        "outputtopic": "",
        "topic": "0/0/7",
        "dpt": "1.001",
        "topicTrigger": "true",
        "topicSave": "0/0/8",
        "dptSave": "1.001",
        "topicSaveTrigger": "true",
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
        "x": 250,
        "y": 160,
        "wires": [
            []
        ]
    },
    {
        "id": "5562e2cd.13b0dc",
        "type": "comment",
        "z": "5d16bb7.b4a2ec4",
        "name": "The scene controller is a stand alone node. Recalling and Saving of a scene, is performed by reception of KNX Bus Telegrams",
        "info": "",
        "x": 480,
        "y": 120,
        "wires": []
    },
    {
        "id": "fcfadd4.487e92",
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


## Stand alone scene controller, plus control via message flow

**Remember**: to trigger a scene or save a scene via a DIM command, put in the scene recall or scene save **trigger value**, the correct object for dimming ({decr_incr:1,data:5} for dim increase, {decr_incr:0,data:5} for dim decrease)



<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/SceneControllerSample2.png" width="90%"><br/>

**Copy this code and paste it into your flow**

<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[
    {
        "id": "b89f8895.e6b408",
        "type": "knxUltimateSceneController",
        "z": "5d16bb7.b4a2ec4",
        "server": "fcfadd4.487e92",
        "name": "Recall: Gira pushbutton 1/Save: MDT tastsensor 2",
        "outputtopic": "",
        "topic": "0/0/7",
        "dpt": "1.001",
        "topicTrigger": "true",
        "topicSave": "0/0/8",
        "dptSave": "1.001",
        "topicSaveTrigger": "true",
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
        "x": 570,
        "y": 340,
        "wires": [
            [
                "4c9b8e51.9294b"
            ]
        ]
    },
    {
        "id": "4c9b8e51.9294b",
        "type": "debug",
        "z": "5d16bb7.b4a2ec4",
        "name": "",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "x": 830,
        "y": 340,
        "wires": []
    },
    {
        "id": "bbd04773.c9add",
        "type": "inject",
        "z": "5d16bb7.b4a2ec4",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 140,
        "y": 320,
        "wires": [
            [
                "bc33f790.5fd97"
            ]
        ]
    },
    {
        "id": "bc33f790.5fd97",
        "type": "function",
        "z": "5d16bb7.b4a2ec4",
        "name": "Recall",
        "func": "msg.recallscene=true;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 290,
        "y": 320,
        "wires": [
            [
                "b89f8895.e6b408"
            ]
        ]
    },
    {
        "id": "d95fd427.862798",
        "type": "function",
        "z": "5d16bb7.b4a2ec4",
        "name": "Save",
        "func": "msg.savescene=true;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 290,
        "y": 360,
        "wires": [
            [
                "b89f8895.e6b408"
            ]
        ]
    },
    {
        "id": "6071a71e.b0bb1",
        "type": "inject",
        "z": "5d16bb7.b4a2ec4",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 140,
        "y": 360,
        "wires": [
            [
                "d95fd427.862798"
            ]
        ]
    },
    {
        "id": "b8bb5808.f41c88",
        "type": "comment",
        "z": "5d16bb7.b4a2ec4",
        "name": "Other than KNX Bus Telegram trigger, you can also trigger the Recall and Save by a flow message.",
        "info": "",
        "x": 400,
        "y": 280,
        "wires": []
    },
    {
        "id": "fcfadd4.487e92",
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