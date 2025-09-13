🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Device+software+update) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Device+software+update) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Device+software+update) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Device+software+update)
<!-- NAV START -->
Navigazione: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Gateway-configuration), [Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration), [Luce](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-FAQ-Troubleshoot) | [Sicurezza](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SECURITY)
<!-- NAV END -->
---

<p>Questo nodo monitora se un dispositivo HUE ha un aggiornamento software disponibile e pubblica lo stato su KNX.</p>
    
Inizia a digitare il nome o l'indirizzo di gruppo del dispositivo KNX nel campo GA, i dispositivi disponibili iniziano a mostrare mentre
stai digitando.

**Generale**
| Proprietà | Descrizione |
|-|-|
|KNX GW |Seleziona il gateway KNX da utilizzare |
|Bridge Hue |Seleziona il ponte Hue da utilizzare |
| HUE Device | Dispositivo HUE da monitorare (autocompletamento) |

**Mappatura**
| Proprietà | Descrizione |
|--|--|
| Stato | GA KNX che riflette lo stato: _true_ se update disponibile/pronto/in installazione, altrimenti _false_. |
| Leggi stato all’avvio | Leggi all’avvio/riconnessione ed emetti su KNX (default “Sì”). |

### Output

1. Uscita standard
: payload (boolean): flag aggiornamento.
: status (string): **no_update, update_pending, ready_to_install, installing**.
