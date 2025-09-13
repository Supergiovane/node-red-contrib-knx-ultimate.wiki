🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Zigbee+connectivity) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Zigbee+connectivity) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Zigbee+connectivity) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Zigbee+connectivity)
<!-- NAV START -->
Navigation: [Startseite](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Gateway-configuration), [Knoten](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Bridge+configuration), [Licht](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-FAQ-Troubleshoot) | [Sicherheit](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SECURITY)
<!-- NAV END -->
---

<p>Dieser Node liest den Zigbee‑Konnektivitätsstatus eines HUE‑Geräts und spiegelt ihn nach KNX.</p>

Gib im GA‑Feld den Gerätenamen oder die Gruppenadresse ein; beim Tippen erscheinen Vorschläge.

**Allgemein**
| Eigenschaft | Beschreibung |
|--|--|
| KNX GW | KNX‑Gateway, auf das veröffentlicht wird. |
| HUE Bridge | Zu verwendender HUE Bridge. |
| HUE Sensor | HUE‑Sensor/Gerät mit Zigbee‑Konnektivitätsinfo (Autocomplete). |

**Zuordnung**
| Eigenschaft | Beschreibung |
|--|--|
| Status | KNX‑GA, die die Zigbee‑Konnektivität abbildet. _true_ = verbunden, sonst _false_. |
| Status beim Start lesen | Beim Start/bei Wiederverbindung Status lesen und an KNX ausgeben. Standard: „Ja“. |

### Ausgänge

1. Standardausgang
: payload (boolean): Konnektivitätszustand.

### Details

`msg.payload` ist true/false.  
`msg.status` ist Text: **connected, disconnected, connectivity_issue, unidirectional_incoming**.
