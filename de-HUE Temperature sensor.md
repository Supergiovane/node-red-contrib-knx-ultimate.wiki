Mit diesem Knoten können Sie die Ereignisse aus Ihrem Farbtemperaturgerät erhalten.Hier können Sie die Ereignisse der Farbtemperatur erhalten, die einen Celsius -Wert darstellen, evetytime Die Umgebungstemperatur ändert sich.Tippen Sie im Feld GA, der Name oder der Gruppenadresse Ihres KNX -Geräts, die avaierbaren Geräte werden beim Eingeben angezeigt. </P>

**Allgemein**
| Eigenschaft | Beschreibung |
|-|-|
|KNX GW |Wählen Sie das zu verwendende KNX -Gateway |
|Hue Bridge |Wählen Sie die zu verwendende Farbtonbrücke aus |
|Farbtonsensor |Hue -Sensor, der verwendet werden soll.Die bloßbaren Schaltflächen werden beim Tippen angezeigt
|Status bei Startup lesen |Lesen Sie den Status beim Start und geben Sie das Ereignis bei Startup/Wiederverbindung an den KNX -Bus aus.
(Standard "nein") |

** KNX **
| Eigenschaft | Beschreibung |
|-|-|
|Temperatur |Temperaturwert in Celsius Grad |

### Ausgänge

1. Standardausgabe
: Nutzlast (Ganzzahl): Die Standardausgabe des Befehls.

### Details

`msg.payload` wird als Nutzlast der veröffentlichten Nachricht verwendet.
Es enthält das detaillierte Ereignis, das Ihr Hue Devicem gesendet hat, damit Sie es für alles verwenden können, was Sie wollen.
