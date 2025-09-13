🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Battery) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Battery) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Battery) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Battery)
<!-- NAV START -->
导航: [首页](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Home) | KNX: [网关](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Gateway-configuration), [设备](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Bridge+configuration), [灯](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Light) | [常见问题](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-FAQ-Troubleshoot) | [安全](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-SECURITY)
<!-- NAV END -->
---

<p>该节点将 HUE 设备的电池电量映射到 KNX，并在电量变化时发出事件。</p>

在 GA 字段输入 KNX 设备名或组地址（自动补全）。

**常规**
|属性|说明|
|--|--|
| KNX GW | 用于发布电量的 KNX 网关 |
| HUE Bridge | 目标 HUE Bridge |
| HUE Sensor | 提供电量信息的 HUE 设备/传感器（自动补全） |
| 启动时读取状态 | 启动/重连时读取并发布到 KNX。默认：“否”。|

**映射**
|属性|说明|
|--|--|
| 等级 | 电池百分比的 KNX 组地址（0–100%），使用 DPT 5.001。|
