<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
# WatchDog

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

**Che cosa fa?**
1. Verifica la corretta comunicazione/connessione del BUS KNX inviando un telegramma a intervalli regolari, controllando la risposta e inviando un messaggio al flow in caso di interruzione della connessione al bus KNX. Ci sono due livelli di controllo, vedi sotto.
2. Cambia i parametri di configurazione del gateway, cioè la connessione al router/interfaccia KNX/IP (ad esempio, se disponi di 2 router KNX/IP e vuoi passare da uno all'altro, per il backup della connessione). <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank"> Vedi qui come fare. </a>
3. Forza la connessione/disconnessione del gateway dal BUS KNX e contestualmente attiva/disattiva i tentativi di riconnessione. <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank"> Vedi qui come fare. </a>


**Controllo di livello Ethernet e KNX Twisted Pair**
Il WatchDog ha due livelli di controllo. Il primo controlla solo la connessione tra knx-Ultimate e l'interfaccia KNX/IP in unicast. Il secondo livello controlla l'intero percorso, dal nodo knx-Ultimate al Gateway Ethernet, al doppino TP Konnex e viceversa; questo implica l'uso di un dispositivo KNX fisico, che possa rispondere ad una richiesta di lettura (ad esempio un attuatore luci che dispone di un oggetto "Stato").<br/><br/>


Il nodo WatchDog è un nodo potente per la segnalazione di errori e problemi di connessione. <br/>
È quindi possibile inviare un'e-mail all'installatore KNX responsabile per il proprio edificio oppure passare automaticamente a un router / interfaccia KNX / IP di backup nell'installazione, <a href = "https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sampl---WatchDog" target ="_ blank"> usando questo metodo </a>.


## IMPOSTAZIONI

* **Gateway**
> Selezione il gateway KNX.

* **Livello controllo**
> ***Ethernet*** : Controlla la connessione tra il gateway knx-ultimate in modalità unicast e la tua interfaccia IP KNX <br/>
Il controllo viene fatto "pingando" l'intefaccia; non tutte le interfacce rispondono al ping. In questo caso, occorre utilizzare il livello di controllo successivo. <br/>
<img src = "https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/WatchDogEthernetLevel.png" width = "90%"> <br/>

> ***Ethernet e KNX TP*** : Controllo completo. Funziona con router KNX/IP ed interfacce KNX/IP (oltre a knxd). Utilizzando un dispositivo KNX fisico che risponde a una richiesta di lettura (ad esempio un attuatore luce che ha un indirizzo di gruppo per lo stato), controlla la connessione tra KNX-Ultimate e questo dispositivo KNX fisico, emettendo una richiesta di lettura e attendendo un telegramma di risposta da questo dispositivo. Qualsiasi errore sul trunk Ethernet o sul trunk KNX Twisted Pair verrà notificato. Per impostare questo livello di controllo, è necessario impostare un indirizzo di gruppo in ETS ed aggiungerlo all'uscita "Stato" dell'attuatore KNX. Ad esempio, un attuatore luce ha sicuramente un'uscita di "stato luce" che può **rispondere** ad una **richiesta** di lettura. <br/>
In questo esempio: in ETS, assegnare un'uscita di questo attuatore KNX Gira allo stato della luce (ad esempio 12/0/0). Ogni volta che il nodo Watchdog richiede lo stato, L'attuatore Gira risponderà. Il WatchDog quindi capisce che la tua connessione KNX Twisted Pair è attiva e funzionante. <br/>
<img src = "https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/WatchDogEthernetKNXTPLevel.png" width = "90%"> <br/>

* **Indirizzo di gruppo da monitorare**
> Il nodo invierà un telegramma a questo indirizzo.

* **Nome**
> Nome del nodo.

* **Avvio automatico del timer del watchdog**
> Il timer del watchdog si avvia automaticamente al momento del deploy o all'avvio di node-red.

## OPZIONI AVANZATE
***

* **Riprova ogni (in secondi)**
> Il nodo invia un telegramma al bus KNX in questo intervallo di tempo, in secondi. Ad esempio, <b>6</b> indica che il telegramma viene inviato ogni 6 secondi.

* **Numero di tentativi prima di dare un errore**
> Dopo che il telegramma è stato inviato per questo numero di volte, senza aver ottenuto alcuna risposta dal bus KNX, il nodo genera un errore sul pin di uscita 2.


<br/>
<br/>

## VEDI ANCHE
* [Messaggi dal Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-8.-WatchDog-Messages-from-the-node)
* [Messaggi al Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-9.-WathDog-Messages-to-the-node)
* *ESEMPI*
    * [Esempi WatchDog](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog)