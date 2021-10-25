# MESSAGGI FLOW IN INGRESSO AL LOGGER

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Logger-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

Puoi controllare il logger attraverso dei messaggi in ingresso.

## File compatibile con diagnostica ETS

**AVVIA TIMER** <br/>
<pre>
// Avvia il timer
msg.etsstarttimer = true;
return msg;
</pre>

**FERMA IL TIMER ETS** <br/>
<pre>
// Ferma il timer
msg.etsstarttimer = false;
return msg;
</pre>

**INVIA SUBITO IL PAYLOAD** <br/>
<pre>
// Invia subito il payload con l'XML, poi riattiva il timer (nel caso il timer fosse attivo)
msg.etsoutputnow = true;
return msg;
</pre>


## CONTEGGIO TELEGRAMMI KNX

**AVVIA TIMER** <br/>
<pre>
// Avvia il timer
msg.telegramcounterstarttimer = true;
return msg;
</pre>

<br/>

**FERMA IL TIMER** <br/>
<pre>
// Ferma il timer
msg.telegramcounterstarttimer = false;
return msg;
</pre>

**INVIA SUBITO IL PAYLOAD** <br/>
<pre>
// Invia subito il payload con in conteggio dei telegrammi
msg.telegramcounteroutputnow = true;
return msg;
</pre>




