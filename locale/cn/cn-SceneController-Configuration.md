<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## 场景节点配置说明
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-SceneController-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **网关**

  > 选择KNX网关

- **调用场景**, **数据类型** and **触发值**

> 用于场景调用的组地址。 示例 0/0/1。 场景控制器将对来自该组地址的电报做出反应，以调用场景。 数据类型是*场景调用*组地址的数据类型 (DPT)。 触发值是必须重新接收的值，以触发场景调用。 **记住**：通过 DIM 命令触发场景或保存场景，放入场景调用或场景保存 **触发值**，调光的正确对象 ({decr_incr:1,data:5}以5%增强亮度，{decr_incr:0,data:5} 以5%减少亮度）

- **保存场景**, **数据类型** and **触发值**

> 用于保存场景的组地址。 示例 0/0/2。 场景控制器将对来自该组地址的电报做出反应，通过保存场景中所有设备的所有当前值，以便以后调用。 每次按下或长按面板中按钮时，场景控制器都会读取场景中所有设备的值并将其保存在非易失性存储器中。 数据类型是*场景保存*组地址的数据类型（DPT）。 触发值是必须恢复的值，以触发场景保存。 **记住**：通过 DIM 命令触发场景或保存场景，放入场景调用或场景保存 **触发值**，调光的正确对象 ({decr_incr:1,data:5} 以5%增强亮度，{decr_incr:0,data:5} 以5%减少亮度）

- **节点名称**

  > 节点名称，格式为“调用：用于调用场景的设备名称/保存：用于保存场景的设备名称”。 但是您可以设置任何您想要的名称。

- **节点主题**
  > 节点的主题

## 场景的配置

You need to add devices to the scene, like a standard real scene controller knx device. This is a list, each row represents a device.<br/>
***The scene node automatically saves the updated values of all actuators belonging to the scene, whenever it receives a new value from the BUS.***

- **添加按钮**

  > 在列表中添加一个设备

- **设备字段**

  > 第一个字段是组地址，第二个是数据类型，第三个是场景中此设备的默认值（这可以被 *scene save* 函数覆盖）。 下面是设备名称。<br/>如果要插入*pause*，请在第一个字段中输入**wait**，在最后一个字段中输入一个数字，表示暂停的时间（以毫秒为单位），例如 **2000** <br/>

- **删除按钮**

  > 从列表中删除设备

<br/>
<br/>

## 查看更多
* [来自场景节点的消息](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-MSG-from-the-node)
* [发送消息到场景节点](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-MSG-to-the-node)
* *案例*
  * [场景节点参考案例](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Sample-Scene-Node)