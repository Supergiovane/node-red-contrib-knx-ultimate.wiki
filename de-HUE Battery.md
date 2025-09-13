🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Battery) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Battery) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Battery) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Battery)
<!-- NAV START -->
Navigation: [Startseite](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Gateway-configuration), [Knoten](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Bridge+configuration), [Licht](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-FAQ-Troubleshoot) | [Sicherheit](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SECURITY)
<!-- NAV END -->
---

<p>Dieser Node spiegelt den Batteriestand eines HUE‑Geräts nach KNX und sendet Ereignisse bei Änderungen.</p>

Gib im GA‑Feld den KNX‑Gerätenamen oder die Gruppenadresse ein (Autocomplete).

**Allgemein**
| Eigenschaft | Beschreibung |
|--|--|
| KNX GW | KNX‑Gateway, auf das der Batteriestand publiziert wird. |
| HUE Bridge | Ziel‑HUE Bridge. |
| HUE Sensor | HUE‑Gerät/Sensor, das den Batteriestand liefert (Autocomplete). |
| Status beim Start lesen | Beim Start/Wiederverbindung lesen und an KNX ausgeben. Standard: „nein“. |

**Zuordnung**
| Eigenschaft | Beschreibung |
|--|--|
| Level | KNX‑GA für den Batteriestand (0–100 %) — DPT 5.001 verwenden. |
