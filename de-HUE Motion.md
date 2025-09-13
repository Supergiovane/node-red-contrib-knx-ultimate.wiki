<p> Mit diesem Knoten können Sie die Ereignisse aus Ihrem Farbton -Bewegungsgerät erhalten. </p>

Hier können Sie die Hue -Motion -Ereignisse erhalten.
Tippen Sie in das Feld GA, die Name oder die Gruppenadresse Ihres KNX -Geräts, die avabaren Geräte werden beim Eingeben angezeigt.

**Allgemein**
| Eigenschaft | Beschreibung |
|-|-|
|KNX GW |Wählen Sie das zu verwendende KNX -Gateway |
|Hue Bridge |Wählen Sie die zu verwendende Farbtonbrücke aus |
|Farbtonsensor |Hue -Sensor, der verwendet werden soll.Die bloßbaren Schaltflächen werden beim Tippen angezeigt

|Eigenschaft |Beschreibung |
|-------- |------------------------------------------------------------------------------------------------------------------- |
|Bewegung |Sobald sich jemand in den Bereich des Bewegungsgeräts bewegt, wird ein _true_ Knx -Wert an diese Gruppenadresse gesendet, ansonsten wird _false_ gesendet.|

### Ausgänge

1. Standardausgabe
: Nutzlast (Boolean): Die Standardausgabe des Befehls.** Richtig ** für Bewegung |** Falsch ** für Bewegungsende.

### Details

`msg.payload` wird als Nutzlast der veröffentlichten Nachricht verwendet.
Es enthält das detaillierte Ereignis, das Ihr Hue Devicem gesendet hat, damit Sie es für alles verwenden können, was Sie wollen.
