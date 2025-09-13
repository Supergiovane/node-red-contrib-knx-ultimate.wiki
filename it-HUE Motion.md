🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Motion) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Motion) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Motion) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Motion)
<!-- NAV START -->
Navigazione: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Gateway-configuration), [Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration), [Luce](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-FAQ-Troubleshoot) | [Sicurezza](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SECURITY)
<!-- NAV END -->
---

<p>Questo nodo legge gli eventi del sensore di movimento HUE e li espone su KNX.</p>

Nel campo GA digita nome o indirizzo di gruppo per collegare la GA KNX (autocompletamento).

**Generale**
| Proprietà | Descrizione |
|-|-|
|KNX GW |Seleziona il gateway KNX da utilizzare |
|Bridge Hue |Seleziona il ponte Hue da utilizzare |
| HUE Sensor | Sensore di movimento HUE da usare (autocompletamento) |

**Mappatura**
| Proprietà | Descrizione |
|--|--|
| Motion | Invia _true_ quando viene rilevato movimento, altrimenti _false_ |

### Output

1. Uscita standard
: payload (boolean): **true** su movimento, **false** a fine movimento

### Dettagli

`msg.payload` contiene lo stato booleano di movimento.
