<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## IMPOSTAZIONI NODO CONTROLLO CARICHI

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

Con il nodo Controllo Carichi puoi gestire automaticamente il distacco dei carichi (lavatrice, forno, ecc) quando il consumo di corrente supera una determinata soglia.<br/>
Lo spegnimento dei dispositivi avviene in modo intelligente, controllando l'eventuale consumo del dispositivo per determinare se spegnerlo insieme ad altri, nel caso esso non sia già attivo.<br/>
Il nodo può riattivare automaticamente i carichi.<br/>
Il nodo spegne un dispositivo (o più dispositivi alla volta), in base all'ordine che hai selezionato.<br/>


- **Gateway**

> Gateway KNX selezionato. E' possibile anche non selezionare alcun gateway; in questo caso, verranno considerati solo i messaggi in ingresso al nodo.


- **Monitor W**

> Qui devi inserire l'indirizzo di gruppo che rappresenta il consumo totale del tuo edificio.

- **Soglia W**

> Qui devi inserire la soglia massima che il tuo contatore elettrico può sopportare. Al superamento di tale soglia, il nodo inizia a spegnere i dispositivi.

- **Ritardo distacco (s)**

> Questo valore (espresso in secondi) indica ogni quanto tempo il nodo valuterà il consumo e spegnerà ciascun dispositivo.


- **Ritardo ripristino (s)**

> Questo valore (espresso in secondi) indica ogni quanto tempo il nodo valuterà il consumo e riaccenderà ciascun dispositivo che era stato spento.



## CONTROLLO CARICHI

Qui puoi aggiungere dispositivi da spegnere in caso di sovraccarico.<br/>

- **Prima riga**
  
> Scegli il dispositivo da spegnere. Digita il nome del dispositivo o il suo indirizzo di gruppo.<br/>
 

- **Seconda riga**
  
> Qui devi inserire l'eventuale indirizzo di gruppo che indica il consumo del dispositivo scelto nella prima riga. **E' un parametro opzionale**. Se il dispositivo sta consumando più di un determinato numero di Watt, vuol dire che è in uso. Se consuma meno, il dispositivo sarà considerato "non in uso" e verrà spento sia questo che quello successivo in una volta sola.<br/>


- **Ripristino automatico**
 
> Se abilitato, il dispositivo viene riattivato automaticamente allo scadere del "ritardo ripristino".
 
<br/>
<br/>

## MESSAGGIO IN USCITA DAL NODO

<pre>
msg = {
  "topic": "Home Total Consumption", // Node Name
  "operation": "Increase Shedding" or "Decrease Shedding" or operation reflecting the input message (disable, enable, reset), // Operation
  "device": "Washing machine", // Device shedded
  "ga": "", // Group address of the shedded device
  "totalPowerConsumption": 3100, // Current power consumption
  "wattLimit": 3000, // Limit you set in the config window
  "payload": 1, // Current shedding stage
}
</pre>

<br/>
<br/>

## MESSAGGIO IN INGRESSO AL NODO

<code>msg.readstatus = true</code>

Forza la lettura dei valori dal BUS KNX, di ogni device nella lista. ***Il nodo fa già tutto da solo***, ma nel caso occorresse, è possibile usare questo comando per forzare una rilettura dei valori di corrente (Watt).

<code>msg.enable = true</code>

Abilita il nodo.

<code>msg.disable = true</code>

Disabilita il nodo.

<code>msg.reset = true</code>

Resetta gli stati del nodo e riaccende tutti i dispositivi.

<br/>
<br/>

## ESEMPIO

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/LoadControl.png" width="90%"><br/>

In this example, you can see how the Load Control works.

**Copy this code and paste it into your flow**

<details><summary>View code</summary>

> Adjust the nodes according to your setup

<code>
[{"id":"a3a1f9a93681b9c1","type":"knxUltimateLoadControl","z":"e2999439eaab99b3","server":"5e540685a6f45bf0","name":"Home Total Consumption","topic":"5/4/2","dpt":"14.056","wattLimit":"3000","sheddingCheckInterval":"15","sheddingRestoreDelay":"60","GA1":"0/1/1","DPT1":"1.001","Name1":"Washing machine","autoRestore1":false,"MonitorGA1":"5/4/3","MonitorDPT1":"14.056","MonitorName1":"Wh Washing machine","GA2":"0/1/8","DPT2":"1.001","Name2":"Oven","autoRestore2":true,"MonitorGA2":"5/4/4","MonitorDPT2":"14.056","MonitorName2":"Wh Oven","GA3":"0/1/9","DPT3":"1.001","Name3":"Thermal Inverter","autoRestore3":true,"MonitorGA3":"","MonitorDPT3":"1.001","MonitorName3":"","GA4":"","DPT4":"1.001","Name4":"","autoRestore4":false,"MonitorGA4":"","MonitorDPT4":"1.001","MonitorName4":"","GA5":"","DPT5":"1.001","Name5":"","autoRestore5":false,"MonitorGA5":"","MonitorDPT5":"1.001","MonitorName5":"","x":350,"y":180,"wires":[["57cc07b3164dacb3"]]},{"id":"57cc07b3164dacb3","type":"debug","z":"e2999439eaab99b3","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","targetType":"full","statusVal":"","statusType":"auto","x":550,"y":180,"wires":[]},{"id":"d0519ab4fdd98f9e","type":"inject","z":"e2999439eaab99b3","name":"Reset","props":[{"p":"reset","v":"true","vt":"bool"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","x":110,"y":140,"wires":[["a3a1f9a93681b9c1"]]},{"id":"c1484c7288602eb3","type":"inject","z":"e2999439eaab99b3","name":"Read Status","props":[{"p":"readstatus","v":"true","vt":"bool"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","x":130,"y":180,"wires":[["a3a1f9a93681b9c1"]]},{"id":"5c92c8f0b5f689ae","type":"inject","z":"e2999439eaab99b3","name":"Enable","props":[{"p":"enable","v":"true","vt":"bool"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","x":110,"y":220,"wires":[["a3a1f9a93681b9c1"]]},{"id":"8e692908ddf5eb12","type":"inject","z":"e2999439eaab99b3","name":"Disable","props":[{"p":"disable","v":"true","vt":"bool"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","x":110,"y":260,"wires":[["a3a1f9a93681b9c1"]]},{"id":"52aed36938991e9a","type":"comment","z":"e2999439eaab99b3","name":"Load control with shedding stages","info":"","x":190,"y":100,"wires":[]},{"id":"5e540685a6f45bf0","type":"knxUltimate-config","host":"224.0.23.12","port":"3671","physAddr":"15.15.22","hostProtocol":"Multicast","suppressACKRequest":false,"csv":"","KNXEthInterface":"Auto","KNXEthInterfaceManuallyInput":"","statusDisplayLastUpdate":true,"statusDisplayDeviceNameWhenALL":true,"statusDisplayDataPoint":false,"stopETSImportIfNoDatapoint":"stop","loglevel":"error","name":"KNX Gateway","localEchoInTunneling":true,"delaybetweentelegrams":"50","delaybetweentelegramsfurtherdelayREAD":"1","ignoreTelegramsWithRepeatedFlag":false,"keyringFileXML":"","autoReconnect":"yes"}]
</code>
</details>


<br/>
<br/>
<br/>
