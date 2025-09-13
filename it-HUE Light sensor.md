<p> Questo nodo ti consente di ottenere gli eventi dal tuo dispositivo di movimento tonalità. </p>

Qui puoi ottenere gli eventi di luce dei sensori di luce Hue, che rappresentano un valore lux, evetytime la luce ambientale cambia. <br/>
Inizia a digitare nel campo GA, il nome o l'indirizzo di gruppo del dispositivo KNX, i dispositivi disponibili iniziano a mostrare mentre si digita.

**Generale**
| Proprietà | Descrizione |
|-|-|
|KNX GW |Seleziona il gateway KNX da utilizzare |
|Bridge Hue |Seleziona il ponte Hue da utilizzare |
|Sensore Hue |Sensore Hue da utilizzare.I pulsanti disponibili iniziano a mostrare mentre digiti
|Leggi lo stato all'avvio |Leggi lo stato all'avvio ed emetti l'evento al bus KNX all'avvio/riconnessione.(Predefinito "no") |

|Proprietà |Descrizione |
|-------- |------------------------------------------------- |
|Lux |Il valore Lux verrà inviato a questo indirizzo di gruppo.|

### Output

1. Output standard
: payload (intero): l'output standard del comando.

### Dettagli

`msg.payload` viene utilizzato come payload del messaggio pubblicato.
Contiene l'evento dettagliato inviato da Hue Devicem in modo da poterlo usare per quello che vuoi.
