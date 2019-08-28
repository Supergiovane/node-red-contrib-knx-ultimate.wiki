# Welcome to the node-red-contrib-knx-ultimate wiki!

This node uses the knx.js library to perform oparation to and to read telegram from the KNX bus.
For this to happen, a KNX ETH Router is mandatory and if you're here, you probably already have one and you probably already have tried other knx nodes from npm.
I hope you enjoy this one, because i've put big effort to do what i really needed, a copy/paste friendly node, with many functiona and the possibility to use the ETS csv exportet Group Addresses.
On the navigation bar, you can select the wiki page of your interest.

* Join <a href="https://www.youtube.com/channel/UCA9RsLps1IthT7fDSeUbRZw">my Youtube channel.</a> 

### WORKING WITH THE ETS CSV FILE
Instead of create a knx-ultimate node for each Group Address to control, you can import your ETS csv group addresses file. 
Thanks to that, the knx-ultimate node where you selected **Listen to all Group Addresses**, becomes an universal input/output node, aware of all Datapoints, Group Addresses and Device's name (ex: Living Room Lamp). Just send the payload to the knx-ultimate node, and it'll encode it with the right datapoint and send it to the bus. Likewise, when the knx-ultimate node receives a telegram from the bus, it outputs a right decoded payload using the datapoint specified in the ETS file.
> You can work with a mix of knx-ultimate nodes, some with **Listen to all Group Addresses** checked and some not. You are absolutely free! See this youtube video,

<a href="https://youtu.be/I32_qG7yhFc"><img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/yt.png' width='60%'></a>

Have a good navigation!