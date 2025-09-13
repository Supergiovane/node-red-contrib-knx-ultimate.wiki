🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Zigbee+connectivity) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Zigbee+connectivity) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Zigbee+connectivity) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Zigbee+connectivity)
<!-- NAV START -->
Navigation: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Gateway-configuration), [Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Bridge+configuration), [Light](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/FAQ-Troubleshoot) | [Security](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SECURITY)
<!-- NAV END -->
---

<p>This node retrieves the Zigbee connectivity status from a HUE device and exposes it to KNX.</p>

Start typing the KNX device name or Group Address in the GA field; suggestions appear while you type.

**General**
|Property|Description|
|--|--|
| KNX GW | KNX gateway used to publish the status. |
| HUE Bridge | HUE Bridge to query. |
| HUE Sensor | HUE sensor/device providing the Zigbee connectivity info. Autocomplete while typing. |

**Mapping**
|Property|Description|
|--|--|
| Status | KNX Group Address that reflects Zigbee connectivity. Becomes _true_ when connected, otherwise _false_. |
| Read status at startup | Reads current status at editor start/reconnection and emits to KNX. Default: “yes”. |

### Outputs

1. Standard output
: payload (boolean): connectivity state.

### Details

`msg.payload` carries the boolean state (true/false).  
`msg.status` contains a textual status: one of **connected, disconnected, connectivity_issue, unidirectional_incoming**.
