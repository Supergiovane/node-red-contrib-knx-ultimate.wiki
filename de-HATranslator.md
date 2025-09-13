🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HATranslator) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HATranslator) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HATranslator) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HATranslator)
<!-- NAV START -->
Navigation: [Startseite](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Gateway-configuration), [Knoten](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Bridge+configuration), [Licht](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-FAQ-Troubleshoot) | [Sicherheit](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SECURITY)
<!-- NAV END -->
---

<p> Dieser Knoten übersetzt das Eingabe -MSG in gültige wahre/falsche Werte. <p>


Es kann eine Eingangsnutzlast auf einen wahren /falschen booleschen Werte umsetzen. <br />
Jede Zeile im Textfeld repräsentiert einen Übersetzungsbefehl.<br/>
Sie können Ihre eigene Übersetzungsreihe hinzufügen. <br/>

| Eigenschaft | Beschreibung |
|-|-|
|Name |Der Knotenname.|
|Eingabe |Die Eingabe -MSG -Eigenschaft, die bewertet und übersetzt werden soll.|
|Übersetzen |Fügen Sie Ihren eigenen Übersetzungsbefehl hinzu, löschen oder bearbeiten Sie.Der Übersetzungsbefehl der Zeile muss ** Eingangszeichenfolge aus HA: KNX -Wert ** (*KNX -Wert*als wahr oder falsch) sein.Zum Beispiel: <Code> Öffnen: True </code> <code> geschlossen: false </code>.|

<br/>
