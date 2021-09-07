## MESSAGGI IN USCITA DAL WATCHDOG 

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-8.-WatchDog-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

Il nodo WatchDog emette un messaggio ogni volta che riceve un errore da uno dei tuoi nodi knx-ultimate nei tuoi flussi o quando il watchdog intercetta un errore di comunicazione del bus KNX.<br />

**Quando il watchdog segnala un problema di connessione**

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-7.-WatchDog-Configuration" target="_blank">Guarda qui.</a>

```javascript
msg = {
        type:"BUSError" 
        checkPerformed: "Ethernet" per il controllo base, o "Eth+KNX" per il controllo completo. 
        nodeid: "23HJ.2355" // (L'ID del nodo che ha causato l'errore. Puoi cercare il nodo che ha segnalato l'errore, usando la funzione "cerca" di node-red)
        payload: true
        description: // (descrizione dell'errore)
    }
```
<br/>

**In caso di errore di uno dei nodi KNX-Ultimate**

```javascript
msg = {
        type:"NodeError" 
        checkPerformed: "Self KNX-Ultimate node reporting a red color status"
        nodeid: "23HJ.2355" // (The node ID causing the error, so you can find it using node-red "search" funtion)
        payload: true
        description: // (KNX-Ultimate node reports his error here)
        completeError:{
            nodeid: "23HJ.2355" // (L'ID del nodo che ha causato l'errore. Puoi cercare il nodo che ha segnalato l'errore, usando la funzione "cerca" di node-red)
            topic: "0/1/1" // (o il "topic" custom impostato sul nodo knx-ultimate)
            devicename: "Luce cucina"
            GA: "0/1/1"

        }
    } 
```
<br/>

**In caso di nuova impostazione del gateway, usanto il messaggio msg.setGatewayConfig**

```javascript
msg = {
        type:"setGatewayConfig" 
        checkPerformed: "The Watchdog node changed the gateway configuration."
        nodeid: "23HJ.2355" // (L'ID del nodo che ha impostato la nuova configurazione. Puoi cercare il nodo usando la funzione "cerca" di node-red)
        payload: true
        description: "New Config issued to the gateway. IP:224.0.23.12 Port:3671 PhysicalAddress:15.15.1 BindLocalInterface:Auto"
        completeError:""
    } 
```
<br/>

**In caso di fozatura connessione/disconnessione del gateway**

```javascript
msg = {
        type:"connectGateway" 
        checkPerformed: "The Watchdog issued a connection/disconnection to the gateway."
        nodeid: "23HJ.2355" // (L'ID del nodo. Puoi cercare il nodo usando la funzione "cerca" di node-red)
        payload: true // true se hai richiesto la connessione, false se hai richiesto la disconnessione
        description: "Connection"
        completeError:""
    } 
```
<br/>



