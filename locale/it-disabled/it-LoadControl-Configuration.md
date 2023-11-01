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


```javascript

msg = {
  "topic": "Home Total Consumption", // Node Name
  "operation": "Increase Shedding" or "Decrease Shedding" or operation reflecting the input message (disable, enable, reset), // Operation
  "device": "Washing machine", // Device shedded
  "ga": "", // Group address of the shedded device
  "totalPowerConsumption": 3100, // Current power consumption
  "wattLimit": 3000, // Limit you set in the config window
  "payload": 1, // Current shedding stage
}

```

<br/>
<br/>

## MESSAGGIO IN INGRESSO AL NODO


```javascript
msg.readstatus = true
```

Forza la lettura dei valori dal BUS KNX, di ogni device nella lista. ***Il nodo fa già tutto da solo***, ma nel caso occorresse, è possibile usare questo comando per forzare una rilettura dei valori di corrente (Watt).


```javascript
msg.enable = true
```

Abilita il nodo.


```javascript
msg.disable = true
```

Disabilita il nodo.


```javascript
msg.reset = true
```

Resetta gli stati del nodo e riaccende tutti i dispositivi.

<br/>
<br/>

## ESEMPIO

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleLoadControl">CLICK HERE FOR THE EXAMPLE</a>

<br/>
<br/>
<br/>