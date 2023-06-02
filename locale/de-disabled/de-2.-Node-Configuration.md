<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->

## KNX-ULTIMATE DEVICE NODE SETTINGS
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

* **Gateway**

  > Selected KNX gateway.

* **Gruppenadresse**

  > Group Address. Example 0/0/1, KNX Group address to read/write to. With the node set as *Universalmodus* (see below), it can be overridden by passing an input msg with <code>msg.destination</code>

* **Datenpunkt**

  > KNX datapoint type (DPT). With the node set as *Universalmodus* (see below), it can be overridden by <code>msg.dpt</code></dd>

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

  > <code>No</code> the input message will not be passed to the.<br/>
  > <code>Yes</code> the input message will be merged with the output message.<br/>
  > <code>Yes, but put the input msg into msg.inputmessage property of the output message</code> the input message will be merged with the output message, but into a separate msg.inputmessage property. This is useful if the input message has property names in conflict with the knx-ultimte output message properties.

### AUSGANG (sendet ein Telegramm an den KNX-Bus)

* **Ausgabetyp**

  > <code>Schreiben</code><br/> the node will send the payload to the KNX bus as a 'write' message (standard). <br/>
  > <code>Antworten</code><br/> the node will send the payload to the KNX bus as a 'response' message (in case you wish to create your own 'response', in response to a read request).<br/>
  > <code>Lesen</code><br/> Der Knot sendet eine Leseanforderung an den KNX-Bus (Sie erwarten dann ein Telegramm vom Typ "Antwort" vom abgefragten Gerät). Sie können alles als Payload übergeben. Es spielt keine Rolle, wir kümmern uns nicht um Payload.<br/>
  > <code>Keine Zusendung. Nur Update (aktualisiert den Wert ohne ein Telegram auf den KNX Bus zu senden)</code><br/> es wird nichts an den KNX BUS gesendet. Nur den Payload aller Knoten, die zur gleichen Gruppenadresse gehören, werden aktualisiert. Dies ist bei virtuellen Geräten hilfreich. Bitte beachten Sie dazu die Beispiele im Wiki.<br/>
  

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

  > When checked, received read requests will be notified, this can be used to create your own response with a <i>Output Type</i> set to 'Response'. Messages for received **read** requests have a <code>msg.payload</code>and
  > <code>msg.knx.rawValue</code>with value <code>null</code>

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

---

# MESSAGE OUTPUT FROM THE NODE SET AS DEVICE (Default)

Supposing you provided a Group Address and a Datapoint to the node, either manually or with auto populating fields by selecting your device from the device's list after you've importet the ETS file.<br/>

```javascript

msg = {
    topic: "0/1/2" // (Contains the node's topic, for example "MyTopic". If the node's topic is not set, contains the Group Address, for example "0/1/2")
    payload: false 
    previouspayload: true // (Previous node payload value.)
    payloadmeasureunit: "%" // (payload's measure unit)
    payloadsubtypevalue: "Start" // (Subtype's decoded value, for exampe, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm)
    devicename: "Dinning table lamp" // (Contains the node's name)
    knx: 
        event: "GroupValue_Write" // (or "GroupValue_Response", or "GroupValue_Read")
        dpt: "1.001"
        dptdesc: "Humidity" // (payload's measure unit description)
        source: "15.15.22"
        destination: "0/1/2" // (Contains the Group Address of the incoming telegram)
        rawValue: buffer[1]raw // (or null, if "GroupValue_Read")
            0: 0x0 // (This is the RAW undecoded value)
    }} ,
    emulate : true // Befindet sich das Gateway im Simulationsmodus (siehe Gateway-Dokumentation), ist diese Property ansonsten nicht vorhanden.

```
<br/>

## MESSAGE OUTPUT FROM THE NODE SET AS "Universal mode (listen to all Group Addresses)"
Here you have 2 options: import ETS cvs file or not. <br/>
Importing your ETS file is the <b>aboslute suggested method</b>. If you import your ETS file, the node will do the datapoint decoding automatically and gives you the device name as well.<br/>
If you do not import the ETS, the node will output the RAW telegram and it tries to decode it as well.<br/>


```javascript

msg = {
    topic: "0/1/2" // (Contains the Group Address of the incoming telegram)
    payload: false // (Automatically decoded telegram. If you've <b>not imported the ETS file</b>, the node will try to decode the telegram <b>but you can obtain an erroneus value</b>)
    payloadmeasureunit: "%" // (payload's measure unit)
    payloadsubtypevalue: "Start" // (Subtype's decoded value, for exampe, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm.)
    devicename: "(First Floor->Dinning Room) Dinning table lamp" // (the node will output the complete path of your house, including the device name, or the node's name in case you've <b>not imported the ETS file</b> )) 
    knx: 
        event: "GroupValue_Write" // (or "GroupValue_Response", or "GroupValue_Read")
        dpt: "1.001" // (If you've <b>not imported the ETS file</b>, this represents the datapoint used to try to decode the telegram)
        dptdesc: "Humidity" // (payload's measure unit description)
        source: "15.15.22"
        destination: "0/1/2" // (Contains the Group Address of the incoming telegram, same as topic)
        rawValue: buffer[1]raw // (or null, if "GroupValue_Read")
            0: 0x0 // (This is the RAW undecoded value)
    }},
    emulate : true // Befindet sich das Gateway im Simulationsmodus (siehe Gateway-Dokumentation), ist diese Property ansonsten nicht vorhanden.

```
<br/>

## OUTPUT MESSAGE IN VIRTUAL DEVICE 

Here you'll find a sample of [Virtual Device](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Virtual-Device)


```javascript

 {
   topic: '5/0/1',
   payload: true,
   devicename: 'Light Status',
   event: 'Update_NoWrite',
   eventdesc: "The value has been updated from another node and hasn't been received from KNX BUS",
   previouspayload: true
 }
 
```

---

# INPUT FLOW MESSAGE

## CONTROLLING KNX DEVICES
The node accepts msg from the flow to be sent out to KNX bus and send out msg to the flow as soon KNX message arrive from the bus.<br/>
Supposing you provided a Group Address and a Datapoint to the node, either manually or with auto populating fields by selecting your device from the device's list after you've importet the ETS file.<br/>
You can also override one or more parameters set in the KNX-Ultimate config window.<br/>
All properties below are optional, except for the payload.<br/>

**msg.destination**<br/>
For example, "0/0/1". Set the 3-level Group Address you wanna update.

**msg.payload**<br/>
For example, true/false/21/"Hello". Set the payload you want to send to the KNX BUS.

**msg.event**<br/>
"GroupValue_Write": writes the telegram to the KNX BUS.<br/>
"GroupValue_Response": sends a response telegram to the KNX BUS.<br/>
"Update_NoWrite": sends nothings to the KNX BUS, just updates the internal value of the KNX-Ultimate node. This is useful if you wanna only store the value into the node and read it later with a read request.<br/>
CAUTION: in case of *msg.event = "Update_NoWrite"* all nodes with the same group address will emit to the flow a msg like this:

```javascript

{
  topic: '5/0/1',
  payload: true,
  devicename: 'Light Status',
  event: 'Update_NoWrite',
  eventdesc: "The value has been updated from another node and hasn't been received from KNX BUS",
  previouspayload: true
}

```
If you wish to issua a "read" command, please use "readstatus" instead (see below).<br/>

**msg.readstatus = true**<br/>
Issue a "Read" command to the BUS.

**msg.dpt**<br/>
For example "1.001". Sets the <b>Datapoint</b>. (You can write it in these formats: 9 , "9" , "9.001" or "DPT9.001")

**msg.writeraw**<br/>
**msg.bitlenght**<br/>
Writes RAW data to the KNX BUS. Please see below an example.<br/>

**msg.resetRBE**<br/> pass msg.resetRBE = true to a device node, to reset both input and output RBE filter on that particular node.<br/>

<br/>

## PROGRAMMATICALLY CHANGE THE NODE CONFIGURATION VIA MSG

It's possible to programmatically change the KNX-Ultimate node configuration, by sending msg.setConfig object to the node.<br/>
[Please see here the sample page.](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample-setConfig)

<br/>
<br/>
<br/>

# QUICK HOW TO

You can more samples [here](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-SamplesHome)

**TURN ON A LAMP** <br/>

```javascript

// Example of a function that sends a message to the KNX-Ultimate
msg.payload = true; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;

```

**ABSOLUTE DIM A LAMP** <br/>

```javascript

// Example of a function that sends a message to the KNX-Ultimate
msg.payload = 30; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;

```

**SEND TEXT TO A DISPLAY** <br/>

```javascript

// Example of a function that sends a message to the KNX-Ultimate
msg.payload = "Output Tem. 35°C"; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;

```

**READ THE STATUS OF THE WASHING MACHINE** <br/>

```javascript

// Example of a function that sends a read status message to the KNX-Ultimate
// Issues a read request to the KNX bus. You'll expect a 'response' from the bus. You need to select the **React to event GroupValue response** option.
// The node will react to the KNX Response telegram coming from the BUS.
msg.readstatus = true; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;

```

**UPDATE THE NODE VALUE WITHOUT SENDING IT TO THE BUS** <br/>

```javascript

msg.event = "Update_NoWrite";
msg.payload = true;
return msg;

```

**SEND RAW VALUE TO THE BUS** <br/>

To send a RAW buffer value to the KNX bus, use the ***writeraw*** and ***bitlenght*** properties of the msg input.<br/>
In this case, the *Datapoint* you set in the property window will be ignored.<br/>
Slap a function node in front of knx-ultimate and paste his code:

```javascript

//  If you encode the values by yourself, you can write raw buffers with writeraw.
// The bitlenght is necessary for datapoint types where the bitlenght does not equal the buffers bytelenght * 8. This is the case for dpt 1 (bitlength 1), 2 (bitlenght 2) and 3 (bitlenght 4).
// Write raw buffer to a groupaddress with dpt 1 (e.g light on = value true = Buffer<01>) with a bitlength of 1
msg.writeraw = Buffer.from('01', 'hex'); // Put '00' instead of '01' to switch off the light.
msg.bitlenght = 1;
return msg;

// Temperature sample (uncomment below and comment above)
// Write raw buffer to a groupaddress with dpt 9 (e.g temperature 18.4 °C = Buffer<0730>) without bitlength
// msg.writeraw = Buffer.from('0730', 'hex');
// msg.bitlenght = 1;
// return msg;

```

## CONTROLLING KNX DEVICES WITH THE NODE SET TO "Universal mode (listen to all Group Addresses)"
Here you have 2 options: import ETS cvs file or not. <br/>
Importing your ETS file is the <b>aboslute suggested method</b>. If you import your ETS file, you only need to set the payload to be transmitted. The node will do the datapoint encoding automatically.<br/>
If you do not import the ETS csv, you need to pass the datapoint type to the node as well.<br/>

**TURN OFF A LAMP <u>WITH</u> ETS FILE IMPORTED** <br/>

```javascript

// Example of a function that sends a message to the KNX-Ultimate
msg.event = "GroupValue_Write";
msg.destination = "0/0/1"; // Set the destination 
msg.payload = false; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;

```

**TURN OFF A LAMP <u>WITHOUT</u> ETS FILE IMPORTED** <br/>

```javascript

// Example of a function that sends a message to the KNX-Ultimate
msg.event = "GroupValue_Write";
msg.destination = "0/0/1"; // Set the destination 
msg.dpt = "1.001"; 
msg.payload = false; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;

```

**READ THE STATUS OF ALL KNX DEVICES <u>WITH</u> ETS FILE IMPORTED** <br/>
You cannot issue a read request to all groups if you doesn't import your ETS file, because the node cannot know to wich devices to send the read request.

```javascript

// Example of a function that sends a read status message to the KNX-Ultimate
// Issues a read request to the KNX bus. You'll expect a 'response' from the bus. You need to select the **React to event GroupValue response** option.
// The node will react to the KNX Response telegram coming from the BUS.
msg.readstatus = true; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;

```

## SIEHE AUCH
* [Gateway Config](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-1.-Gateway-configuration)
* [CIRCULAR REFERENCE PROTECTION und FLOOD PROTECTION](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Protections)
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
            <td>Circular reference protection. <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Protections" target="_blank">Shau hier.</a></td>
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
            <td>Node DISABLED due to a circulare reference. <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Protections" target="_blank">Shau hier.</a></td>
        </tr>
    </table>
</p>
