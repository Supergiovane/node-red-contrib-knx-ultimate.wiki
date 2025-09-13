<p> Mit diesem Knoten können Sie die Ereignisse aus Ihrem Farbton -Bewegungsgerät erhalten. </p>

Hier können Sie die Hue -Licht -Sensoren -Licht -Ereignisse erhalten, die einen Lux -Wert darstellen, evetytime Das Umgebungslicht ändert sich. <br/>
Tippen Sie in das Feld GA, die Name oder die Gruppenadresse Ihres KNX -Geräts, die avabaren Geräte werden beim Eingeben angezeigt.

**Allgemein**
| Eigenschaft | Beschreibung |
|-|-|
|KNX GW |Wählen Sie das zu verwendende KNX -Gateway |
|Hue Bridge |Wählen Sie die zu verwendende Farbtonbrücke aus |
|Farbtonsensor |Hue -Sensor, der verwendet werden soll.Die bloßbaren Schaltflächen werden beim Tippen angezeigt
|Status bei Startup lesen |Lesen Sie den Status beim Start und geben Sie das Ereignis bei Startup/Wiederverbindung an den KNX -Bus aus.(Standard "nein") |

|Eigenschaft |Beschreibung |
|-------- |---------------------------------------------- |
|Lux |Der Lux -Wert wird an diese Gruppenadresse gesendet.|

### Ausgänge

1. Standardausgabe
: Nutzlast (Ganzzahl): Die Standardausgabe des Befehls.

### Details

`msg.payload` wird als Nutzlast der veröffentlichten Nachricht verwendet.
Es enthält das detaillierte Ereignis, das Ihr Hue Devicem gesendet hat, damit Sie es für alles verwenden können, was Sie wollen.
