<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
# WatchDog

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-7.-WatchDog-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

**What does it do?**
1. Checks for the healty of KNX BUS communication/connection by sending a telegram at regular intervals, watching for a response and sends a msg to the flow if a connection to KNX Bus is broken. Two check levels, see below.
2. Programmatically changes the Configuration Node parameters, thus the connection to your KNX/IP Router/Interface (for example, if you have 2 KNX/IP Routers and you want to switch between the two for connection backup). <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank">See here how to do.</a>
3. Forces the gateway's connection/disconnection from/to the KNX BUS. <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank"> See here the sample. </a>

**Ethernet level and KNX Twisted Pair level checks**
The WatchDog has two check levels. The first, checks only the connection between knx-Ultimate and the KNX/IP Interface. The second one, checks the entire route, from knx-Ultimate Gateway node to ethernet, then to KNX TP media and vice versa; this implies the use of a physical device, responding to a read requests.<br/><br/>


The WatchDog node is a powerfull node for signalling errors and connection problems. <br/>
You can send an Email to the KNX installer responsible to your Building, or you can automatically switch to a backup KNX/IP Router/Interface in your installation, <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank">by using this method</a>.


## SETTINGS

* **Gateway**
> Selected KNX gateway.

* **Check level**
> ***Ethernet*** : *Chechks the connection between knx-ultimate Gateway in unicast mode and your KNX IP Interface.<br/>
It uses "ping" to check if the interface responds.<br/>
<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/WatchDogEthernetLevel.png" width="90%"><br/>

> ***Ethernet + KNX Twisted Pair, mit einem echten KNX-Gerät*** : Complete check. It works either with KNX/IP Routers and KNX/IP Interfaces (as well as knxd). By using a physical KNX device responding to a read request (for example a light actuator having a status group address set), it checks the connection between KNX-Ultimate and this physical KNX device, by issuing a read request and by awaiting a response telegram from this device. Any error on the ethernet trunk or on the KNX Twisted Pair trunk will be notified. To setup this check level, you need to reserve a Group Address and add it to a "Status" output of your KNX Actuator. For example, if you have a light actuator, it has for sure a "light status" output that can **respond** to a **read request**.<br/>
About this picture, in ETS, assign an Output of this Gira KNX Actuator to a Light **Status** (for example 12/0/0). Every time the Watchdog node asks for the status, the Gira KNX Actuator will respond. The WatchDog then know, that your KNX Twisted Pair connection is up and running.<br/>
<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/WatchDogEthernetKNXTPLevel.png" width="90%"><br/>

* **Gruppenadresse monitor**
> The node will send a telegram to this address and monitors the message flowing through the KNX BUS.

* **Name**
> Node's name.

* **Watchdog-Timer automatisch starten**
> The watchdog timer starts automatically on deploy or on node-red start.

## Erweiterte Optionen
***

* **Wiederholungsintervall (in Sekunden)**
> The node sends a telegram to the KNX bus at this time interva, in seconds. For example, <b>6</b> indicates that the telegram is sent every 6 seconds.

* **Anzahl der Wiederholungen, bevor ein Fehler ausgegeben wird**
> After the telegram has been sent for this amount of times, without any response from KNX Bus, the node throws an error on output pin 2.

<br/>
<br/>

## SIEHE AUCH
* [Message from Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-8.-WatchDog-Messages-from-the-node)
* [Message to the Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-9.-WathDog-Messages-to-the-node)
* *BEISPIEL*
    * [Sample WatchDog](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog)