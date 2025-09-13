🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Bridge+configuration) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Bridge+configuration) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Bridge+configuration)
<!-- NAV START -->
Navigation: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Gateway-configuration), [Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Bridge+configuration), [Light](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/FAQ-Troubleshoot) | [Security](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SECURITY)
<!-- NAV END -->
---

<H1><p align='center'>PHILIPS HUE NODES</p></H1>
<br/>
<p align='center'> <img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/huehub.jpg' width='40%'></p>

This node registers to the Hue Bridge.

Just set the Bridge's IP and click **CONNECT**.  
You can also manually set the credentials.


**General**
|Property|Description|
|--|--|
| IP | Put here the bridge's IP (the IP must be fixed) |
| CONNECT | This button will start the registering process with HUE Bridge. The bridge ID field is automatically read from the bridge after pressing **CONNECT**. You can then choose to register new credentials, or to **SET CREDENTIALS MANUALLY**. If you choose to set credentials manually, just fill in the fields. |
| Name | The bridge's name |
| Reveal | Reveals the secret key pair Username and Client Key, so you can copy and use it wherever you want. |

![image.png](../img/hude-config.png)
