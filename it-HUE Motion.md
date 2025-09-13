<p> Questo nodo ti consente di ottenere gli eventi dal tuo dispositivo di movimento tonalità. </p>

Qui puoi ottenere gli eventi di movimento Hue.
Inizia a digitare nel campo GA, il nome o l'indirizzo di gruppo del dispositivo KNX, i dispositivi disponibili iniziano a mostrare mentre si digita.

**Generale**
| Proprietà | Descrizione |
|-|-|
|KNX GW |Seleziona il gateway KNX da utilizzare |
|Bridge Hue |Seleziona il ponte Hue da utilizzare |
|Sensore Hue |Sensore Hue da utilizzare.I pulsanti disponibili iniziano a mostrare mentre digiti

|Proprietà |Descrizione |
|-------- |----------------------------------------------------------------------------------------------------------------------------------------------- |
|Motion |Non appena qualcuno si muove nell'intervallo del dispositivo di movimento, viene inviato un valore _true_ kNX a questo indirizzo di gruppo, altrimenti viene inviato _false_.|

### Output

1. Output standard
: payload (booleano): l'output standard del comando.** Vero ** per il movimento |** FALSO ** per la fine del movimento.

### Dettagli

`msg.payload` viene utilizzato come payload del messaggio pubblicato.
Contiene l'evento dettagliato inviato da Hue Devicem in modo da poterlo usare per quello che vuoi.
