# MESSAGGI FLOW

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>

## COME CONTROLLARE I DISPOSITIVI KONNEX
Il nodo accetta messaggi in ingresso, da inviare al bus KNX e invia in uscita i messaggi arrivati dal bus KNX. <br/>
Supponiamo di aver fornito un indirizzo di gruppo e un datapoint al nodo, manualmente o con l'aiuto del file ETS.<br/>

**SPEGNERE LA LUCE** <br/>
<pre>
// Esempio di funzione che invia un messaggio sul bus KNX
msg.payload = false; // invio di un messaggio di "scrittura" o "risposta" (in base all'opzione selezionata nella configurazione, in Tipo di Output) al bus KNX
return msg;
</pre>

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

***

## OVERRIDES OPZIONALI <br/>

Puoi cambiare al volo queste proprietà del nodo, tramite il messaggio di input. I parametri indicati sotto sono tutti opzionali, tranne il payload.

<pre>
// Esempio di funzione che invia un messaggio sul bus KNX
msg.destination = "0/0/1"; // Imposta la destinazione
msg.payload = false; // Messaggio da inviare
msg.event = "GroupValue_Write"; // "GroupValue_Write" o "GroupValue_Response". Se vuoi inviare una richiesta "read", per favore usa "readstatus" (vedi sopra).
msg.dpt = "1.001"; // per esempio "1.001" (Il Datapoint può essere indicato come 9 , "9" , "9.001" o "DPT9.001")
return msg;
</pre>


