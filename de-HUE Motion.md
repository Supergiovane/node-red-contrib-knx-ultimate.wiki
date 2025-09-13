🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Motion) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Motion) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Motion) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Motion)
---

<p>Dieser Node liest Bewegungsereignisse eines HUE‑Bewegungssensors und spiegelt sie nach KNX.</p>

Im GA‑Feld KNX‑Gerätenamen oder Gruppenadresse eingeben (Autocomplete), um die GA zu verknüpfen.

**Allgemein**
| Eigenschaft | Beschreibung |
|-|-|
|KNX GW |Wählen Sie das zu verwendende KNX -Gateway |
|Hue Bridge |Wählen Sie die zu verwendende Farbtonbrücke aus |
| HUE Sensor | Zu verwendender HUE‑Bewegungssensor (Autocomplete) |

**Zuordnung**
| Eigenschaft | Beschreibung |
|--|--|
| Bewegung | _true_ bei Bewegung, sonst _false_ |

### Ausgänge

1. Standardausgang
: payload (boolean): **true** bei Bewegung, **false** bei Bewegungsende

### Details

`msg.payload` enthält den booleschen Bewegungszustand.
