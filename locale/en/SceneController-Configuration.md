<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## SCENE CONTROLLER NODE SETTINGS
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **Gateway**

  > Selected KNX gateway.

- **Scene Recall**, **Datapoint** and **Trigger Value**

  > Group Address for scene recall. Example 0/0/1. The scene controller will react to telegrams coming from this group address, to recall the scene. The datapoint is the datapoint type (DPT) of the *scene recall* group address. The Trigger Value is the value that must be reveived, to trigger the scene recall. **Remember**: to trigger a scene or save a scene via a DIM command, put in the scene recall or scene save **trigger value**, the correct object for dimming ({decr_incr:1,data:5} for dim increase, {decr_incr:0,data:5} for dim decrease)


- **Scene Save**, **Datapoint** and **Trigger Value**

  > Group Address for saving a scene. Example 0/0/2. The scene controller will react to telegrams coming from this group address, by saving all the current values of all devices in the scene, that can be recalled later. Every time you press, or long press a real knx pushbutton in your building, the scene controller will read the values of all devices in the scene and save it in a non volatile storage. The datapoint is the datapoint type (DPT) of the *scene save* group address. The Trigger Value is the value that must be reveived, to trigger the scene saving. **Remember**: to trigger a scene or save a scene via a DIM command, put in the scene recall or scene save **trigger value**, the correct object for dimming ({decr_incr:1,data:5} for dim increase, {decr_incr:0,data:5} for dim decrease)


- **Node name**

  > Node name, in the format "Recall: device name used to recall the scene / Save: device name for saving the scene". But you can set whatever name you want.

- **Topic**
  > Node's topic.

## SCENE CONFIGURATION

You need to add devices to the scene, like a standard real scene controller knx device. This is a list, each row represents a device.<br/>
***The scene node automatically saves the updated values of all actuators belonging to the scene, whenever it receives a new value from the BUS.***

- **ADD button**

  > Add a row to the list.

- **Row's field**

  > First field is the group address, second is the datapoint, third is the default value for this device in the scene (this can be overridden by the *scene save* function). Below, is the device name.<br/> To insert a *pause*, type **wait** in the first field and a number in the last field, that represents the time (in milliseconds) of the pause, for example **2000** <br/>

- **Remove button**

  > Remove a device from the list.

<br/>
<br/>

## SEE ALSO
* [Message from Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-MSG-from-the-node)
* [Message to the Node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-MSG-to-the-node)
* *SAMPLES*
  * [Sample Scene Controller](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Sample-Scene-Node)