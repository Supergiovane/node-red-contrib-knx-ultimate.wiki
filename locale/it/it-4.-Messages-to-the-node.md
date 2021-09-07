# MESSAGGI FLOW

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

## COME CONTROLLARE I DISPOSITIVI KONNEX
Il nodo accetta messaggi in ingresso, da inviare al bus KNX e invia in uscita i messaggi arrivati dal bus KNX. <br/>
Supponiamo di aver fornito un indirizzo di gruppo e un datapoint al nodo, manualmente o con l'aiuto del file ETS.<br/>
Puoi cambiare al volo queste proprietà del nodo, tramite il messaggio di input. I parametri indicati sotto sono tutti opzionali, tranne il payload.<br/>

**msg.destination**<br/>
Per esempio, "0/0/1". Imposta l'indirizzo di gruppo a 3 livelli.

**msg.payload**<br/>
Per esempio, true/false/21/"Ciao Banana". Imposta il valore da inviare al BUS KNX.

**msg.event**<br/>
"GroupValue_Write": indica di inviare il telegramma come "scrittura" sul BUS<br/>
"GroupValue_Response": indica di inviare il telegramma come "risposta" sul BUS.<br/>
"Update_NoWrite": non invia nulla. Aggiorna semplicemente il valore del nodo KNX-Ultimate (una specie di "Stato passivo). E' utile nel caso serva mantenere uno stato senza scriverlo sul bus, ma leggendolo in un secondo momento con un comando di lettura (per esempio "readrequest")<br/>
Attenzione: in caso *msg.event = "Update_NoWrite"*, tutti i nodi con l'indirizzo di gruppo di cui viene aggiornato il valore, emetteranno un messaggio in uscita di questo tipo:
```javascript
{
  topic: '5/0/1',
  payload: true,
  devicename: 'Light Status',
  event: 'Update_NoWrite',
  eventdesc: "The value has been updated from another node and hasn't been received from KNX BUS",
  previouspayload: true
}
```
Se vuoi inviare un comando di lettura al BUS, per favore usa msg.readstatus qui sotto.<br/>

**msg.readstatus = true**<br/>
Invia un comando di lettura sul BUS.

**msg.dpt**<br/>
Per esempio "1.001". Imposta il  <b>Datapoint</b>. (Puoi usare questi formati: 9 , "9" , "9.001" or "DPT9.001")

**msg.writeraw**<br/>
**msg.bitlenght**<br/>
Scrive un valore RAW (non formattato) sul BUS. Per favore, leggi sotto negli esempi.<br/>

<br/>

## MODIFICARE LA CONFIGURAZIONE DEL NODO TRAMITE MESSAGGIO

E' possibile cambiare al configurazione di KNX-Ultimate inviando un messaggio msg.setConfig al nodo.<br/>
[Vedi qui come fare.](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample-setConfig)

<br/>
<br/>
<br/>

# HOW-TO VELOCI

**ACCENDERE UNA LAMPADA** <br/>
<pre>
// Esempio di funzione che invia un messaggio sul bus KNX
msg.payload = true; // invio di un messaggio di "scrittura" o "risposta" (in base all'opzione selezionata nella configurazione, in Tipo di Output) al bus KNX
return msg;
</pre>

**DIMMERARE UNA LAMPADA** <br/>
<pre>
// Esempio di funzione che invia un messaggio sul bus KNX
msg.payload = 30; // invio di un messaggio di "scrittura" o "risposta" (in base all'opzione selezionata nella configurazione, in Tipo di Output) al bus KNX
return msg;
</pre>

**INVIARE DEL TESTO AD UN DISPLAY** <br/>
<pre>
// Esempio di funzione che invia un messaggio sul bus KNX
msg.payload = "Temp. esterna 35°C"; // invio di un messaggio di "scrittura" o "risposta" (in base all'opzione selezionata nella configurazione, in Tipo di Output) al bus KNX
return msg;
</pre>

**LETTURA DELLO STATO DELLA LAVATRICE** <br/>
<pre>
// Esempio di richiesta stato ad un dispositivo KNX
// Invio di una richiesta "read" al bus. Il nodo si aspetta di ricevere una "risposta" dal device KNX. Devi selezionare quindi **Reagisci agli eventi GroupValue response** nelle opzioni del nodo.
// In questo modo il nodo reagirà alle risposte inviate dal dispositivo che stai interrogando.
msg.readstatus = true; // invio di un messaggio di "scrittura" o "risposta" (in base all'opzione selezionata nella configurazione, in Tipo di Output) al bus KNX
return msg;
</pre>

**SCRIVERE UN BUFFER RAW DIRETTAMENTE SUL BUS** <br/>
Per scrivere un bufer RAW direttamente sul bus, usa le proprietà ***writeraw*** and ***bitlenght*** del msg di ingresso.<br/>
In questo caso, il *Datapoint* che hai selezionato nella finestra di configurazione di knx-ultimate, viene ignorato.<br/>
Incolla il codice qui sotto in un nodo funzione e collegalo a knx-ultimate.
<pre>
//  If you encode the values by yourself, you can write raw buffers with writeraw.
// The bitlenght is necessary for datapoint types where the bitlenght does not equal the buffers bytelenght * 8. This is the case for dpt 1 (bitlength 1), 2 (bitlenght 2) and 3 (bitlenght 4).
// Write raw buffer to a groupaddress with dpt 1 (e.g light on = value true = Buffer<01>) with a bitlength of 1
msg.writeraw = Buffer.from('01', 'hex'); // Put '00' instead of '01' to switch off the light.
msg.bitlenght = 1;
return msg;

// Temperature sample (uncomment below and comment above)
// Write raw buffer to a groupaddress with dpt 9 (e.g temperature 18.4 °C = Buffer<0730>) without bitlength
// msg.writeraw = Buffer.from('0730', 'hex');
// msg.bitlenght = 1;
// return msg;
</pre>

**AGGIORNARE IL VALORE DEL NODO SENZA SCRIVERE SUL BUS** <br/>
<pre>
msg.event = "Update_NoWrite";
msg.payload = true;
return msg;
</pre>

## CONTROLLARE UN DISPOSITIVO KNX CON IL NODO IMPOSTATO IN "MODALITA' UNIVERSALE"

Qui hai 2 opzioni: importare o meno il file ETS. <br/>
L'importazione del tuo file ETS è il <b> metodo suggerito aboslute </b>. Se importi il tuo file ETS, devi solo impostare il payload da trasmettere. Il nodo eseguirà automaticamente la codifica del datapoint. <br/>
Se non importi il file ETS, è necessario passare anche il datapoint. <br/>

**SPEGNERE UNA LAMPADA <u>CON</u> IL FILE ETS IMPORTATO** <br/>
<pre>
// Esempio di funzione che invia un messaggio sul bus KNX
msg.destination = "0/0/1"; // Imposta l'indirizzo di destinazione 
msg.payload = false; // invio di un messaggio di "scrittura" o "risposta" (in base all'opzione selezionata nella configurazione, in Tipo di Output) al bus KNX
return msg;
</pre>

**SPEGNERE UNA LAMPADA <u>SENZA</u> IL FILE ETS IMPORTATO** <br/>
<pre>
// Esempio di funzione che invia un messaggio sul bus KNX
msg.destination = "0/0/1"; // Imposta l'indirizzo di destinazione 
msg.dpt = "1.001"; // Occorre quindi anche impostare il Datapoint, perchè non hai importato il file ETS.
msg.payload = false; // invio di un messaggio di "scrittura" o "risposta" (in base all'opzione selezionata nella configurazione, in Tipo di Output) al bus KNX
return msg;
</pre>

**LEGGERE LO STATO DI TUTTI I DISPOSITIVI KNX <u>CON</u> IL FILE ETS IMPORTATO** <br/>
Non è possibile inviare una richiesta di lettura a tutti i gruppi se non si importa il file ETS, poiché il nodo non può sapere a quali dispositivi inviare la richiesta di lettura.
<pre>
// Esempio di una funzione che invia un messaggio di stato di lettura a KNX-Ultimate
// Invia una richiesta di lettura al bus KNX. Ti aspetterai una "risposta" dal bus. È necessario selezionare l'opzione **Reagisci all'evento GroupValue response**.
// Il nodo reagirà al telegramma di risposta KNX proveniente dal BUS.
msg.readstatus = true; // invio di un messaggio di "scrittura" o "risposta" (in base all'opzione selezionata nella configurazione, in Tipo di Output) al bus KNX
return msg;
</pre>


