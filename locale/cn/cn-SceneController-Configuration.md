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

你需要在场景节点中添加你想控制的设备；这是一个列表，每一行代表一个设备。<br/>
***当总线上有数据变化时，场景节点会自动更新节点内对应设备数据的值.***

- **添加按钮**

  > 在列表中添加一个设备

- **设备字段**

  > 第一个字段是组地址，第二个是数据类型，第三个是场景中此设备的默认值（这可以被 *scene save* 函数覆盖）。 下面是设备名称。<br/>如果想要实现延时功能，请在第一个字段中输入**wait**，在最后一个字段中输入数字，表示延时的时间（以毫秒为单位），例如 **2000** <br/>
  > The **wait** command accept also values indicating seconds, minutes or hours.<br/>
  > To set a value in seconds, add **s** after the numeric value, for example (**12s**)<br/>
  > To set a value in minutes, add **m** after the numeric value, for example (**5m**)<br/>
  > To set a value in hours, add **h** after the numeric value, for example (**1h**)<br/>

- **删除按钮**

  > 从列表中删除设备

<br/>
<br/>

---

## 来自场景节点的消息


```javascript

msg = {
    topic: "Scene Controller" <i>(Contains the node's topic, for example "MyTopic").</i>
    recallscene: <i>(<b>true</b> if a scene has been recalled, otherwise <b>false</b>).</i> 
    savescene: <i>(<b>true</b> if a scene has been saved, otherwise <b>false</b>).</i> 
    savevalue: <i>(<b>true</b> if a group address value belonging to an actuator in the scene, has been manually saved by a msg input, otherwise <b>false</b>).</i> 
    disabled: <i>(<b>true</b> if the scene controller has been disabled via input message msg.disabled = true, otherwise <b>false</b>).</i> 
}

```
<br/>

---

# 发送消息到场景节点


场景节点主要对 KNX 电报做出反应，并依靠它来调用和保存场景。<br/>
也可以通过向节点发送消息来调用和保存场景。 可以禁用场景节点以禁止来自 KNX 总线的命令。

**调用场景** <br/>

```javascript

msg.recallscene = true; 
return msg;

```

**保存场景** <br/>

```javascript

msg.savescene = true; 
return msg;

```

**保存群组地址的当前值** <br/>
***场景节点已经保存了属于场景的所有执行器的更新值。***
有时，能够将不同于场景中输入的组地址的当前值保存为场景执行器的实际值是有用的。例如，百叶窗模块通常具有控制组地址和状态组地址。
节点通过获取控制组地址值来保存场景，该值可能与真实状态值不一致。
但是，您可以通过从状态组地址来手动更新控制组地址值来解决此问题。
想一想：如果你有一个百叶窗模块，有一个用于移动的组地址，一个用于步进的组地址，一个用于绝对高度的组地址等......唯一知道百叶窗确切位置的组地址是**绝对高度值状态**的组地址。 <br/>
使用此状态组地址，您可以更新属于场景的百叶窗模块的控制组地址。 请参阅 wiki 中的示例。


```javascript

// 保存属于场景的百叶窗执行器状态的函数示例。
msg.savevalue = true; 
msg.topic = "0/1/1";
msg.payload = 70;
return msg;

```

**禁用场景节点** <br/>
您可以禁用场景节点（它禁用从 KNX BUS 自动接收电报，但节点仍然接受来自流的输入 msg）。 有时会建议禁用场景的调用和保存，例如，当晚上并且您从 KNX 按钮调用可升高或降低百叶窗的“电视场景”时，将不会调用或保存该场景。

```javascript

// 禁用场景节点的示例。 来自 KNX 总线的命令将被禁用。 节点仍然接受来自流的输入 msg！
msg.disabled = true; // Otherwise "msg.disabled = false" to re-enable the node.
return msg;

```

## 查看更多
* *案例*
  * [场景节点参考案例](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Sample-Scene-Node)