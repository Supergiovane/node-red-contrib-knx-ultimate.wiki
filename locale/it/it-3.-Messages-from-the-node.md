## MESSAGGI IN USCITA DAL NODO

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

Supponiamo di aver fornito un indirizzo di gruppo e un datapoint al nodo, manualmente o con l'aiuto del file ETS.<br/>

```javascript
msg = {
    topic: "0/1/2" // (Contiene il topic del nodo, ad esempio "MyTopic". Se il topic del nodo non è impostato, viene usato l'indirizzo di gruppo, ad esempio "0/1/2")
    payload: false 
    previouspayload: true // (Valore precedente del nodo)
    payloadmeasureunit: "%" // (Unità di misura del payload)
    payloadsubtypevalue: "Start" // (Sottotipo del datapoint, ad esempio, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm)
    devicename: "Lampada del tavolo" // (Nome del nodo)
    knx: 
        event: "GroupValue_Write" // (o "GroupValue_Response", o "GroupValue_Read")
        dpt: "1.001"
        dptdesc: "Umidità" // (Descrizione dell'unità di misura del valore del payload)
        source: "15.15.22"
        destination: "0/1/2" // (E' l'indirizzo di gruppo del destinatario del telegramma)
        rawValue: buffer[1]raw // (o null, se "GroupValue_Read")
            0: 0x0 // (Valore non decodificato)
    }},
    emulate : true // In caso il gateway sia impostato in modalità simulazione (consulta la documentazione del nodo gateway), altrimenti non c'è questa proprietà.    
 ```
<br/>

## MESSAGGI IN USCITA DAL NODO IN "MODALITA' UNIVERSALE"
Qui hai 2 opzioni: con o senza il file ETS. <br/>
L'importazione del file ETS è il **metodo suggerito**. Se importi il file ETS, il nodo eseguirà automaticamente la decodifica del datapoint e fornirà anche il nome del dispositivo.<br/>
Se importi il file ETS, il nodo tenterà di decodificare il telegramma.<br/>

```javascript
msg = {
    topic: "0/1/2" // (Contiene l'indirizzo di gruppo del destinatario del telegramma)
    payload: false // (Telegramma decodificato automaticamente. Se non hai importato**il file ETS**, il nodo cercherà di decodificare ugualmente il telegramma**ma potresti ottenere dei valori errati**)
    payloadmeasureunit: "%" // (Unità di misura del payload)
    payloadsubtypevalue: "Start" // (ottotipo del datapoint, ad esempio, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm.)
    devicename: "(Primo piano->Cucina) Luce tavolo" // (Contiene il percorso completo del dispositivo, oppure il nome del nodo nel caso in cui **non sia stato importato il file ETS**)) 
    knx: 
        event: "GroupValue_Write" // (o "GroupValue_Response", o "GroupValue_Read")
        dpt: "1.001" // (Se non hai importayo **il file ETS**, rappresenta il datapoint con il quale il nodo ha cercato di decodificare il telegramma)
        dptdesc: "Umidità" // (payload's measure unit description)
        source: "15.15.22"
        destination: "0/1/2" // (Contiene l'indirizzo di gruppo del destinatario del telegramma, uguale al topic)
        rawValue: buffer[1]raw // (oppure null, se "GroupValue_Read")
            0: 0x0 // (Valore non decodificato)
    }},
    emulate : true // In caso il gateway sia impostato in modalità simulazione (consulta la documentazione del nodo gateway), altrimenti non c'è questa proprietà.    
```
<br/>

## MESSAGGI IN USCITA DAL NODO IN MODALITA' VIRTUAL DEVICE 

Puoi trovare qui un esempio di [Virtual Device](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Virtual-Device)

```javascript
 {
   topic: '5/0/1',
   payload: true,
   devicename: 'Light Status',
   event: 'Update_NoWrite',
   eventdesc: "The value has been updated from another node and hasn't been received from KNX BUS",
   previouspayload: true
 }
 ```