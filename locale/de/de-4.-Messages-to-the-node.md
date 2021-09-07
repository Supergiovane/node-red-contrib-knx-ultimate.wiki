# FLOW MESSAGE

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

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
<pre>
// Example of a function that sends a message to the KNX-Ultimate
msg.payload = true; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;
</pre>

**ABSOLUTE DIM A LAMP** <br/>
<pre>
// Example of a function that sends a message to the KNX-Ultimate
msg.payload = 30; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;
</pre>

**SEND TEXT TO A DISPLAY** <br/>
<pre>
// Example of a function that sends a message to the KNX-Ultimate
msg.payload = "Output Tem. 35°C"; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;
</pre>

**READ THE STATUS OF THE WASHING MACHINE** <br/>
<pre>
// Example of a function that sends a read status message to the KNX-Ultimate
// Issues a read request to the KNX bus. You'll expect a 'response' from the bus. You need to select the **React to event GroupValue response** option.
// The node will react to the KNX Response telegram coming from the BUS.
msg.readstatus = true; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;
</pre>

**UPDATE THE NODE VALUE WITHOUT SENDING IT TO THE BUS** <br/>
<pre>
msg.event = "Update_NoWrite";
msg.payload = true;
return msg;
</pre>

**SEND RAW VALUE TO THE BUS** <br/>

To send a RAW buffer value to the KNX bus, use the ***writeraw*** and ***bitlenght*** properties of the msg input.<br/>
In this case, the *Datapoint* you set in the property window will be ignored.<br/>
Slap a function node in front of knx-ultimate and paste his code:
<pre>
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
</pre>

## CONTROLLING KNX DEVICES WITH THE NODE SET TO "Universal mode (listen to all Group Addresses)"
Here you have 2 options: import ETS cvs file or not. <br/>
Importing your ETS file is the <b>aboslute suggested method</b>. If you import your ETS file, you only need to set the payload to be transmitted. The node will do the datapoint encoding automatically.<br/>
If you do not import the ETS csv, you need to pass the datapoint type to the node as well.<br/>

**TURN OFF A LAMP <u>WITH</u> ETS FILE IMPORTED** <br/>
<pre>
// Example of a function that sends a message to the KNX-Ultimate
msg.destination = "0/0/1"; // Set the destination 
msg.payload = false; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;
</pre>

**TURN OFF A LAMP <u>WITHOUT</u> ETS FILE IMPORTED** <br/>
<pre>
// Example of a function that sends a message to the KNX-Ultimate
msg.destination = "0/0/1"; // Set the destination 
msg.dpt = "1.001"; 
msg.payload = false; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;
</pre>

**READ THE STATUS OF ALL KNX DEVICES <u>WITH</u> ETS FILE IMPORTED** <br/>
You cannot issue a read request to all groups if you doesn't import your ETS file, because the node cannot know to wich devices to send the read request.
<pre>
// Example of a function that sends a read status message to the KNX-Ultimate
// Issues a read request to the KNX bus. You'll expect a 'response' from the bus. You need to select the **React to event GroupValue response** option.
// The node will react to the KNX Response telegram coming from the BUS.
msg.readstatus = true; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;
</pre>


