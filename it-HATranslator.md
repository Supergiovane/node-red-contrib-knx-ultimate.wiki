🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/HATranslator) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-HATranslator) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-HATranslator) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HATranslator)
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
