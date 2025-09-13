🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HATranslator) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HATranslator) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HATranslator) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HATranslator)
<!-- NAV START -->
Navigazione: [Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Home) | KNX: [Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Gateway-configuration), [Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-KNX+Node+Configuration) | HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Bridge+configuration), [Luce](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HUE+Light) | [FAQ](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-FAQ-Troubleshoot) | [Sicurezza](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SECURITY)
<!-- NAV END -->
---

<p> Questo nodo traduce il msg di input in valori True/False validi. <p>


Può tradurre un payload input, in valori booleani True /False. <Br />
Ogni riga nella casella di testo, rappresenta un comando di traduzione.<br/>
Puoi aggiungere la tua riga di traduzione. <br/>

| Proprietà | Descrizione |
|-|-|
|Nome |Il nome del nodo.|
|Input |La proprietà di input MSG da valutare e tradurre.|
|Tradurre |Aggiungi, elimina o modifica il tuo comando di traduzione.Il comando di traduzione della riga deve essere ** stringa di input da HA: valore knx ** (*valore knx*come vero o falso).Ad esempio: <code> Apri: true </code> <code> chiuso: false </code>.|

<br/>
