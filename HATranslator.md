🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HATranslator) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HATranslator) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HATranslator) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HATranslator)
---

<p>This node translates the input msg to valid true/false values.<p>


It can translate an input payload, to a true/false boolean values.<br />
Each row in the text box, represents a translation command. <br/>
You can add your own translation row.<br/>

|Property|Description|
|--|--|
| Name | The node name. |
| Input | The input msg property to be evaluated and translated. |
| Translate | Add, delete or edit your own translation command. The row's translation command must be **input string from HA:KNX value** (*KNX value* as true or false). For example: <code>open:true</code> <code>closed:false</code>. |

<br/>
