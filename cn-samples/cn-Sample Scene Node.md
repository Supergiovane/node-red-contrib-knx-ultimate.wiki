# 场景节点

节点可以通过从 KNX 总线接收的值或通过消息流调用预定义的场景。<br/>
它也可以通过读取 KNX 设备的值并将其保存到文件来保存场景。 “保存场景”可以通过从 KNX 总线接收的值或通过消息流触发。<br/>

## 场景节点的使用

**注意**: 通常应该使用DPT18.001 来处理场景 (例如msg.payload: **{save_recall:0, scenenumber:1}** 用来调用场景1  **{save_recall:1, scenenumber:1}** 用来保存场景1). 但是你也可以使用其他数据类型来触发场景. 例如通过 DIM 命令触发场景或保存场景，放入场景调用或场景保存**触发值**，调光的正确对象 ({decr_incr:1,data:5} 增加亮度，{ decr_incr:0,data:5} 用于减少亮度）<br/>
***场景节点保存属于场景的所有执行器的更新值。***

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/SceneControllerSample1.png" width="90%"><br/>


**复制这段代码然后粘贴到你的流程里**

<details><summary>查看代码</summary>

> 根据你的需求自行调整


```javascript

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

```
</details>


## 独立的场景节点，加上通过msg消息进行控制并手动存储执行器的值

**注意**: 通常应该使用DPT18.001 来处理场景 (例如msg.payload: **{save_recall:0, scenenumber:1}** 用来调用场景1  **{save_recall:1, scenenumber:1}** 用来保存场景1). 但是你也可以使用其他数据类型来触发场景. 例如通过 DIM 命令触发场景或保存场景，放入场景调用或场景保存**触发值**，调光的正确对象 ({decr_incr:1,data:5} 增加亮度，{ decr_incr:0,data:5} 用于减少亮度）<br/>

***场景节点已经保存了属于场景的所有执行器的更新值。***
有时，能够将不同于场景中输入的组地址的当前值保存为场景执行器的实际值是有用的。例如，百叶窗模块通常具有控制组地址和状态组地址。
节点通过获取控制组地址值来保存场景，该值可能与真实状态值不一致。
但是，您可以通过从状态组地址来手动更新控制组地址值来解决此问题。
想一想：如果你有一个百叶窗模块，有一个用于移动的组地址，一个用于步进的组地址，一个用于绝对高度的组地址等......唯一知道百叶窗确切位置的组地址是**绝对高度值状态**的组地址。 <br/>
使用此状态组地址，您可以更新属于场景的百叶窗模块的控制组地址。

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/SceneControllerSample2.png" width="90%"><br/>

**复制这段代码然后粘贴到你的流程里**

<details><summary>查看代码</summary>

> 根据需求自行调整


```javascript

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

```
</details>