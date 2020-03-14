# MESSAGGI IN INGRESSO AL NODO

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


