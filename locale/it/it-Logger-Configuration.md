<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
# Logger

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

**A cosa serve?**

Il nodo logger registra tutti i telegrammi, crea un file compatibile con la diagnostica ETS e lo rende disponibile sul payload ad intervalli regolari. <br/>
Puoi salvare il file usando un nodo "file", oppure per esempio inviarlo via FTP. Puoi aprire il file direttamente dal menu diagnostico di ETS ed analizzare o fare il replay dei telegrammi.<br/>
Inoltre, conta i telegrammi in un periodo di tempo prestabilito.
<br/> <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample" target="_blank">Esempi qui.</a>


## IMPOSTAZIONI

* **Gateway**
> Seleziona il gateway.

* **Topic**
> Topic del nodo.

* **Name**
> Nome del nodo

## File compatibile con diagnostica ETS
***

* **Avvia il timer automaticamente**
> Avvia automaticamente il timer per la creazione deil file ETS, all'avvio di node-red ed al deploy.

* **Nuovo file XML ogni (in minuti)**
> Il nuovo file ETS verrà creato alla scadenza di questo intervallo ed inviato in uscita come payload.

* **Numero massimo di righe nel file (0 = nessun limite)**
> Puoi limitare il numero di righe nel file. Se, durante l'intervallo specificato sopra, le righe sono maggiori del valore che hai scelto, le più vecchie vengono via via eliminate.

<br/>
<br/>

## Contatore telegrammi KNX
***

* **Avvia il timer automaticamente**
> Avvia automaticamente il timer per la creazione deil file ETS, all'avvio di node-red ed al deploy.

* **Intervallo conteggio (in secondi)**
> Indica ogni quanto emettere un messaggio sul flow, contenente il conteggio dei telegrammi. Espresso in secondi.

<br/>
<br/>

---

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
<br/>





## VEDI ANCHE
* *ESEMPI*
    * [Esempi Logger](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample)