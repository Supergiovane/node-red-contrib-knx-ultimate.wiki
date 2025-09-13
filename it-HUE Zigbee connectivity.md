🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Zigbee+connectivity) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Zigbee+connectivity) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Zigbee+connectivity) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Zigbee+connectivity)
<!-- NAV START -->
Navigazione: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Gateway-configuration), [Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration), [Luce](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-FAQ-Troubleshoot) | [Sicurezza](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SECURITY)
<!-- NAV END -->
---

<p>Questo nodo legge la connettività Zigbee da un dispositivo HUE ed espone lo stato su KNX.</p>

Inizia a digitare il nome o l’indirizzo di gruppo nel campo GA: l’autocompletamento mostra i dispositivi disponibili.

**Generale**
| Proprietà | Descrizione |
|--|--|
| KNX GW | Gateway KNX su cui pubblicare lo stato. |
| HUE Bridge | HUE Bridge da interrogare. |
| HUE Sensor | Sensore/dispositivo HUE che fornisce la connettività Zigbee (autocompletamento durante la digitazione). |

**Mappatura**
| Proprietà | Descrizione |
|--|--|
| Stato | Indirizzo di gruppo KNX che riflette la connettività Zigbee. Diventa _true_ se connesso, altrimenti _false_. |
| Leggi stato all’avvio | Legge lo stato all’avvio/riconnessione ed emette su KNX. Default: “Sì”. |

### Output

1. Uscita standard
: payload (boolean): stato di connettività.

### Dettagli

`msg.payload` contiene true/false.  
`msg.status` contiene il testo: **connected, disconnected, connectivity_issue, unidirectional_incoming**.
