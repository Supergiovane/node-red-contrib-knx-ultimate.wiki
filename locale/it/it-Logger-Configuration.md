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

## VEDI ANCHE
* [Messaggi dal Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Messages-from-the-node)
* [Messaggi al Nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Messages-to-the-node)
* *ESEMPI*
    * [Esempi Logger](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample)