<p> Questo nodo ti consente di ottenere gli eventi dal tuo dispositivo rotante Hue, ad esempio il quadrante del tap. </p>

Il dispositivo quadrante TAP ha 4 pulsanti e 1 manopola rotante.
Puoi trovare i 4 pulsanti nel nodo del pulsante ** Hue **, non qui!
Il servizio rotante del quadrante del tap, può inviare un Dim (dataPoint 3.007), luminosità assoluta (datapoint 5.001) al bus KNX,
o un colore casuale (datapoint 232.600) all'indirizzo del gruppo selezionato.

**Generale**
| Proprietà | Descrizione |
|-|-|
|KNX GW |Seleziona il gateway KNX da utilizzare |
|Bridge Hue |Seleziona il ponte Hue da utilizzare |
|Button Hue |Pulsante Hue da utilizzare.I pulsanti disponibili iniziano a mostrare mentre digiti

<br/>

|Proprietà |Descrizione |
|-------- |--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|Ruotare |Questo comando viene utilizzato per inviare Dim (aumento/diminuzione), luminosità abosluta o un colore casuale, a seconda del punto dati selezionato.Se viene selezionato il colore casuale (datapoint 232.600), ** rotazione in senso orario ** cambia colori casuali e ** rotazione in senso antiorario ** Imposta la luce su ** bianco ** |

### Output

1. Output standard
: payload (stringa | oggetto): l'output standard del comando.

### Dettagli

`msg.payload` viene utilizzato come payload del messaggio pubblicato.
Se contiene un oggetto verrà convertito in una stringa JSON prima di essere inviata.
Contiene l'evento dettagliato inviato da Hue Devicem in modo da poterlo usare per quello che vuoi.
