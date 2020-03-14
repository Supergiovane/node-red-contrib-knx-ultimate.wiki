![Logo](https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/logo-big.png)

[Vai all' italiano](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it)
[Auf Deutsch bitte schauen](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de)


This node uses the knx.js library to perform oparation to and to read telegram from the KNX bus.
For this to happen, a KNX ETH Router is mandatory and if you're here, you probably already have one and you probably already have tried other knx nodes from npm.
I hope you enjoy this one, because i've put big effort to do what i really needed, a copy/paste friendly node, with many functions and the possibility to use the ETS csv exported Group Addresses.
On the navigation bar, you can select the wiki page of your interest.

## Highlights

<details><summary>Stand alone or with ETS exported file in either CSV or ESF format (ETS Inside friendly)</summary>

You can set you own group address, datapoint and device name, or you can import the ETS Group Address list and have datapoint and device name auto populated while typing in the group address.

</details>
<details><summary>Filling helpers</summary>

If you import your ETS CSV file, just begin typing the group address or the device name in the Group Address textbox and a list of possible matches will appear. Just select an item in the list it and have datapoint and device name auto populated. You can then accept the auto populated fields or change it.

</details>
<details><summary>Automatic encoding/deconding of KNX datagrams</summary>

Just pass a normal payload to the node (true, false, a string or any nymber) and just receive a normal payload (true, false, a string or any nymber) to use in your flow.

</details>
<details><summary>Double Personality</summary>

The node can act as a single device (for example having Group Address 0/0/1), or can be used as universal node, catching all messages coming from KNX Bus (in this case the node will output a comprehensive msg to the flow, containing group address, device name, automatic decoded payload and other useful infos). The node can act as universal KNX sender as well (you can pass a message to the node, containing the destination group address, the datapont type and the payload).

</details>
<details><summary>Emulate real KNX device</summary>

You can use the node to emulate a phisically non existent KNX device. The node will behave exactly as a normal KNX Device and will also respond to read requests coming from the KNX bus, by sending the current payload value to the KNX bus.

</details>
<details><summary>Customizable status display</summary>

You can select what to see in the status (the row below the node). For example, you can select to see the current payload value and the last time changed, or the device name as well.

</details>
<details><summary>Self protection</summary>

The Node protects you, from youself. [Node Protections](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)

</details>
<details><summary>Built in RBE input/output filter</summary>

You can select to activate or deactivate it. If active, the node reacts only if payload from KNX Bus or from input msg is changed.

</details>
<details><summary>Automatic KNX interface type</summary>

Full support for IP Interfaces as well for IP Routers. It's recommended the use of IP Routers because of simple setup and stability in a large environment.

</details>
<details><summary>Old interfaces friendly</summary>

The "Suppress ACK" option, helps compatibility with old IP Interfaces, like the Siemens SWG1 148-1AB22 IP Interface firmware etc...

</details>
<details><summary>Granular options</summary>

The node is very simple to use "out of the box", but you can plasmate it to achieve any goal you want.

</details>
<details><summary>WATCHDOG Node for KNX backup connection and notification</summary>

You can check the healty of your KNX Bus connection and switch over to anoter KNX/IP Router if the primary fails.

</details>
<details><summary>WATCHDOG Node to change the KNX gateway configuration on the fly</summary>

Programmatically change the IP, Port etc... of the KNX/IP Interface or router, via msg.

</details>
<details><summary>ACTIVE DEVELOPED</summary>

I personally use my node at home, so i put a lot of effort to develop it and i respond to your "github issues" very quickly

</details>



<br/>

### WORKING WITH THE ETS CSV FILE
Instead of create a knx-ultimate node for each Group Address to control, you can import your ETS csv group addresses file. 
Thanks to that, the knx-ultimate node where you selected **Listen to all Group Addresses**, becomes an universal input/output node, aware of all Datapoints, Group Addresses and Device's name (ex: Living Room Lamp). Just send the payload to the knx-ultimate node, and it'll encode it with the right datapoint and send it to the bus. Likewise, when the knx-ultimate node receives a telegram from the bus, it outputs a right decoded payload using the datapoint specified in the ETS file.
> You can work with a mix of knx-ultimate nodes, some with **Listen to all Group Addresses** checked and some not. You are absolutely free! See this youtube video,

<a href="https://youtu.be/I32_qG7yhFc"><img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/yt.png' width='60%'></a>

