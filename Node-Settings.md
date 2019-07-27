Node's settings is divided in 3 parts: common settings, input settings (Node used as input device) and output settings (Node used as output device).

<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="50%"><br/>

### COMMON SETTINGS
Establish the common settings for the node, like the group address, the gateway etc..

* **Gateway**
> Selected KNX gateway.

* **Group Address (topic)**
> Example 0/0/1, KNX Group address to read/write to. It's not mandatory if you import the ETS csv file and select  <i>Listen to all Group Addresses (using ETS file)</i>. Please note that the Group Address will then transmitted to the flow as <code>msg.topic</code>. It can be overridden by <code>msg.knx.destination</code>

h3>OUTPUT (sends datagram to the KNX bus)</h3>
<dl class="message-properties">
<dt>Output Type</dt>
<dd>Write: the node will send the payload to the KNX bus as a 'write' message (standard).<br />
    Response: the node will send the payload to the KNX bus as a 'response' message (in case you wish to create your own 'response', in response to a read request).</dd>

<dt>Send a GroupValue read once on connection/reconnect</dt>
<dd>On connection/reconnection, the node will send a 'read' request to the group address specified on the <b>Group Address</b> or, if <i>Listen to all Group Addresses (using ETS file)</i> is selected, on all group addresses specified on the ETS csv file.</dd>
</dl>
***



* **Datapoint**
> KNX datapoint type (DPT). It's not mandatory if you import the ETS csv file and select <i>Listen to all Group > Addresses (using ETS file)</i>. It can be overridden by <code>msg.knx.dpt</code>.</dd>

* **Listen to all Group Addresses (using ETS file)**
> The node will react to all group addresses when used as INPUT, and will notify a message containing a payload correctly decoded using the datapoints specified in the ETS csv file. When used as OUTPUT, it automatically decodes the payload using the right datapoint specified in the ETS csv file.

* **Name**
> Node's name.