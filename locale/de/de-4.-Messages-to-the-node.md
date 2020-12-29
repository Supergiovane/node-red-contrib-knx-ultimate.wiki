# FLOW MESSAGE

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-4.-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>

## CONTROLLING KNX DEVICES
The node accepts msg from the flow to be sent out to KNX bus and send out msg to the flow as soon KNX message arrive from the bus.<br/>
Supposing you provided a Group Address and a Datapoint to the node, either manually or with auto populating fields by selecting your device from the device's list after you've importet the ETS file.<br/>

**TURN OFF A LAMP** <br/>
<pre>
// Example of a function that sends a message to the KNX-Ultimate
msg.payload = false; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;
</pre>

**TURN ON A LAMP** <br/>
<pre>
// Example of a function that sends a message to the KNX-Ultimate
msg.payload = true; // issues a write or response (based on the options <b>Output Type</b> above) to the KNX bus
return msg;
</pre>

**DIM A LAMP** <br/>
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

***

## OPTIONAL OVERRIDES<br/>

All properties below are optional, except for the payload.

<pre>
// Example of a function that sends a message to the KNX-Ultimate
msg.destination = "0/0/1"; // Set the destination 
msg.payload = false; // The value to be sent
msg.event = "GroupValue_Write"; // "GroupValue_Write" or "GroupValue_Response". If you wish to issua a "read" command, please use "readstatus" instead (see above).
msg.dpt = "1.001"; // for example "1.001", overrides the <b>Datapoint</b> option. (Datapoints can be sent as 9 , "9" , "9.001" or "DPT9.001")
return msg;
</pre>
<br/>

