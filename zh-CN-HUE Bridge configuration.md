🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Bridge+configuration) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Bridge+configuration) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Bridge+configuration)
<!-- NAV START -->
导航: [首页](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Home) | KNX: [网关](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Gateway-configuration), [设备](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Bridge+configuration), [灯](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Light) | [常见问题](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-FAQ-Troubleshoot) | [安全](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-SECURITY)
<!-- NAV END -->
---

<h1><p align='center'>PHILIPS HUE NODES</p></h1>
<br/>
<p align='center'>
  <img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/huehub.jpg' width='40%'>
</p>

该节点用于向 HUE Bridge 注册。

设置 Bridge 的 IP，然后点击 **CONNECT**。  
也可以手动填写凭据。

**常规**
|属性|说明|
|--|--|
| IP | HUE Bridge 的 IP（需固定）。|
| CONNECT | 开始与 HUE Bridge 的注册流程。点击 **CONNECT** 后会自动读取 Bridge ID。之后可以选择注册新凭据，或 **SET CREDENTIALS MANUALLY** 手工填写字段。|
| Name | HUE Bridge 的名称。|
| Reveal | 显示密钥对（Username 与 Client Key），便于复制到其他地方使用。|

![image.png](../img/hude-config.png)
