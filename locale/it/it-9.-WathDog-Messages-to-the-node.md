# MESSAGGI

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

Il nodo WatchDog accetta msg di input ed emette msg di output. Di seguito, una spiegazione del formato del messaggio da inviare al nodo.



## AVVIO ED ARRESTO DEL WATCHDOG
Per avviare ed arrestare il watchdog, devi utilizzare:<br/>

**AVVIO WATCHDOG** <br/>
<pre>
// Avvio del WatchDog
msg.start = true;
return msg;
</pre>

**ARRESTO WATCHDOG** <br/>
<pre>
// Arresto del WatchDog
msg.start = false;
return msg;
</pre>


## MODIFICA IMPOSTAZIONI ROUTER/INTERFACCIA KNX/IP

Con **msg.setGatewayConfig**, è possibile modificare l'IP, la porta, l'indirizzo fisico e così via, dell'interfaccia o router KNX/IP, precedentemente impostati.<br/>
Il nodo modificherà le impostazioni e si riconnetterà con nuovi parametri. <br/>
Fai attenzione: se riavvii node-red, le nuove impostazioni vengono ripristinate a quelle specificate nella finestra di configurazione. <br/>
TUTTI i parametri sono OPZIONALI <br/>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank"> vedi qui per altri esempi. </a>

```javascript

// IP: IP of your KNX/IP Router or Interface
// Port: Port of your KNX/IP Router or Interface
// PhysicalAddress: Physical address your KNX/IP Router or Interface (this is not a Group Address, this is a physical address indicating the physical device in your KNX installation)
// BindToEthernetInterface: "Auto" (for automatic detection) or the ethernet interface name, for example "en0".
// All these parameters are optional

msg.setGatewayConfig={IP:"224.0.23.12",Port:3671,PhysicalAddress:"15.15.1",BindToEthernetInterface:"Auto"};
return msg;
```

Tutte le proprietà sono opzionali. Se vuoi, per esempio, solamente modificare l'indirizzo IP:

```javascript

// IP: IP of your KNX/IP Router or Interface
msg.setGatewayConfig={IP:"224.0.23.12"};
return msg;
```

**FORZARE LA DISCONNESSIONE DEL GATEWAY E DISABILITARNE L'AUTORICONNESSIONE** <br/>

```javascript
// Force the gateway's disconnection from the BUS and stop the reconnection's attempts.
msg.connectGateway = false;
return msg;
```

**FORZARE LA CONNESSIONE DEL GATEWAY ED ABILITARNE L'AUTORICONNESSIONE** <br/>

```javascript
// Force the gateway's connection to the BUS and activate the reconnection's attempts.
msg.connectGateway = true;
return msg;
```



