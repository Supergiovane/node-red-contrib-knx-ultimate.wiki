# MESSAGGI IN INGRESSO AL NODO
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>

Il nodo controller scena, reagisce principalmente ai telegrammi KNX per richiamare e salvare scene. <br/>
Tuttavia, è possibile richiamare e salvare scene anche inviando un messaggio al nodo.

**RICHIAMO DI UNA SCENA** <br/>
<pre>
// Esempio di funzione per richiamare una scena
msg.recallscene = true; 
return msg;
</pre>

**SALVATAGGIO DI UNA SCENA** <br/>
<pre>
// Esempio di funzione per salvare una scena
msg.savescene = true; 
return msg;
</pre>


