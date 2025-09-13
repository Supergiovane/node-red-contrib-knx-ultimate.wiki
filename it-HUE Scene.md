<p> Questo nodo ti consente di ricordare una scena di tonalità, tramite knx. </p>

Il nodo ha 2 opzioni operative: modalità semplice e modalità multi.
** Modalità semplice ** è la modalità più semplice, in cui è possibile attivare una scena di tonalità utilizzando un punto dati booleano o un punto dati della scena KNX.
** MULTI MODE ** è la più potente, in cui per più numeri di scena KNX, è possibile attivare più scene di tonalità.
Inizia a digitare nel campo GA, il nome o l'indirizzo di gruppo del dispositivo KNX, i dispositivi disponibili iniziano a mostrare mentre si digita.
Funziona anche con il campo di testo della scena Hue.

**Generale**
| Proprietà | Descrizione |
|-|-|
|KNX GW |Seleziona il gateway KNX da utilizzare |
|Bridge Hue |Seleziona il ponte Hue da utilizzare |

** Scheda in modalità singola **
| Proprietà | Descrizione |
|-|-|
|SCENA HUE |Scena della tonalità da controllare.Le scene disponibili iniziano a presentarsi mentre digita
|Ricorda come |Questo imposta la modalità chiamata.|

** knx **
| Proprietà | Descrizione |
|-|-|
|RICHIAMO |Scegli il tuo indirizzo di gruppo da utilizzare per ricordare la scena della tonalità.In caso di DataPoint 1.x, inviare _true_ a quell'indirizzo di gruppo per ricordare la scena, _false_ per spegnere tutte le luci appartenenti alla scena.|
|# |Seleziona il numero della scena KNX.Visibile solo con DataPoint 18.001.|
|Stato |È lo stato della scena._True_ quando la scena è attiva, _false_ quando la scena non è attiva.|

** scheda modalità multipla **
| Proprietà | Descrizione |
|-|-|
|RICHIAMO |Scegli il tuo indirizzo di gruppo e il punto dati da utilizzare per ricordare la scena della tonalità.|

** Selettore scene **

L'elenco dei selettori della scena, contiene tutte le scene, ativate per ogni numero di scena KNX.
Fai clic sul pulsante <code>+Aggiungi </code> nella parte inferiore dell'elenco, per aggiungere una riga.
Fai clic sul <code> x </code> all'estrema destra di ogni riga, per eliminare la riga.
Trascina il <code> toast </code> (l'icona con tre righe) all'estrema sinistra di una riga, per riordinare l'elemento nell'elenco.

** scheda comportamento **
| Proprietà | Descrizione |
|-|-|
|Pin di input/output del nodo |Nascondi o mostra i pin di input/output.I pin di input/output consentono al nodo di accettare l'ingresso MSG dal flusso e inviare l'uscita MSG al flusso.L'MSG di input deve seguire gli standard API V.2 HUE.Fare riferimento alla [pagina API HUE ufficiale] (§url0§) |
