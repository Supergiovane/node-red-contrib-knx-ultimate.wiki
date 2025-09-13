🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Temperature+sensor) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Temperature+sensor) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Temperature+sensor) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Temperature+sensor)
<!-- NAV START -->
Navigazione: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Gateway-configuration), [Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration), [Luce](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-FAQ-Troubleshoot) | [Sicurezza](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SECURITY)
<!-- NAV END -->
---

<p>Questo nodo legge la temperatura (°C) da un sensore HUE e la mappa su KNX.</p>

Inizia a digitare nel campo GA (nome o indirizzo di gruppo) per collegare la GA KNX; i dispositivi compaiono durante la digitazione.

**Generale**
| Proprietà | Descrizione |
|--|--|
| KNX GW | Seleziona il gateway KNX da utilizzare |
| Bridge HUE | Seleziona la HUE Bridge da utilizzare |
| Sensore HUE | Sensore di temperatura HUE (autocompletamento) |
| Leggi lo stato all’avvio | All’avvio/riconnessione, leggi il valore corrente e invialo su KNX (predefinito: no) |

**Mapping**
| Proprietà | Descrizione |
|--|--|
| Temp | GA KNX per la temperatura in °C. DPT consigliato: <b>9.001</b> |

### Output

1. Uscita standard
: `msg.payload` (number): temperatura corrente in °C

### Dettagli

`msg.payload` contiene il valore numerico della temperatura.
