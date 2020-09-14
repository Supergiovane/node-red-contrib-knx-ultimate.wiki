## MESSAGGI IN USCITA DAL NODO

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>

Supponiamo di aver fornito un indirizzo di gruppo e un datapoint al nodo, manualmente o con l'aiuto del file ETS.<br/>

<pre>
msg = {
    topic: "0/1/2" <i>(Contiene il topic del nodo, ad esempio "MyTopic". Se il topic del nodo non è impostato, viene usato l'indirizzo di gruppo, ad esempio "0/1/2")</i>
    payload: false 
    previouspayload: true <i>(Valore precedente del nodo)</i>
    payloadmeasureunit: "%" <i>(Unità di misura del payload)</i>
    payloadsubtypevalue: "Start" <i>(Sottotipo del datapoint, ad esempio, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm)</i>
    devicename: "Lampada del tavolo" <i>(Nome del nodo)</i>
    knx: 
        event: "GroupValue_Write" <i>(o "GroupValue_Response", o "GroupValue_Read")</i>
        dpt: "1.001"
        dptdesc: "Umidità" <i>(Descrizione dell'unità di misura del valore del payload)</i>
        source: "15.15.22"
        destination: "0/1/2" <i>(E' l'indirizzo di gruppo del destinatario del telegramma)</i>
        rawValue: buffer[1]raw <i>(o null, se "GroupValue_Read")</i>
            0: 0x0 <i>(Valore non decodificato)</i>
    }} </pre>
<br/>

## MESSAGGI IN USCITA DAL NODO IN "MODALITA' UNIVERSALE"
Qui hai 2 opzioni: con o senza il file ETS. <br/>
L'importazione del file ETS è il <b> metodo suggerito </b>. Se importi il file ETS, il nodo eseguirà automaticamente la decodifica del datapoint e fornirà anche il nome del dispositivo.<br/>
Se importi il file ETS, il nodo tenterà di decodificare il telegramma.<br/>

<pre>
msg = {
    topic: "0/1/2" <i>(Contiene l'indirizzo di gruppo del destinatario del telegramma)</i>
    payload: false <i>(Telegramma decodificato automaticamente. Se non hai importato <b>il file ETS</b>, il nodo cercherà di decodificare ugualmente il telegramma <b>ma potresti ottenere dei valori errati</b>)</i>
    payloadmeasureunit: "%" <i>(Unità di misura del payload)</i>
    payloadsubtypevalue: "Start" <i>(ottotipo del datapoint, ad esempio, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm.)</i>
    devicename: "(Primo piano->Cucina) Luce tavolo" <i>(Contiene il percorso completo del dispositivo, oppure il nome del nodo nel caso in cui <b> non sia stato importato il file ETS</b> ))</i> 
    knx: 
        event: "GroupValue_Write" <i>(o "GroupValue_Response", o "GroupValue_Read")</i>
        dpt: "1.001" <i>(Se non hai importayo <b>il file ETS</b>, rappresenta il datapoint con il quale il nodo ha cercato di decodificare il telegramma)</i>
        dptdesc: "Umidità" <i>(payload's measure unit description)</i>
        source: "15.15.22"
        destination: "0/1/2" <i>(Contiene l'indirizzo di gruppo del destinatario del telegramma, uguale al topic)</i>
        rawValue: buffer[1]raw <i>(oppure null, se "GroupValue_Read")</i>
            0: 0x0 <i>(Valore non decodificato)</i>
    }} </pre>
<br/>