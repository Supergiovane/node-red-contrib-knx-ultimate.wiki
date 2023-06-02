<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## IMPOSTAZIONI NODO ALERTER

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

Con il nodo Alerter puoi segnalare ad un display oppure al nodo node-red-contrib-tts-ultimate (feedback audio) se i dispositivi selezionati sono allertati, cioè hanno payload **true**.<br/>
Il nodo emette messaggi ad intervalli determinati (un messaggio alla volta) contenenti i dettagli di ciascun dispositivo allertato. Per esempio, il nodo può avvisarti di quante e quali finestre sono aperte.<br/>
Il nodo riceve direttamente dal BUS KNX i valori dei dispositivi. Inoltre, puoi inviare al nodo messaggi personalizzati, non legati a dispositivi KNX.<br/>
La pagina di esempio ti spiega bene come utilizzare il nodo.<br/>

- **Gateway**

> Gateway KNX selezionato. E' possibile anche non selezionare alcun gateway; in questo caso, verranno considerati solo i messaggi in ingresso al nodo.


- **Nome**

> Nome nodo.

- **Modalità avvio allerta**

> Qui puoi selezionare l'evento che scantenerà l'inizio dell'invio dei messaggi dei dispositivi allertati.

- **Intervallo tra ciascun messaggio (in secondi)**

> Intervallo tra ciascun messaggio in uscita dal nodo.



## DISPOSITIVI DA MONITORARE

Qui puoi aggiungere dispositivi da monitorare.<br/>
Digita il nome del dispositivo o il suo indirizzo di gruppo.<br/>

- **Leggi il valore di ogni device alla connessione/riconnessione**
  
 > Alla connessione/riconnessione, il nodo invierà sul BUS una richiesta di "lettura" all'indirizzo di gruppo di ogni device.
 

- **Pulsante AGGIUNGI**

> Aggiungi una riga all'elenco.


- **Righe dei dispositivi**

> Il primo campo è l'indirizzo del gruppo (ma puoi anche inserire un testo qualsiasi, che puoi usare con i messaggi in igresso, guarda la pagina di esempio), il secondo è il nome del dispositivo **(MAX 14 CARATTERI)**, il terzo è il nome lungo del dispositivo.

- **Pulsante Rimuovi**

> Rimuove un dispositivo dall'elenco.

<br/>
<br/>

## MESSAGGIO IN USCITA DAL NODO

PIN1: Il nodo emette un messaggio per ogni dispositivo allertato, ad intervalli selezionabili.<br/>
PIN2: Il nodo emette un messaggio unico contenente tutti i dispositivi allertati.<br/>
PIN3: Il nodo emette un messaggio contenente solamente l'ultimo dispositivo allertato.<br/>

**PIN1**

```javascript

msg = {
    "topic":"0/1/12",
    "count":3, // numero TOTALE di dispositivi allertati
    "devicename":"Bedroom window",
    "longdevicename":"Main Bedroom window",
    "payload":true
}

```

**PIN2**

```javascript

msg = {
    "topic":"door, 0/0/11, 0/1/2, 0/0/9",
    "devicename":"Main Door, Applique soggiorno, Applique taverna, Luce studio",
    "longdevicename":"Main Entry Door, Applique lato tavolino soggiorno, Applique lato proiettore taverna, Luce soffitto studio",
    "count":4,
    "payload":true
    }

```

**PIN3**

```javascript

msg = {
    "topic":"0/1/12",
    "count":3, // numero TOTALE di dispositivi allertati
    "devicename":"Camera letto",
    "longdevicename":"Finestra camera da letto",
    "payload":true
}

```

Messaggio in uscita quando tutti i dispositivi sono a riposo

**PIN1, PIN2, PIN3**

```javascript

msg = {
    "topic":"",
    "count":0,
    "devicename":"",
    "longdevicename":"",
    "payload":false
}

```

<br/>
<br/>

## MESSAGGIO IN INGRESSO AL NODO


```javascript
msg.readstatus = true
```

Legge il valore di ogni device nella lista.


```javascript
msg.start = true
```

Inizia il ciclo di invio di tutti i dispositivi allertati. Il ciclo termina con l'ultimo dispositivo allertato. Per riperter il ciclo, inviare nuovamente questo messaggio in ingresso.

<br/>

**Alert dispositivo personalizzato** <br/>

Per aggiornare il valore true/false di un dispositivo personalizzato, puoi inviare questo messaggio in ingresso


```javascript

msg = {
    "topic":"door",
    "payload":true // Oppure false per resettare l'alert di questo dispositivo
}

```

<br/>

## ESEMPIO

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleAlerter">CLICK HERE FOR THE EXAMPLE</a>

<br/>
<br/>
<br/>
