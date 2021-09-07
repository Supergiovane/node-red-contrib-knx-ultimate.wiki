## MESSAGGI IN USCITA DAL CONTROLLER SCENE
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-MSG-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SceneController-MSG-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-MSG-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-SceneController-MSG-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

<pre>
msg = {
    topic: "Controller scene" <i>(Contiene il topic).</i>
    recallscene: true <i>(<b>true</b> se è stata richiamata una scena, altrimenti <b>false</b>).</i> 
    savescene: false <i>(<b>true</b> se è stata salvata una scena, altrimenti <b>false</b>).</i> 
    savevalue: <i>(<b>true</b> se il valore di un indirizzo di gruppo appartenente ad un attuatore della scena è stato salvato manualmente tramite messaggio di input, altrimenti <b>false</b>).</i> 
    disabled: <i>(<b>true</b> se il controller scena è stato disabilitato tramite il messaggio di ingresso msg.disabled = true, altrimenti <b>false</b>).</i> 
}
</pre>
<br/>

