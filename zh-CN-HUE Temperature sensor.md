🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Temperature+sensor) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Temperature+sensor) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Temperature+sensor) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Temperature+sensor)
<!-- NAV START -->
导航: [首页](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Home) | KNX: [网关](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Gateway-configuration), [设备](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Bridge+configuration), [灯](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Light) | [常见问题](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-FAQ-Troubleshoot) | [安全](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-SECURITY)
<!-- NAV END -->
---

<p>此节点读取 HUE 温度传感器的温度（°C），并将其映射到 KNX。</p>

在 GA 字段（名称或组地址）中输入以关联 KNX GA；输入时会显示设备建议。

**一般的**
|属性|描述|
|--|--|
| KNX GW | 选择要使用的 KNX 网关 |
| HUE Bridge | 选择要使用的 HUE Bridge |
| HUE 传感器 | HUE 温度传感器（输入时自动补全） |
| 启动时读取状态 | 启动/重连时读取当前值并发送到 KNX（默认：否） |

**映射**
|属性|描述|
|--|--|
| 温度 | 温度（°C）的 KNX GA。推荐 DPT：<b>9.001</b> |

### 输出

1. 标准输出
: `msg.payload`（number）：当前温度（°C）

### 详情

`msg.payload` 包含数值型温度。
