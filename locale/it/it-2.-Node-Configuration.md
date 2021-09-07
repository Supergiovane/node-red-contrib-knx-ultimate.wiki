<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->

## IMPOSTAZIONI NODO KNX-ULTIMATE
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **Gateway**

  > Interfaccia KNX da utilizzare per la comunicazione con il BUS.

- **Indir. Gruppo**

  > Indirizzo di gruppo. Per esempio 0/0/1, del node KNX-Ultimate. Può essere cambiato direttamente inviando un messaggio al nodo, specificando * <code>msg.destination</code>.

- **Datapoint**

  > Datapoint (DPT). Può essere cambiato direttamente inviando un messaggio al nodo, specificando * <code>msg.dpt</code>.</dd>

- **Modalità Universale (Ascolta tutti gli indirizzi di gruppo)**

  > Il nodo reagirà ai telegrammi provenienti dal bus KNX, qualsiasi sia il loro indirizzo di gruppo. Il nodo effettuerà automaticamente la codifica/decodifica dei messaggi, secondo i datapoints letti dal file csv o esf di ETS.
  > ** Se non è stato importato il file ETS **, il nodo fungerà da ricevitore/trasmettitore cieco. In questo caso, oltre al payload, è necessario specificare, mel messaggio passato al nodo, il datapoint da trasmettere al bus KNX. Non appena arriva un telegramma dal bus KNX, il nodo proverà a decodificare automaticamente il datagramma e genererà un payload in uscita verso il Flow.

- **Nome**

  > Nome del nodo. Normalmente viene autocompilato usando il device name preso dal file ETS, se presente.

- **Topic**
  > Il topic del nodo. Se vuoto, verrà usato l'**indirizzo di gruppo** (comportamento di Default).

## OPZIONI AVANZATE

---

- **Passa msg di ingresso sull'uscita**

  > * <code>No</code>:<br/> il messaggio in ingresso non verrà passato in uscita.<br/>
  > * <code>Si</code>:<br/> il messaggio in ingresso, verrà unito al messaggio in uscita.<br/>
  > * <code>Si, ma metti il msg in ingresso, nella proprietà msg.inputmessage del messaggio in uscita</code>:<br/> il messaggio in ingresso verrà unito a quello in uscita, ma verrà inserito nella proprietà msg.inputmessage del messaggio in uscita. Questo è utile nel caso le proprietà del messaggio in ingresso, abbiano dei nomi uguali a quelli del messaggio in uscita di knx-ultimata, che potrebbero portare a dei comportamenti non voluti.<br/>
  

### OUTPUT (invio datagrammi sul bus KNX)

- **Tipo Output**

  > * <code>Scrittura</code>: il nodo invierà il payload al bus KNX come messaggio di "Scrittura" (standard). <br/>
  > * <code>Risposta </code>: il nodo invierà il payload al bus KNX come messaggio di "risposta" (nel caso in cui  tu voglia creare la tua "risposta" personalizzata, a una richiesta di lettura).<br/>
  > * <code>Lettura</code>: il nodo invia una richiesta di lettura sul bus KNX (quindi poi aspettati un telegramma di "risposta" dal device interrogato). Puoi passare come input al nodo qualsiasi payload. Non importa, tanto non verrà preso in considerazione.
  > * <code>Nessun output. Solo aggiornamento (aggiorna solo il valore del nodo, senza scrivere sul BUS KNX)</code>:<br/> non invia nulla. Aggiorna semplicemente il valore del nodo KNX-Ultimate (una specie di "Stato passivo). E' utile nel caso serva mantenere uno stato senza scriverlo sul bus, ma leggendolo in un secondo momento con un comando di lettura (per esempio "readrequest")<br/>
  
- **Invia payload al bus KNX solo se modificato (filtro RBE)**

  > Il filtro RBE trasmette i dati solo se il payload cambia. Il nodo scrive sul bus KNX solo se il messaggio ricevuto differisce dal valore corrente. Ad esempio, se la luce della cucina è accesa (true) e si invia nuovamente un messaggio true al nodo, il valore non verrà riscritto sul bus. Questo è utile per evitare loop, ma se devi inviare più volte un messaggio sempre uguale, disattiva il filtro.


### INPUT (ricezione datagrammi dal bus KNX)

- **Leggi il valore alla connessione/riconnessione**
  
  > Alla connessione/riconnessione, il nodo invierà una richiesta di "lettura" all'indirizzo di gruppo specificato in <b> Indirizzo di gruppo </b> o, se hai selezionato <i>Modalità Universale</i>, su tutti gli indirizzi di gruppo specificati nel file ETS.
  > KNX-Ultimate salva tutti i valori degli indirizzi di gruppo su file ed alla disconnessione/riconnessione/riavvio di node-red, vengono resi di nuovo disponibili a tutti i nodi. Puoi scegliere se richiedere il valore del nodo dal BUS oppure dal file, oppure dal file e, in mancanda del file, dal BUS. Se hai selezionato anche "Reagisci all'evento risposta", il valore verrà anche inviato in uscita sul flow.

- **Reagisci solo se il payload del bus KNX è cambiato (filtro RBE)**

  > Con il filtro RBE, il nodo riceve i dati solo se il datagramma che arriva dal bus KNX cambia differisce dal valore corrente. Ad esempio, se la luce della cucina è accesa (true) ed il nodo riceve un altro true dal bus KNX, il valore non verrà inviato al Flow.

- **Reagisci all'evento Scrittura (Write)**

  > Normalmente i devices KNX inviano un telegramma di scrittora "write" quando vogliono inviare un valore sul BUS KNX. Se selezioni questa opzione, le richieste di scrittura ricevute verranno ricevute dal nodo.

- **Reagisci all'evento Risposta (Response)**

  > I devices KNX inviano un telegramma di risposta "reponse" ogni qualvolta devono notificare uno stato, come ad esempio la risposta alla richiesta se una luce è accesa Se selezionato, le risposte ricevute verranno ricevute dal nodo.

- **Reagisci all'evento Lettura (Read)**

  > Puoi inviare un telegramma di richiesta di lettura "read" se vuoi che un device ti risponda in merito al suo stato. Ad esempio puoi chiedere se una luce è accesa. Se selezionato, le richieste di lettura ricevute verranno ricevute dal nodo e questo può essere utilizzato per creare una risposta peronalizzata con un <i>Tipo di output</i>impostato su "Risposta". Guarda la Wiki, c'è un esempio di come creare un Virtual Device.

- **Invio automatico del valore del nodo come risposta al bus KNX**

  > Abilitato solo se l'opzione "Modalità universale" non è selezionata, funziona insieme a **Reagisci all'evento GroupValue read**. Se selezionato, ogni volta che il nodo riceve una richiesta di lettura dal bus, invia una risposta al bus KNX con il valore di payload memorizzato. Se il valore è sconosciuto/non inizializzato, invia il valore predefinito che hai indicato nella casella di testo.

---

## FORMATTAZIONE DEL VALORE DEI MESSAGGI CUSTOM KNX

Questa sezione consente di manipolare il valore proveniente da KNX BUS e di generare un payload formattato.</br>

### VALORI NUMERICI (le operazioni vengono eseguite in questo ordine)

- **Moltiplica**

  > Moltiplicare o dividere il valore.

- **Decimali**

  > Seleziona il numero di decimali. Il valore verrà poi arrotondato.

- **Negativi**

  > A volte può essere necessario manipolare i valori negativi, se questi non hanno senso. Ad esempio, se hai una lavatrice spenta e un misuratore di potenza collegato, a volte il wattmetro mostra un valore negativo, ad esempio -0,4 Watt. Con questa opzione, è possibile inviare 0 ogni volta che il valore è negativo.


<br/>
<br/>

## VEDI ANCHE
* [CONFIG Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-1.-Gateway-configuration)
* [MSG dal nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-3.-Messages-from-the-node)
* [MSG al nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-4.-Messages-to-the-node)
* [Protezioni del nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it--Protections)
* *ESEMPI*
  * [Esempi](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-SamplesHome)




<br/>
<br/>
<p>
    <table style="font-size:12px">
        <tr>
        <th colspan="2" style="font-size:14px">Spiegazione colori</th>
        </tr>
        <tr>
        <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greendot.png"></img></td>
        <td>Reagisci ad un evento Write.</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greenring.png"></img></td>
            <td>Protezione riferimento circolare. <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki" target="_blank">See this page.</a></td>
        </tr>
        <tr>
        <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/bluedot.png"></img></td>
        <td>Reagisci ad un evento Response.</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/bluering.png"></img></td>
            <td>Invio automatico del valore al bus come "Response" <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Virtual-Device" target="_blank">Vedi Virtual Device.</a></td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greudot.png"></img></td>
            <td>Reagisci ad un evento read.</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greyring.png"></img></td>
            <td>Filtro RBE: nessun telegramma inviato.</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/reddot.png"></img></td>
            <td>Errore o disconnessione.</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/redring.png"></img></td>
            <td>Nodo disabilitato per riferimento circolare.</td>
        </tr>
    </table>
</p>
