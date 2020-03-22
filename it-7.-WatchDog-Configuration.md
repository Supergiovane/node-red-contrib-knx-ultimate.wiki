<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
# WatchDog

**Che cosa fa?**
1. Verifica la corretta comunicazione/connessione del BUS KNX inviando un telegramma a intervalli regolari, controllando la risposta e inviando un messaggio al flow in caso di interruzione della connessione al bus KNX. Ci sono due livelli di controllo, vedi sotto.
2. Cambia i parametri di configurazione del gateway, cioè la connessione al router/interfaccia KNX/IP (ad esempio, se disponi di 2 router KNX/IP e vuoi passare da uno all'altro, per il backup della connessione). <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank"> Vedi qui come fare. </a>

**Controllo di livello Ethernet e KNX Twisted Pair**
Il WatchDog ha due livelli di controllo. Il primo controlla solo la connessione tra knx-Ultimate e il router/interfaccia KNX/IP. Il secondo livello controlla l'intero percorso, dal nodo knx-Ultimate al Gateway Ethernet, al doppino TP Konnex e viceversa; questo implica l'uso di un dispositivo KNX fisico, che possa rispondere ad una richiesta di lettura (ad esempio un attuatore luci che dispone di un oggetto "Stato").


Il nodo WatchDog è un nodo potente per la segnalazione di errori e problemi di connessione. <br/>
È quindi possibile inviare un'e-mail all'installatore KNX responsabile per il proprio edificio oppure passare automaticamente a un router / interfaccia KNX / IP di backup nell'installazione, <a href = "https://github.com/Supergiovane/node- red-contrib-knx-ultimate / wiki / -Sample --- WatchDog "target =" _ blank "> usando questo metodo </a>.


## SETTINGS

* **Gateway**
> Selected KNX gateway.

* **Check level**
> ***Ethernet level*** : *(Doesn't work with KNX/IP Inferfaces or knxd, only works with **KNX/IP Routers**)* Basic check thus very useful. It checks the connection between KNX-Ultimate Gateway and your KNX/IP Router/Interface<br/>
Set the **Group Address to monitor** to a fake, not existant, not real Group Address. This avoids a real KNX Device with this group address to respond.<br/>
<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/WatchDogEthernetLevel.png" width="90%"><br/>

> ***Ethernet and KNX TP level*** : Complete check. It works either with KNX/IP Routers and KNX/IP Interfaces (as well as knxd). By using a physical KNX device responding to a read request (for example a light actuator having a status group address set), it checks the connection between KNX-Ultimate and this physical KNX device, by issuing a read request and by awaiting a response telegram from this device. Any error on the ethernet trunk or on the KNX Twisted Pair trunk will be notified. To setup this check level, you need to reserve a Group Address and add it to a "Status" output of your KNX Actuator. For example, if you have a light actuator, it has for sure a "light status" output that can **respond** to a **read request**.<br/>
In ETS, assign an Output of this Gira KNX Actuator to a Light **Status** (for example 12/0/0). Every time the Watchdog node asks for the status, the Gira KNX Actuator will respond. The WatchDog then know, that your KNX Twisted Pair connection is up and running.<br/>
<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/WatchDogEthernetKNXTPLevel.png" width="90%"><br/>

* **Group Address to monitor**
> The node will send a telegram to this address and monitors the message flowing through the KNX BUS.

* **Name**
> Node's name.

* **Auto start the watchdog timer**
> The watchdog timer starts automatically on deploy or on node-red start.

## ADVANCED OPTIONS
***

* **Retry interval (in seconds)**
> The node sends a telegram to the KNX bus at this time interva, in seconds. For example, <b>6</b> indicates that the telegram is sent every 6 seconds.

* **Number of retry before giving an error**
> After the telegram has been sent for this amount of times, without any response from KNX Bus, the note throws an error on output pin 2.
