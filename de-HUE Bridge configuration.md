🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HUE+Bridge+configuration) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Bridge+configuration) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Bridge+configuration)
<!-- NAV START -->
Navigation: [Startseite](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Gateway-configuration), [Knoten](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Bridge+configuration), [Licht](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-FAQ-Troubleshoot) | [Sicherheit](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SECURITY)
<!-- NAV END -->
---

<h1><p align='center'>PHILIPS HUE NODES</p></h1>
<br/>
<p align='center'>
  <img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/huehub.jpg' width='40%'>
</p>

Dieser Node registriert sich am HUE Bridge.

Trage die IP des Bridge ein und klicke auf **CONNECT**.  
Alternativ können die Zugangsdaten manuell hinterlegt werden.

**Allgemein**
| Eigenschaft | Beschreibung |
|--|--|
| IP | IP‑Adresse des HUE Bridge (fest vergeben). |
| CONNECT | Startet die Registrierung am HUE Bridge. Nach **CONNECT** wird die Bridge‑ID automatisch ausgelesen. Danach kannst du neue Credentials registrieren oder **SET CREDENTIALS MANUALLY** wählen und die Felder manuell ausfüllen. |
| Name | Anzeigename des HUE Bridge. |
| Reveal | Zeigt das Schlüsselpaar (Username und Client Key) an, um es zu kopieren und anderweitig zu verwenden. |

![image.png](../img/hude-config.png)
