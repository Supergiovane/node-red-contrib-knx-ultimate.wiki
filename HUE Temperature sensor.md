<p>This node lets you get the events from your HUE temperature device. Here you can get the HUE temperature events, that represents a celsius value, evetytime the ambient temp changes. Start typing in the GA field, the name or group address of your KNX device, the avaiable devices start showing up while you're typing.</p>

**General**
|Property|Description|
|--|--|
| KNX GW | Select the KNX gateway to be used |
| HUE Bridge | Select the HUE Bridge to be used |
| Hue Sensor | HUE sensor to be used. The avaiable buttons start showing up while you're typing.|
| Read status at startup | Read the status at startup and emit the event to the KNX bus at startup/reconnection.
(Default "no")|

**KNX**
|Property|Description|
|--|--|
| Temp | temperature value, in Celsius degrees |

### Outputs

1. Standard output
   : payload (integer) : the standard output of the command.

### Details

`msg.payload` is used as the payload of the published message.
It contains the detailed event sent by your Hue devicem so you can use it for whatever you want.
