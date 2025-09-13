🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HATranslator) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HATranslator) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HATranslator) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HATranslator)
<!-- NAV START -->
导航: [首页](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Home) | KNX: [网关](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Gateway-configuration), [设备](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Bridge+configuration), [灯](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Light) | [常见问题](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-FAQ-Troubleshoot) | [安全](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-SECURITY)
<!-- NAV END -->
---

<p>此节点将输入msg转换为有效的true/false值。<p>


它可以将输入有效载荷转换为true /false布尔值。<br />
文本框中的每一行代表一个翻译命令。<br/>
您可以添加自己的翻译行。<br/>

|属性|描述|
|  -  |  -  |
|名称|节点名称。|
|输入|要评估和翻译的输入MSG属性。|
|翻译|添加，删除或编辑自己的翻译命令。该行的翻译命令必须是**输入字符串，来自ha：knx value **（*knx value*为true或false）。例如：<code> open：true </code> <code>封闭：false </code>。|

<br/>
