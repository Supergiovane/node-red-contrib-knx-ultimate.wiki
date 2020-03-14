![Logo](https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/logo-big.png)


Questo nodo utilizza la libreria knx.js per eseguire l'oparazione e leggere il telegramma dal bus KNX.
Perché ciò accada, un router ETH KNX è obbligatorio e se sei qui, probabilmente ne hai già uno e probabilmente hai già provato altri nodi knx da npm.
Spero che ti piaccia questo, perché ho fatto un grande sforzo per fare ciò di cui avevo veramente bisogno, un nodo amichevole copia / incolla, con molte funzioni e la possibilità di utilizzare gli indirizzi di gruppo esportati CSV ETS.
Sulla barra di navigazione, puoi selezionare la pagina wiki di tuo interesse.

## Punti salienti

<details> <summary> Stand alone o con file esportato ETS in formato CSV o ESF (ETS Inside friendly) </summary>

È possibile impostare il proprio indirizzo di gruppo, il punto dati e il nome del dispositivo oppure è possibile importare l'elenco degli indirizzi di gruppo ETS e fare in modo che il nome del dispositivo e il nome del dispositivo vengano popolati automaticamente durante la digitazione dell'indirizzo del gruppo.

</details>
<details> <summary> Riempimento degli aiutanti </summary>

Se importi il ​​tuo file CSV ETS, inizia a digitare l'indirizzo del gruppo o il nome del dispositivo nella casella di testo Indirizzo gruppo e verrà visualizzato un elenco di possibili corrispondenze. Basta selezionare un elemento nell'elenco e fare in modo che il punto dati e il nome del dispositivo vengano popolati automaticamente. È quindi possibile accettare i campi popolati automaticamente o modificarlo.

</details>
<details> <summary> Codifica / decondizione automatica dei datagrammi KNX </summary>

Passa semplicemente un payload normale al nodo (true, false, una stringa o qualsiasi nymber) e ricevi semplicemente un payload normale (true, false, una stringa o qualsiasi nymber) da utilizzare nel tuo flusso.

</details>
<details> <summary> Doppia personalità </summary>

Il nodo può agire come un singolo dispositivo (ad esempio con Indirizzo di gruppo 0/0/1) o può essere utilizzato come nodo universale, catturando tutti i messaggi provenienti dal bus KNX (in questo caso il nodo genererà un flusso globale di messaggi al flusso , contenente l'indirizzo del gruppo, il nome del dispositivo, il payload decodificato automatico e altre informazioni utili). Il nodo può fungere anche da mittente KNX universale (è possibile passare un messaggio al nodo, contenente l'indirizzo del gruppo di destinazione, il tipo di datapont e il payload).

</details>
<details> <summary> Emula il vero dispositivo KNX </summary>

È possibile utilizzare il nodo per emulare un dispositivo KNX fisicamente inesistente. Il nodo si comporterà esattamente come un normale dispositivo KNX e risponderà anche alle richieste di lettura provenienti dal bus KNX, inviando il valore del payload corrente al bus KNX.

</details>
<details> <summary> Visualizzazione dello stato personalizzabile </summary>

Puoi selezionare cosa vedere nello stato (la riga sotto il nodo). Ad esempio, è possibile selezionare per visualizzare il valore del payload corrente e l'ultima volta modificata o anche il nome del dispositivo.

</details>
<details> <summary> Autoprotezione </summary>

Il Nodo ti protegge da te stesso. [Node Protections] (https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)

</details>
<details> <summary> Filtro di input / output RBE incorporato </summary>

È possibile selezionare per attivarlo o disattivarlo. Se attivo, il nodo reagisce solo se viene modificato il payload dal bus KNX o dall'input msg.

</details>
<details> <summary> Tipo di interfaccia KNX automatica </summary>

Supporto completo per interfacce IP e router IP. Si consiglia l'uso di router IP a causa della semplice configurazione e stabilità in un ambiente di grandi dimensioni.

</details>
<details> <summary> Vecchie interfacce amichevoli </summary>

L'opzione "Sopprimere ACK" consente la compatibilità con le vecchie interfacce IP, come il firmware dell'interfaccia IP SWG1 148-1AB22 di Siemens, ecc ...

</details>
<details> <summary> Opzioni granulari </summary>

Il nodo è molto semplice da usare "pronto all'uso", ma è possibile plasmarlo per raggiungere qualsiasi obiettivo desiderato.

</details>
<details> <summary> Nodo WATCHDOG per connessione di backup e notifica KNX </summary>

È possibile verificare la salute della connessione del bus KNX e passare al router KNX / IP di un altro dispositivo in caso di guasto del primario.

</details>
<details> <summary> Nodo WATCHDOG per modificare al volo la configurazione del gateway KNX </summary>

Modifica a livello di codice IP, porta ecc ... dell'interfaccia o del router KNX / IP, tramite msg.

</details>
<details> <summary> ATTIVO SVILUPPATO </summary>

Personalmente uso il mio nodo a casa, quindi mi impegno molto per svilupparlo e rispondo molto rapidamente ai tuoi "problemi di github"

</details>



<br/>

### LAVORARE CON IL FILE CSV ETS
Invece di creare un nodo knx-ultimate per ogni indirizzo di gruppo da controllare, è possibile importare il file di indirizzi di gruppo CSV ETS.
Grazie a ciò, il nodo knx-ultimate in cui è stato selezionato ** Ascolta tutti gli indirizzi di gruppo **, diventa un nodo di input / output universale, consapevole di tutti i punti dati, indirizzi di gruppo e nome del dispositivo (ad esempio: Lampada da soggiorno). Basta inviare il payload al nodo knx-ultimate e lo codificherà con il punto dati corretto e lo invierà al bus. Allo stesso modo, quando il nodo knx-ultimate riceve un telegramma dal bus, genera un payload decodificato a destra usando il punto dati specificato nel file ETS.
> Puoi lavorare con un mix di nodi knx-ultimate, alcuni con ** Ascolta tutti gli indirizzi di gruppo ** selezionati e altri no. Sei assolutamente libero! Guarda questo video di YouTube,

<a href="https://youtu.be/I32_qG7yhFc"><img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/yt.png' width='60%'></a>

