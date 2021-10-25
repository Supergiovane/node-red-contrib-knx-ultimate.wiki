## MESSAGGI DAL NODO LOGGER

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Logger-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

**File compatibile con diagnostica ETS**

Puoi salvare il payload sul filesystem o, per esempio, puoi inviarlo ad un server FTP. Successivamente lo puoi leggere con la diagnostica di ETS.

<pre>
msg = {
        topic:"MyLogger" 
        payload: "CommunicationLog xmlns=http://knx.org/xml/telegrams/01 Telegram Timestamp=2020-03-27T07:32:39.470Z Service=L_Data.ind...." (Rappresenta la stringa contenente tutto il file XML di ETS)
    } 
</pre>
<br/>


**Contatore telegrammi KNX**

Messaggio emesso dal nodo ad ogni conteggio:

<pre>
msg = {
        topic:"",
        payload:10,
        countIntervalInSeconds:5,
        currentTime:"25/10/2021, 11:11:44"
    } 
</pre>
<br/>




