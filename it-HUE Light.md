<p> Questo nodo ti consente di controllare la luce della tua tonalità di Philips e le luci raggruppate e ottiene anche gli stati di queste luci, da inviare al bus KNX. </p>

**Generale**
| Proprietà | Descrizione |
|-|-|
|KNX GW |Seleziona il gateway KNX da utilizzare |
|Bridge Hue |Seleziona il ponte Hue da utilizzare |
|Nome |Luce tonalità o tonalità Luce raggruppata da utilizzare.Le luci e i gruppi disponibili iniziano a presentarsi mentre digita

<br/>

** Opzioni **

Qui puoi scegliere gli indirizzi KNX per essere collegati ai comandi/stati della luce Avable Hue. <br/>
Inizia a digitare nel campo GA, il nome o l'indirizzo di gruppo del dispositivo KNX, i dispositivi disponibili iniziano a mostrare mentre si digita.

**Interruttore**
| Proprietà | Descrizione |
|-|-|
|Controllo |Questo GA viene utilizzato per accendere/disattivare la luce della tonalità tramite un valore KNX booleano True/False |
|Stato |Collegalo all'indirizzo del gruppo di stato dell'interruttore della luce |

<br/>

** Dim **
| Proprietà | Descrizione |
|-|-|
|Control Dim |Relativo dimetti la luce della tonalità.È possibile impostare la velocità di attenuazione nella scheda ** _ comportamento _ **.|
|Controllo % |Cambia la luminosità della luce della tonalità assoluta (0-100%) |
|Stato % |Collegalo all'indirizzo del gruppo KNX di luminosità della luce |
|Dim Speed ​​(MS) |La velocità di oscuramento, in millisecondi.Questo vale per la ** luce ** e anche per i ** datapoint dignite bianche ** in sintonizzazione.È "calcolato dallo 0% al 100%.|
|Min Dim Luminosità |La luminosità minima che la lampada può raggiungere.Ad esempio, se si sta dimmulando la luce, la luce smetterà di attenuare la luminosità specificata.|
|Max Dim Brightness |La massima luminosità che la lampada può raggiungere.Ad esempio, se si sta dimmulando la luce, la luce smetterà di attenuare la luminosità specificata.|

<br/>

** bianco sintonizzabile **
| Proprietà | Descrizione |
|-|-|
|Control Dim |Cambia la temperatura bianca della luce della tonalità, usando DPT 3.007 Dimming.È possibile impostare la velocità di attenuazione nella scheda ** _ _ ** |
|Controllo % |Cambia la temperatura bianca della luce della tonalità, usando il DPT 5.001.Un valore di 0 è completamente caldo, un valore di 100 è pieno di freddo
|Stato %|L'indirizzo del gruppo di stato della temperatura leggera.DataPoint è 5.001 valore assoluto.0 è completamente caldo, 100 ha freddo. |
|Controllo Kelvin |** DPT 7.600: ** Imposta la temperatura della luce della tonalità in gradi Kelvin, usando la gamma KNX da 2000 a 6535. Questo intervallo verrà quindi trasformato in Mirek. <br/> ** DPT 9.002: ** Imposta la temperatura usando Philips Hue Range: 2000k - 6535k (Ambiace Range inizia a 2200k).Si prega di essere consapevoli, la conversione può produrre leggermente cambiamenti nel valore dei gradi Kelvin, a causa di KNX RGB o Kelvin gradi alla conversione dei gradi Mirek.
|Stato Kelvin |** DPT 7.600: ** Ottieni la temperatura della luce della tonalità in gradi Kelvin, usando la gamma KNX da 2000 a 6535. Questa gamma verrà quindi trasformata in gradi di Kelvin. <br/> ** DPT 9.002: ** Ottieni la temperatura usando la gamma di Hue Philips: 2000k - 6535k (Ambiace Range a 2200k).Si prega di essere consapevoli, la conversione può produrre leggermente cambiamenti nel valore dei gradi di Kelvin, a causa di KNX RGB o Kelvin gradi alla conversione dei gradi Mirek.|
|Inverti Dim Direction |Inverte la direzione fioca.|
<br/>

** RGB/HSV **
| Proprietà | Descrizione |
|-|-|
|** sezione RGB ** ||
|Controllo RGB |Questo comando viene utilizzato per cambiare il colore della luce della tonalità.DataPoint accettato è RGB Triplet (R, G, B).Il nodo gestisce la correzione del colore di gamma.Non appena si invia un KNX TELEGRAN COLORE, la luce si accende e imposta il colore e la luminosità, derivata dalla percezione umana della luminosità.Non appena si invia un telegramma KNX con R, G, B impostato a zero, la luce si spegne |
|Stato RGB |L'indirizzo del gruppo di stato del colore della luce.DataPoint accettato è RGB Triplet (R, G, B) |
|** Sezione HSV ** ||
|Color H Dim |Cagliare attraverso il cerchio cromatico HSV (HUE), usando DPT 3.007 Dimming.È possibile impostare la velocità di attenuazione nella scheda ** _ _ ** |
|Stato H %|Stato del circolo cromatico HSV. |
|Control S Dim |Cambia la saturazione del colore della luce, usando DPT 3.007 Dimming.È possibile impostare la velocità di attenuazione nella scheda ** _ _ ** |
|Stato S %|L'indirizzo del gruppo di stato di saturazione del colore chiaro. |
|Dim Speed ​​(MS) |La velocità di oscuramento, in millisecondi, dal basso alla scala superiore.|
                                                              
Per controllare la "V" (luminosità) dell'HSV, utilizzare i controlli standard della scheda ** Dim **.


<br/>

** Effetti **
| Proprietà | Descrizione |
|-|-|
|Blink |_true_ battito la luce, _false_ smettila di lampeggiare.Sbatte la luce accesa e spenta.Utile per la segnalazione.Funziona con tutte le luci da tonalità.|
|Ciclo di colore |_True_ Ciclo di avvio, _False_ Ciclo di arresto.Cambia casualmente il colore della luce della tonalità a intervallo regolare.Funziona con tutte le luci Hue con capacità di colore.L'effetto colore inizierà 10 secondi dopo il set.|

<br/>

**Comportamento**

|Proprietà |Descrizione |
|------------------------------------------------- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Leggi lo stato all'avvio |Leggi lo stato della luce HUE all'avvio del nodo-rosso o al rosso nodo-rosso del nodo e invia quello stato al bus KNX |
|Stato di luminosità KNX |Aggiorna lo stato dell'indirizzo del gruppo di luminosità KNX, ogni volta che la lampada Hue viene accesa/disattivata.Le opzioni sono ** quando Hue Light è spento, inviare lo 0%.Quando accesa, ripristinare il valore precedente (comportamento KNX predefinito) ** e ** lasciano come (comportamento di tonalità predefinito) **.Se si dispone di Dimmer KNX con stato di luminosità, come MDT, l'opzione suggerita è *** quando la luce della tonalità è disattivata, inviare lo 0%.Quando accesa, ripristinare il valore precedente (comportamento KNX predefinito) *** |
|Accendi comportamento |Imposta il comportamento delle luci quando acceso.Puoi scegliere tra comportamenti diversi. <br/> ** Seleziona colore: ** La luce verrà accesa con il colore di tua scelta.Per cambiare il colore, fai clic sul selettore dei colori (sotto il controllo*Seleziona colore*). <br/> ** Seleziona temperatura e luminosità: ** La luce verrà accesa con la temperatura (kelvin) e la luminosità (0-100) di tua scelta. <br/> ** Nessuna: ** La luce manterrà il suo ultimo stato.Nel caso in cui tu abbia abilitato l'illuminazione notturna, dopo la fine della notte, la lampada riprenderà lo stato del colore/temperatura/luminosità fissata al giorno.|
|Illuminazione notturna |Permette di impostare un particolare colore/luminosità della luce di notte.Le opzioni sono le stesse del giorno.È possibile selezionare una temperatura/luminosità o colore.Una temperatura accogliente di 2700 Kelvin, con una luminosità del 10% o 20%, è una buona scelta per la luce notturna del bagno
|Giorno/notte |Seleziona l'indirizzo di gruppo utilizzato per impostare il comportamento giorno/notte.Il valore dell'indirizzo di gruppo è _true_ se giorno, _false_ se notturno.|
|Valore giorno/notte invertito |Inverti i valori dell'indirizzo di gruppo _day/night_.Il valore predefinito è ** non controllato **.|
|Leggi lo stato all'avvio |Leggi lo stato all'avvio ed emetti l'evento al bus KNX all'avvio/riconnessione.(Predefinito "no") |
|Override Modalità notturna |È possibile sovrascrivere la modalità notturna cambiando manualmente la luce come descritto qui: ** Passa alla modalità Day spostando rapidamente il Ligth OFF e poi solo questa luce) ** fa ciò che ha descritto e agisce solo su questa luce.** Passa alla modalità Day mediante rapido spegnimento del LIGTH OFF e quindi (applica tutti i nodi leggeri) ** agisce a tutti i nodi leggeri, impostando l'indirizzo del gruppo Day/Night in modalità Day.|
|Pin di input/output del nodo |Nascondi o mostra i pin di input/output.I pin di input/output consentono al nodo di accettare l'ingresso MSG dal flusso e inviare l'uscita MSG al flusso.L'MSG di input deve seguire gli standard API V.2 HUE.Questo è un esempio di MSG, che accende la luce: <code> msg.on = {"on": true} </code>.Fare riferimento alla [pagina API HUE ufficiale] (§url0§) |

### Nota

La funzione Dimming funziona in modalità ** KNX `start` e` stop` **.Per iniziare a Dimming, invia solo un telegramma KNX "Start".Per smettere di oscurarsi, invia un telegramma KNX "Stop".Per favore ** ricorda che **, quando imposti le proprietà del tuo muro.

<br/>

** Assistente di casa esporta **

|Proprietà |Descrizione |
|------------------------------------------------- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Yaml |Ottieni o imposta le proprietà del nodo in base al formato di Yaml Assistente Home.Modificando le proprietà del nodo, lo YAML verrà automaticamente creato.È possibile copiarlo e incollarlo nel file di configurazione dell'assistente di casa "knx_lights.yaml".Non ancora implementato: allo stesso modo, se si copia il descrittore a singolo luce dal file di configurazione Assistente Home Assistente "KNX_LIGHTS.YAML e incollalo qui, le proprietà del nodo relativo verranno impostate automaticamente.|

<br/>