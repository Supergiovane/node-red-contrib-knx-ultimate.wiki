<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
# Logger

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Logger-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

**What does it do?**

The Logger node records all telegrams and outputs it in an ETS bus monitor XML compatible file. <br/>
You can save the file on disk or send it to an FTP server, for example. The file can be then read by your ETS, for example for diagnostic or for a replay of the telegrams.
<br/> <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample" target="_blank">Examples are here.</a>


## SETTINGS

* **Gateway**
> Selected KNX gateway.

* **Topic**
> The topic of the node.

* **Name**
> Node's name.

## ETS compatible BUS Diagnostic File
***

* **Timer für automatischen Start**
> Starts the timer automatically on deploy or on node-red start.

* **Schreibe eine XML Datei jede (in Minuten)**
> The time, in minutes, which the Logger will output the ETS XML bus monitor compatible file.

* **Maximale Anzahl von Zeilen im XML (0 = keine Begrenzung)**
> This represents the maximum number of line, that the XML file can contain in the interval specified above. Put 0 not to limit the number of rows in the file.

<br/>
<br/>

## KNX Telegrammzähler
***

* **Timer für automatischen Start**
> Starts the timer automatically on deploy or on node-red start.

* **Zählintervall (in Sekunden)**
> How often emit a msg to the flow, containing the KNX telegrams count. In Seconds.



<br/>
<br/>

## SIEHE AUCH
* [Message from Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Messages-from-the-node)
* [Message to the Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Messages-to-the-node)
* *BEISPIEL*
    * [Sample Logger](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample)