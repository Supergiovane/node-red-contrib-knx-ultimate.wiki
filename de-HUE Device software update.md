🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Device+software+update) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Device+software+update) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Device+software+update) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Device+software+update)
<!-- NAV START -->
Navigation: [Startseite](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Gateway-configuration), [Knoten](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Bridge+configuration), [Licht](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-FAQ-Troubleshoot) | [Sicherheit](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SECURITY)
<!-- NAV END -->
---

<p>Dieser Node überwacht, ob ein HUE‑Gerät ein Software‑Update hat, und spiegelt den Status nach KNX.</p>
    
Geben Sie den Namen oder die Gruppenadresse Ihres KNX -Geräts im Feld GA ein.
Sie tippen.

**Allgemein**
| Eigenschaft | Beschreibung |
|-|-|
|KNX GW |Wählen Sie das zu verwendende KNX -Gateway |
|Hue Bridge |Wählen Sie die zu verwendende Farbtonbrücke aus |
| HUE Device | Zu überwachendes HUE‑Gerät (Autocomplete) |

**Zuordnung**
| Eigenschaft | Beschreibung |
|--|--|
| Status | KNX‑GA für Update‑Status: _true_, wenn verfügbar/bereit/in Installation, sonst _false_. |
| Status beim Start lesen | Beim Start/Wiederverbindung lesen und an KNX ausgeben (Standard „Ja“). |

### Ausgänge

1. Standardausgang
: payload (boolean): Update‑Flag.
: status (string): **no_update, update_pending, ready_to_install, installing**.
