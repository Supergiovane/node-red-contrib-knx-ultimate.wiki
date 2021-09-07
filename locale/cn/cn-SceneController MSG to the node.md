# 发送消息到场景节点
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

场景节点主要对 KNX 电报做出反应，并依靠它来调用和保存场景。<br/>
也可以通过向节点发送消息来调用和保存场景。 可以禁用场景节点以禁止来自 KNX 总线的命令。

**调用场景** <br/>
<pre>
msg.recallscene = true; 
return msg;
</pre>

**保存场景** <br/>
<pre>
msg.savescene = true; 
return msg;
</pre>

**保存群组地址的当前值** <br/>
***场景节点已经保存了属于场景的所有执行器的更新值。***
有时，能够将不同于场景中输入的组地址的当前值保存为场景执行器的实际值是有用的。例如，百叶窗模块通常具有控制组地址和状态组地址。
节点通过获取控制组地址值来保存场景，该值可能与真实状态值不一致。
但是，您可以通过从状态组地址来手动更新控制组地址值来解决此问题。
想一想：如果你有一个百叶窗模块，有一个用于移动的组地址，一个用于步进的组地址，一个用于绝对高度的组地址等......唯一知道百叶窗确切位置的组地址是**绝对高度值状态**的组地址。 <br/>
使用此状态组地址，您可以更新属于场景的百叶窗模块的控制组地址。 请参阅 wiki 中的示例。

<pre>
// 保存属于场景的百叶窗执行器状态的函数示例。
msg.savevalue = true; 
msg.topic = "0/1/1";
msg.payload = 70;
return msg;
</pre>

**禁用场景节点** <br/>
您可以禁用场景节点（它禁用从 KNX BUS 自动接收电报，但节点仍然接受来自流的输入 msg）。 有时会建议禁用场景的调用和保存，例如，当晚上并且您从 KNX 按钮调用可升高或降低百叶窗的“电视场景”时，将不会调用或保存该场景。
<pre>
// 禁用场景节点的示例。 来自 KNX 总线的命令将被禁用。 节点仍然接受来自流的输入 msg！
msg.disabled = true; // Otherwise "msg.disabled = false" to re-enable the node.
return msg;
</pre>