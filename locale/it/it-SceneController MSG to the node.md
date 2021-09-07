# MESSAGGI IN INGRESSO AL NODO
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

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

**SALVATAGGIO DEL VALORE CORRENTE DI UN ATTUATORE COMPRESO NELLA SCENA** <br/>
***Il nodo controller scena salva già il valore aggiornato di tutti i dispositivi facenti parte della scena***
A volte è utile poter salvare il valore attuale di un indirizzo di gruppo che sia diverso da quello inserito nella scena, come valore reale dell'attuatore della scena.
Per esempio, di solito un attuatore tapparelle ha un indirizzo di gruppo di comando ed uno di stato.
Il nodo salva la scena prendendo i valori degli indirizzi di gruppo di comando, che potrebbe non essere allineato con il vero valore dello stato.
Puoi tuttavia ovviare a questo problema, impostando manualmente il valore dell'indirizzo di gruppo di comando, prendendolo dall'indirizzo di gruppo di stato.
Pensa a questo: un attuatore tapparelle ha moltissimi indirizzi di gruppo... move, step, posizione assoluta, ecc... Nella scena tu devi inserire un indirizzo di gruppo di comando, ad esempio di posizione assoluta. Cosa succede, però, se tu muovi la tapparella tramite comando move? Il gruppo di comando posizione assoluta non viene aggiornato, per cui anche nel controller scene, il suo valore non viene salvato.<br/> In questo caso, grazie a questa funzione, puoi prendere il valore dell'indirizzo di gruppo "stato posizione assoluta" e salvarlo nella scena sovrascrivendo l'indirizzo di gruppo del comando posizione assoluta. Guarda l'esempio nel menu esempi della wiki.
 
<pre>
// Esempio di funzione che salva il valore di un indirizzo di gruppo, in uno degli attuatori facenti parte della scena.
msg.savevalue = true; 
msg.topic = "0/1/1";
msg.payload = 70;
return msg;
</pre>

**DISABILITARE IL CONTROLLER SCENE** <br/>
È possibile disabilitare il controller scena (disabilita la ricezione dei telegrammi dal bus KNX, ma il nodo accetta comunque i messaggi in ingresso dal flow). A volte è consigliabile disabilitare il richiamo ed il salvataggio di una scena, ad esempio, quando è notte e richiami, da un pulsante KNX, una "scena TV" che alza o abbassa una tenda, la scena non verrà richiamata o salvata. Invece, puoi abilitare un'altra scena, solo per la notte, ad esempio per abbassare una serie di luci.
<pre>
// Esempio di disabilitazione del nodo. I messaggi dal BUS KNX vengono disabilitati, ma messaggi in ingresso dal flow sono sempre comunque accettati.
msg.disabled = true; // Otherwise "msg.disabled = false" to re-enable the node.
return msg;
</pre>
