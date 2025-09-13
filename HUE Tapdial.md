🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Tapdial) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Tapdial) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Tapdial) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Tapdial)
<!-- NAV START -->
Navigation: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Gateway-configuration), [Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Bridge+configuration), [Light](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/FAQ-Troubleshoot) | [Security](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SECURITY)
<!-- NAV END -->
---

<p>This node reads rotary events from a HUE Tap Dial and maps them to KNX.</p>

The Tap Dial has 4 buttons and 1 rotary knob.  
Buttons are handled by the <b>HUE Button</b> node — this node only handles the rotary service.  
Rotation can be mapped to one of the following KNX datapoints: <b>DPT 3.007</b> (relative dim up/down), <b>DPT 5.001</b> (absolute brightness 0–100%), or <b>232.600</b> (vendor color control).

**General**
|Property|Description|
|--|--|
| KNX GW | Select the KNX gateway to be used |
| HUE Bridge | Select the HUE Bridge to be used |
| HUE Button | HUE Tap Dial device (autocomplete while typing) |

<br/>

**Mapping**
| Property | Description |
|--|--|
| Rotate | DPT 3.007 = dim up/down; DPT 5.001 = absolute brightness (0–100%); 232.600 = color: clockwise → random colors, counter‑clockwise → white |

### Outputs

1. Standard output
: `msg.payload` (string|object): raw HUE event (objects are stringified)

### Details

Use `msg.payload` for custom logic if needed.
