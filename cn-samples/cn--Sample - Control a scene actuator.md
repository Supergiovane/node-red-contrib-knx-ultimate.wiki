# 场景节点

## 控制一个场景
该节点能够控制 KNX 系统中已经存在和配置的场景执行器，具有 DPT 18.001 的组地址<br/>


![](https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/scenecontrollerdpt18.png)<br/>



**复制代码然后导入到你的流程里**

<details><summary>查看代码</summary>

> 自行调整配置内容


```javascript

[
    {
        "id": "35d7d4f5.61a1e4",
        "type": "knxUltimate",
        "z": "764badf.d348654",
        "server": "dee0436c.30e19",
        "topic": "0/1/23",
        "outputtopic": "",
        "dpt": "18.001",
        "initialread": false,
        "notifyreadrequest": false,
        "notifyresponse": false,
        "notifywrite": true,
        "notifyreadrequestalsorespondtobus": false,
        "notifyreadrequestalsorespondtobusdefaultvalueifnotinitialized": "0",
        "listenallga": false,
        "name": "MDT Dinning Room  Scene Controller ",
        "outputtype": "write",
        "outputRBE": false,
        "inputRBE": false,
        "formatmultiplyvalue": 1,
        "formatnegativevalue": "leave",
        "formatdecimalsvalue": 999,
        "passthrough": "no",
        "x": 390,
        "y": 140,
        "wires": [
            [
                "703116e5.31d"
            ]
        ]
    },
    {
        "id": "4dbfd5b4.de9a8c",
        "type": "inject",
        "z": "764badf.d348654",
        "name": "Recall scene n.2",
        "topic": "",
        "payload": "{\"save_recall\":0, \"scenenumber\":2}",
        "payloadType": "json",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 120,
        "y": 120,
        "wires": [
            [
                "35d7d4f5.61a1e4"
            ]
        ]
    },
    {
        "id": "703116e5.31d",
        "type": "debug",
        "z": "764badf.d348654",
        "name": "",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "x": 630,
        "y": 140,
        "wires": []
    },
    {
        "id": "b7ac41b3.634ad",
        "type": "inject",
        "z": "764badf.d348654",
        "name": "Save scene n.2",
        "topic": "",
        "payload": "{\"save_recall\":1, \"scenenumber\":2}",
        "payloadType": "json",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 120,
        "y": 160,
        "wires": [
            [
                "35d7d4f5.61a1e4"
            ]
        ]
    },
    {
        "id": "d58f9e9.7c0e56",
        "type": "comment",
        "z": "764badf.d348654",
        "name": "Recall and save scene",
        "info": "To save and recall scene, use payload:{\"save_recall\":0, \"scenenumber\":2}\n\nsave_recall = 0 recalls the scene\nsave_recall = 1 saves the scene\n\nscenenumber is the number of the scene to be recalled or saved",
        "x": 120,
        "y": 80,
        "wires": []
    },
    {
        "id": "dee0436c.30e19",
        "type": "knxUltimate-config",
        "z": "",
        "host": "224.0.23.12",
        "port": "3671",
        "physAddr": "15.15.22",
        "suppressACKRequest": false,
        "csv": "",
        "KNXEthInterface": "Auto",
        "KNXEthInterfaceManuallyInput": "",
        "statusDisplayLastUpdate": true,
        "statusDisplayDeviceNameWhenALL": true,
        "statusDisplayDataPoint": false,
        "stopETSImportIfNoDatapoint": "stop",
        "loglevel": "error",
        "name": "Gateway",
        "localEchoInTunneling": true
    }
]

```
</details>

<br/>
<br/>
<br/>

**使用函数节点调用和保存场景的示例**

```javascript

// 调用或保存场景，请使用这种消息模板 payload:{save_recall:0, scenenumber:2}
// save_recall = 0 调用场景
// save_recall = 1 保存场景
// scenenumber 是你要调用的场景号
return {payload:{save_recall:0, scenenumber:2}};

```