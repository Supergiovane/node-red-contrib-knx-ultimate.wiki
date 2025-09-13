<p> Mit diesem Knoten können Sie die Ereignisse von Ihrem Farbton -Rotationsgerät abrufen, z. B. das Tap -Zifferblatt. </p>

Das Tap -Dial -Gerät verfügt über 4 Tasten und 1 Drehknopf.
Sie finden die 4 Tasten im Knoten ** Hue -Taste **, nicht hier!
Der Rotary -Service des Tap -Diales kann einen DIM (DataPoint 3.007), absolute Helligkeit (DataPoint 5.001) an den KNX -Bus senden, senden.
oder eine zufällige Farbe (DataPoint 232.600) zur ausgewählten Gruppenadresse.

**Allgemein**
| Eigenschaft | Beschreibung |
|-|-|
|KNX GW |Wählen Sie das zu verwendende KNX -Gateway |
|Hue Bridge |Wählen Sie die zu verwendende Farbtonbrücke aus |
|Farbtaste |Hue -Taste, die verwendet werden soll.Die bloßbaren Schaltflächen werden beim Tippen angezeigt

<br/>

|Eigenschaft |Beschreibung |
|-------- |--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
|Drehen |Dieser Befehl wird entweder zum Senden von DIM (erhöht/verringert), abendeiler Helligkeit oder zufälliger Farbe verwendet, abhängig vom ausgewählten Datenpunkt.Wenn die zufällige Farbe (DataPoint 232.600) ausgewählt ist, ** im Uhrzeigersinn ändert ** Änderungen zufällige Farben und ** gegen den Uhrzeigersinn ** das Licht auf ** weiß ** |

### Ausgänge

1. Standardausgabe
: Payload (Zeichenfolge | Objekt): Die Standardausgabe des Befehls.

### Details

`msg.payload` wird als Nutzlast der veröffentlichten Nachricht verwendet.
Wenn es ein Objekt enthält, wird es vor dem Versenden in eine JSON -Zeichenfolge konvertiert.
Es enthält das detaillierte Ereignis, das Ihr Hue Devicem gesendet hat, damit Sie es für alles verwenden können, was Sie wollen.
