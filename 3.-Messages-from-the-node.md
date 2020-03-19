## MESSAGE OUTPUT FROM THE NODE SET AS DEVICE (Default)

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-3.-Messages-from-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>

Supposing you provided a Group Address and a Datapoint to the node, either manually or with auto populating fields by selecting your device from the device's list after you've importet the ETS file.<br/>
<pre>
msg = {
    topic: "0/1/2" <i>(Contains the node's topic, for example "MyTopic". If the node's topic is not set, contains the Group Address, for example "0/1/2")</i>
    payload: false 
    previouspayload: true <i>(Previous node payload value.)</i>
    payloadmeasureunit: "%" <i>(payload's measure unit)</i>
    payloadsubtypevalue: "Start" <i>(Subtype's decoded value, for exampe, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm)</i>
    devicename: "Dinning table lamp" <i>(Contains the node's name)</i>
    knx: 
        event: "GroupValue_Write" <i>(or "GroupValue_Response", or "GroupValue_Read")</i>
        dpt: "1.001"
        dptdesc: "Humidity" <i>(payload's measure unit description)</i>
        source: "15.15.22"
        destination: "0/1/2" <i>(Contains the Group Address of the incoming telegram)</i>
        rawValue: buffer[1]raw <i>(or null, if "GroupValue_Read")</i>
            0: 0x0 <i>(This is the RAW undecoded value)</i>
    }} </pre>
<br/>

## MESSAGE OUTPUT FROM THE NODE SET AS "Universal mode (listen to all Group Addresses)"
Here you have 2 options: import ETS cvs file or not. <br/>
Importing your ETS file is the <b>aboslute suggested method</b>. If you import your ETS file, the node will do the datapoint decoding automatically and gives you the device name as well.<br/>
If you do not import the ETS, the node will output the RAW telegram and it tries to decode it as well.<br/>

<pre>
msg = {
    topic: "0/1/2" <i>(Contains the Group Address of the incoming telegram)</i>
    payload: false <i>(Automatically decoded telegram. If you've <b>not imported the ETS file</b>, the node will try to decode the telegram <b>but you can obtain an erroneus value</b>)</i>
    payloadmeasureunit: "%" <i>(payload's measure unit)</i>
    payloadsubtypevalue: "Start" <i>(Subtype's decoded value, for exampe, On/Off, Ramp/NoRamp, Start/Stop, Alarm/NoAlarm.)</i>
    devicename: "(First Floor->Dinning Room) Dinning table lamp" <i>(the node will output the complete path of your house, including the device name, or the node's name in case you've <b>not imported the ETS file</b> ))</i> 
    knx: 
        event: "GroupValue_Write" <i>(or "GroupValue_Response", or "GroupValue_Read")</i>
        dpt: "1.001" <i>(If you've <b>not imported the ETS file</b>, this represents the datapoint used to try to decode the telegram)</i>
        dptdesc: "Humidity" <i>(payload's measure unit description)</i>
        source: "15.15.22"
        destination: "0/1/2" <i>(Contains the Group Address of the incoming telegram, same as topic)</i>
        rawValue: buffer[1]raw <i>(or null, if "GroupValue_Read")</i>
            0: 0x0 <i>(This is the RAW undecoded value)</i>
    }} </pre>
<br/>