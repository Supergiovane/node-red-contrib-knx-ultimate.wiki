🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Contact+sensor) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Contact+sensor) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Contact+sensor) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Contact+sensor)
<!-- NAV START -->
Navigazione: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Gateway-configuration), [Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration), [Luce](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-FAQ-Troubleshoot) | [Sicurezza](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SECURITY)
<!-- NAV END -->
---

<p>Questo nodo inoltra gli eventi di un sensore di contatto HUE mappandoli su indirizzi di gruppo KNX.</p>

Inizia a digitare nel campo GA, il nome o l'indirizzo di gruppo del dispositivo KNX, i dispositivi disponibili iniziano a mostrare mentre si digita.

**Generale**
| Proprietà | Descrizione |
|-|-|
|KNX GW |Seleziona il gateway KNX da utilizzare |
|Bridge Hue |Seleziona il ponte Hue da utilizzare |
| HUE Sensor | Sensore di contatto HUE da usare (autocompletamento)

|Proprietà |Descrizione |
|-------- |--------------------------------------------------------------------------------------------------------------------------------------
| Contatto | All’apertura/chiusura, invia su KNX: _true_ se attivo/aperto, altrimenti _false_. |

### Output

1. Output standard
: payload (booleano): l'output standard del comando.

### Dettagli

`msg.payload` contiene l’evento HUE (boolean/oggetto) per eventuale logica personalizzata.
