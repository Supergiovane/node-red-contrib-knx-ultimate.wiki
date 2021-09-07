<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->

## KNX-ULTIMATE DEVICE NODE SETTINGS
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

* **Gateway**

  > Selected KNX gateway.

* **Gruppenadresse**

  > Group Address. Example 0/0/1, KNX Group address to read/write to. It can be overridden by passing an input msg with * <code>msg.destination</code>.

* **Datenpunkt**

  > KNX datapoint type (DPT). It can be overridden by * <code>msg.dpt</code>.</dd>

* **Universalmodus (alle Gruppenadressen lesen)**

  > The node will react to all group addresses. As INPUT, and will notify a message containing a payload correctly decoded using the datapoints specified in the ETS csv file. As OUTPUT, it automatically decodes the payload using the right datapoint specified in the ETS csv file.
  > **Sie haben die ETS-CSV-Datei nicht importiert**, the node acts as blind receiver/transmitter. In this case, beside the payload, you need to specity the datapoint to be transmitted to the KNX bus. As soon a telegram from the KNX bus arrives, beside RAW datagram, the node will try to automatic decode the datagram and outputs a payload.

* **Node Name**

  > Node's name.

* **Topic**
  > Node's topic. If empty, _Group Address_ value will be used.

## Erweiterte Optionen

---

* **Passthrough eingang msg**

  > * <code>No</code>: the input message will not be passed to the.<br/>
  > * <code>Yes</code>: the input message will be merged with the output message.<br/>
  > * <code>Yes, but put the input msg into msg.inputmessage property of the output message</code>: the input message will be merged with the output message, but into a separate msg.inputmessage property. This is useful if the input message has property names in conflict with the knx-ultimte output message properties.

### AUSGANG (sendet ein Telegramm an den KNX-Bus)

* **Ausgabetyp**

  > * <code>Schreiben</code>:<br/> the node will send the payload to the KNX bus as a 'write' message (standard). <br/>
  > * <code>Antworten</code>:<br/> the node will send the payload to the KNX bus as a 'response' message (in case you wish to create your own 'response', in response to a read request).<br/>
  > * <code>Lesen</code>:<br/> Der Knot sendet eine Leseanforderung an den KNX-Bus (Sie erwarten dann ein Telegramm vom Typ "Antwort" vom abgefragten Gerät). Sie können alles als Payload übergeben. Es spielt keine Rolle, wir kümmern uns nicht um Payload.<br/>
  > * <code>Keine Zusendung. Nur Update (aktualisiert den Wert ohne ein Telegram auf den KNX Bus zu senden)</code>:<br/> es wird nichts an den KNX BUS gesendet. Nur den Payload aller Knoten, die zur gleichen Gruppenadresse gehören, werden aktualisiert. Dies ist bei virtuellen Geräten hilfreich. Bitte beachten Sie dazu die Beispiele im Wiki.<br/>
  

* **Payload nur bei Änderung an den KNX-BUS senden (RBE-Filter)**

  > The RBE (Report by Exception) filter, only passes on data if the payload has changed. The node writes to KNX bus only if the received msg.payload differs from the current value. For example, if the kitchen light is on (true) and you send again a msg.payload=true to the node, the value will not be written again to the bus. This is useful to avoid loops.


### EINGANG (Telegramm vom KNX-Bus lesen)

* **Bei Verbindung/Wiederverbindung der Wert lesen**
  > On connection/reconnection, the node will send a 'read' request to the group address specified on the <b>Group Address</b> or, if <i>Universal mode (listen to all Group Addresses) (using ETS file)</i> is selected, on all group addresses specified on the ETS csv file.
  > KNX-Ultimate speichert alle Werte der Gruppenadressen in einer Datei und wird beim Verbindung / Wiederverbindung / Neustarten von Node-Red allen Knoten wieder zur Verfügung gestellt. Sie können wählen, ob der Knotenwert vom BUS oder aus der Datei oder aus der Datei und, falls die Datei nicht vorhanden ist, vom BUS angefordert werden soll. Wenn Sie auch "Auf die Antwort einer Gruppenadresse reagieren" ausgewählt haben, wird der Wert auch im Flow gesendet.

* **Nur bei Änderungen vom KNX-Bus reagieren (RBE filter)**

  > The RBE (Report by Exception) filter, only passes on data on the flow if the KNX Telegram coming from BUS has changed. The node starts a flow only if the received KNX Telegram differs from the current Payload. This is useful to avoid loops.

* **Auf das Schreiben einer Gruppenadresse reagieren**

  > When checked, received writeRequests will be notified

* **Auf die Antwort einer Gruppenadresse reagieren**

  > When checked, received responses will be notified

* **Auf das Lesen von Gruppenadressen reagieren**

  > When checked, received read requests will be notified, this can be used to create your own response with a <i>Output Type</i> set to 'Response'. Messages for received **read** requests have a * <code>msg.payload</code> and
  > * <code>msg.knx.rawValue</code> with value * <code>null</code>.

* **Node Werte automatisch als Antwort auf den KNX-Bus senden**
  > Only enabled if "Universalmodus (alle Gruppenadressen lesen)" is not selected, it works in conjunction with **Auf das Lesen von Gruppenadressen reagieren** . When checked, whenever the node receives a read request from bus, it sends a response to the KNX Bus with the stored payload value. If the value is unknown/not initialized, it sends a default value you've selected in the text box.

---

## Benutzerdefinierte Formatierung der KNX-Nachricht

This section allow you to manipulate the value coming from KNX BUS and to output a formatted payload to the flow.</p>
### NUMERISCHE WERTE (Operationen werden in der richtigen Reihenfolge ausgeführt)

* **Multiplizieren**

    > Multiply or divide the value.

* **Dezimalstellen**

    > Select how many decimals to keep. The value will then be rounded.

* **Negativ**

    > It can be sometime necessary to manipulate the negative values, if these doesn't make sense. For example, if you have a washing machine that is off, and a power meter attached to it, sometime the watt-meter shows a negative value, for example -0,4 Watt. With this option, you can send 0 everytime the value is negative.

<br/>
<br/>

## SIEHE AUCH
* [Gateway CONFIG](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-1.-Gateway-configuration)
* [Message from Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-3.-Messages-from-the-node)
* [Message to the Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-4.-Messages-to-the-node)
* [Node Protections](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Protections)
* *BEISPIEL*
  * [Beispiele](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-SamplesHome)

<br/>
<br/>
<p>
    <table style="font-size:12px">
        <tr>
        <th colspan="2" style="font-size:14px">Node status colors explanation</th>
        </tr>
        <tr>
        <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greendot.png"></img></td>
        <td>React to event GroupValue write</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greenring.png"></img></td>
            <td>Circular reference protection. <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki" target="_blank">See this page.</a></td>
        </tr>
        <tr>
        <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/bluedot.png"></img></td>
        <td>React to event GroupValue response.</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/bluering.png"></img></td>
            <td>Auto send node value as response to the BUS. <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Virtual-Device" target="_blank">See Virtual Device.</a></td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greudot.png"></img></td>
            <td>React to event GroupValue read.</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greyring.png"></img></td>
            <td>RBE filter: no telegrams has been sent.</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/reddot.png"></img></td>
            <td>Error or disconnected.</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/redring.png"></img></td>
            <td>Node DISABLED due to a circulare reference. <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki" target="_blank">See this page.</a></td>
        </tr>
    </table>
</p>
