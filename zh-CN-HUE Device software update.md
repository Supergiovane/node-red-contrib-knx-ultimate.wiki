🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Device+software+update) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Device+software+update) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Device+software+update) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Device+software+update)
<!-- NAV START -->
导航: [首页](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Home) | KNX: [网关](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Gateway-configuration), [设备](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Bridge+configuration), [灯](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Light) | [常见问题](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-FAQ-Troubleshoot) | [安全](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-SECURITY)
<!-- NAV END -->
---

<p>该节点监控 HUE 设备的软件更新状态，并发布到 KNX。</p>
    
开始在GA字段中键入KNX设备的名称或组地址，可用的设备开始显示
您正在打字。

**一般的**
|属性|描述|
|  -  |  -  |
|KNX GW |选择要使用的KNX门户|
|色相桥|选择要使用的色调桥|
| HUE Device | 要监控的 HUE 设备（自动补全） |

**映射**
|属性|说明|
|--|--|
| 状态 | 映射软件更新的 KNX 组地址：可用/准备/安装中为 _true_，否则 _false_ |
| 启动时读取状态 | 启动/重连时读取并发布至 KNX（默认“是”） |

### 输出

1. 标准输出
: payload (boolean)：更新标志。
: status (string)：**no_update, update_pending, ready_to_install, installing**。
