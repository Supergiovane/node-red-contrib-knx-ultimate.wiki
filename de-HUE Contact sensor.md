🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Contact+sensor) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Contact+sensor) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Contact+sensor) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Contact+sensor)
<!-- NAV START -->
Navigation: [Startseite](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Gateway-configuration), [Knoten](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Bridge+configuration), [Licht](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-FAQ-Troubleshoot) | [Sicherheit](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SECURITY)
<!-- NAV END -->
---

<p>Dieser Node leitet Ereignisse eines HUE‑Kontaktsensors weiter und ordnet sie KNX‑Gruppenadressen zu.</p>

Tippen Sie in das Feld GA, die Name oder die Gruppenadresse Ihres KNX -Geräts, die avabaren Geräte werden beim Eingeben angezeigt.

**Allgemein**
| Eigenschaft | Beschreibung |
|-|-|
|KNX GW |Wählen Sie das zu verwendende KNX -Gateway |
|Hue Bridge |Wählen Sie die zu verwendende Farbtonbrücke aus |
| HUE Sensor | Zu verwendender HUE‑Kontaktsensor (Autocomplete) |

|Eigenschaft |Beschreibung |
|-------- |------------------------------------------------------------------------------------------------------------------ |
| Kontakt | Bei Öffnen/Schließen senden: _true_ (aktiv/offen), sonst _false_ |

### Ausgänge

1. Standardausgabe
: Nutzlast (Boolean): Die Standardausgabe des Befehls.

### Details

`msg.payload` enthält das HUE‑Ereignis (Boolean/Objekt) für eigene Logik.
