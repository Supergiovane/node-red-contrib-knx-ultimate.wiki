<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## IMPOSTAZIONI DEL CONTROLLER SCENE

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **Gateway**

> Gateway KNX selezionato.

- **Richiamo scena**, **Datapoint** e **Valore trigger**

> Indirizzo di gruppo per il richiamo della scena. Esempio 0/0/1. Il controller di scena reagirà ai telegrammi provenienti da questo indirizzo di gruppo, per richiamare la scena. Il datapoint è il tipo di datapoint (DPT) dell'indirizzo di gruppo *Richiamo scena*. Il valore di trigger è il valore che deve essere inviato sul BUS KNX per attivare la scena. **Ricorda**: richiamare o salvare una scena tramite un comando DIM, inserisci nel **Valore Trigger**, la stringa corretta ({decr_incr:1,data:5} se dim a cresere, {decr_incr:0,data:5} se dim a diminuire).


- **Salvataggio scena**, **Datapoint** e **Valore trigger**

> Indirizzo di gruppo per il salvataggio di una scena. Esempio 0/0/2. Il controller di scena reagirà ai telegrammi provenienti da questo indirizzo di gruppo, salvando tutti i valori correnti di tutti i dispositivi nella scena. Ogni volta che si preme un reale pulsante knx, ad esempio di una pulsantiera in soggiorno, il controller di scena leggerà i valori di tutti i dispositivi nella scena e lo salverà in una memoria non volatile. Il datapoint è il tipo di datapoint (DPT) dell'indirizzo di gruppo *Salvataggio scena*. Il valore di trigger è il valore che deve essere inviato sul BUS KNX per salvare la scena. **Ricorda**: richiamare o salvare una scena tramite un comando DIM, inserisci nel **Valore Trigger**, la stringa apposita ({decr_incr:1,data:5} se dim a cresere, {decr_incr:0,data:5} se dim a diminuire).

- **Nome**

> Nome nodo, nel formato "*Richiama:* nome dispositivo utilizzato per richiamare la scena / *Salva:* nome dispositivo per salvare la scena". Ma puoi impostare qualsiasi nome tu voglia.

- **Topic**
> Topic del nodo.

## CONFIGURARE UNA SCENA

Devi aggiungere dispositivi alla scena, come un normale dispositivo reale di controllo scena. Questo è un elenco, ogni riga rappresenta un dispositivo.<br/>
***Il nodo controller scena salva il valore aggiornato di tutti i dispositivi facenti parte della scena, non appena riceve un nuovo valore dal BUS.***

- **Pulsante AGGIUNGI**

> Aggiungi una riga all'elenco.

- **Righe dei dispositivi**

> Il primo campo è l'indirizzo del gruppo, il secondo è il datapoint, il terzo è il valore predefinito per questo dispositivo nella scena (questo valore verrà ignorato se hai salvato una scena tramite l'indirizzo di gruppo del campo **salvataggio scena**). Sotto, c'è il nome del dispositivo, che puoi cambiare a piacimento.<br/>Per inserire una *pausa*, digita **wait** nel primo campo ed un numero che rappresenta il tempo (in millisecondi) della pausa, ad esempio **2000**<br/>

- **Pulsante Rimuovi**

> Rimuove un dispositivo dalla scena.

<br/>
<br/>

## VEDI ANCHE

* [Messaggi dal nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-MSG-from-the-node)
* [Messagi al nodo](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-MSG-to-the-node)
* *ESEMPI*
    * [Sample Scene Controller](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Sample-Scene-Node)