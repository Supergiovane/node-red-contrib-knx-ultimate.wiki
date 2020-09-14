![Logo](https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/logo-big.png)


KNX-Ultimate è un nodo che permette di controllare la tua installazione KNX tramite node-red.
Perché ciò accada, un router ETH KNX è obbligatorio e se sei qui, probabilmente ne hai già uno e probabilmente hai già provato altri nodi knx.
Spero che questo ti piaccia, perché ho fatto un grande sforzo per fare ciò di cui avevo veramente bisogno, un nodo copy/paste friendly, con molte funzioni e la possibilità di utilizzare gli indirizzi di gruppo esportati da ETS.
Sulla barra di navigazione, puoi selezionare la pagina wiki di tuo interesse.

## Funzionalità principali

<details> <summary> Stand alone o con file esportato da ETS in formato CSV o ESF (ETS Inside friendly) </summary>

Puoi impostare i tuoi indirizzi di gruppo, i datapoints e il nome dei dispositivi, o manualmente, oppure puoi importare l'elenco degli indirizzi di gruppo ETS e fare in modo che il datatpoint e il nome dei dispositivi vengano popolati automaticamente.

</details>
<details> <summary> Suggerimento di compilazione automatico</summary>

Se importi il ​​tuo file ETS, inizia a digitare l'indirizzo del gruppo o il nome del dispositivo nella casella di testo "Indirizzo gruppo" e verrà visualizzato un elenco di possibili corrispondenze. Basta selezionare un elemento nell'elenco per fare in modo che il datapoint e il nome del dispositivo vengano popolati automaticamente. È quindi possibile accettare i campi popolati automaticamente o modificarli.

</details>
<details> <summary> Codifica/decodifica automatica dei datagrammi KNX </summary>

Passa semplicemente un payload  al nodo (true, false, una stringa o qualsiasi valore numerico) e ricevi semplicemente un payload  (true, false, una stringa o qualsiasi valore numerico) da utilizzare nel tuo flow.

</details>
<details> <summary>Doppia personalità </summary>

Il nodo può agire come un singolo dispositivo (ad esempio con Indirizzo di gruppo 0/0/1) o può essere utilizzato come nodo universale, catturando tutti i messaggi provenienti dal bus KNX, contenenti l'indirizzo del gruppo, il nome del dispositivo, il payload decodificato automaticamente e altre informazioni utili. Il nodo può fungere anche da trasmettitore KNX universale (è possibile passare un messaggio al nodo, contenente l'indirizzo del gruppo di destinazione, il tipo di datapont e il payload).

</details>
<details> <summary>Emula un vero dispositivo KNX </summary>

È possibile utilizzare il nodo per emulare un dispositivo KNX fisicamente inesistente. Il nodo si comporterà esattamente come un normale dispositivo KNX e risponderà anche alle richieste di lettura provenienti dal bus KNX, inviando il valore del payload corrente al bus KNX.

</details>
<details> <summary>Visualizzazione dello stato personalizzabile </summary>

Puoi selezionare cosa vedere nello stato (la riga sotto il nodo). Ad esempio, è possibile selezionare per visualizzare il valore del payload corrente e l'ora dell'ultima modificata, o anche il nome del dispositivo.

</details>
<details> <summary>Autoprotezione </summary>

Il Nodo ti protegge da te stesso. [Vedi qui](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it--Protections)

</details>
<details> <summary>Filtro RBE input / output incorporato </summary>

Se attivi l'RBE, il nodo reagisce solo se viene modificato il payload dal bus KNX o dal messaggio in ingresso dal tuo flow.

</details>
<details> <summary>Riconoscimento automatico del tipo di interfaccia KNX</summary>

Supporto completo per interfacce IP e router IP. Si consiglia l'uso di router IP a causa della semplice configurazione e stabilità in un ambiente di grandi dimensioni.

</details>
<details> <summary>Compatibile con vecchie interfacce</summary>

L'opzione "Sopprimere ACK" consente la compatibilità con le vecchie interfacce IP, come ad esempio l' IP SWG1 148-1AB22 di Siemens, ecc ...

</details>
<details> <summary>Opzioni granulari </summary>

Il nodo è molto semplice da usare, "pronto all'uso", ma è possibile plasmarlo per raggiungere qualsiasi obiettivo desiderato.

</details>
<details> <summary>Nodo WATCHDOG per connessione di backup e notifica KNX </summary>

È possibile verificare lo stato della connessione del bus KNX ed attivare un router KNX/IP secondario, in caso di guasto del primario.

</details>
<details> <summary>Nodo WATCHDOG per modificare al volo la configurazione del gateway KNX </summary>

Modifica IP, porta ecc ... dell'interfaccia o del router KNX/IP, tramite msg.

</details>

<br/>

### LAVORARE CON IL FILE CSV O ESF di ETS
Invece di creare un nodo knx-ultimate per ogni indirizzo di gruppo da controllare, è possibile importare il file di indirizzi di gruppo ETS.
Grazie a ciò, il nodo knx-ultimate in cui è stato selezionato **Modalità universale**, diventa un nodo di input / output universale, in grado di decodificare tutti i datapoints, indirizzi di gruppo e nomi dei dispositivi (ad esempio: Lampada soggiorno). Basta inviare il payload al nodo knx-ultimate; lo codificherà con il datapoint corretto e lo invierà al bus. Allo stesso modo, quando il nodo knx-ultimate riceve un telegramma dal bus, invierà al tuo flow un payload decodificato  usando il datapoint specificato nel file ETS.
> Puoi lavorare con un mix di nodi knx-ultimate, alcuni con **Modalità universale** selezionati e altri no. Sei assolutamente libero! Guarda questo video di YouTube

<a href="https://youtu.be/egRbR_KwP9I"><img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/yt.png' width='60%'></a>

