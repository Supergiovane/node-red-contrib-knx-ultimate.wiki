🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Battery) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Battery) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Battery) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Battery)
<!-- NAV START -->
Navigazione: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Gateway-configuration), [Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration), [Luce](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-FAQ-Troubleshoot) | [Sicurezza](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SECURITY)
<!-- NAV END -->
---

<p>Questo nodo espone su KNX il livello batteria di un dispositivo HUE ed emette eventi quando cambia.</p>

Inizia a digitare nel campo GA il nome o l’indirizzo di gruppo KNX da mappare; l’autocompletamento propone i dispositivi.

**Generale**
| Proprietà | Descrizione |
|--|--|
| KNX GW | Gateway KNX su cui pubblicare il livello batteria. |
| HUE Bridge | HUE Bridge di destinazione. |
| HUE Sensor | Dispositivo/sensore HUE che fornisce il livello batteria (autocompletamento). |
| Leggi stato all’avvio | Leggi il livello all’avvio/riconnessione ed emetti su KNX. Default: “no”. |

**Mappatura**
| Proprietà | Descrizione |
|--|--|
| Livello | GA KNX per la percentuale batteria (0–100%) — usare DPT 5.001. |
