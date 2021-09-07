<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->

## KNX-ULTIMATE 设备节点配置说明
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-2.-Node-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **网关**

  > 选择 KNX IP 网关.

- **组地址.**

  > 组地址。 示例 0/0/1，要读/写的 KNX 组地址。也可以通过传递输入 msg 来覆盖它 <code>msg.destination</code>.

- **数据类型**

  > KNX 定义的数据类型 (DPT). 可以通过使用 <code>msg.dpt</code> 自定义组地址.</dd>

- **通用模式（监听所有组地址）**

  > 该节点将对所有组地址做出反应。 作为输入，将通知一条消息，其中包含使用 ETS csv 文件中指定的数据点正确解码的有效负载。 作为输出，它使用 ETS csv 文件中指定的正确数据点自动解码数据。
  > **如果您尚未导入 ETS csv 文件**，则该节点充当盲接收器/发射器。 在这种情况下，除了有效数据之外，您还需要指定要传输到 KNX 总线的数据类型。 一旦来自 KNX 总线的电报到达，除了 RAW 数据报，节点将尝试自动解码数据报并输出有效数据。

- **节点名称**

  > 给节点起个别名，方便记忆

- **主题**
  > 节点的主题. 如果为空，将使用 _组地址_ 值。

## 高级选项

---

- **输入直通**

  > * <code>NO</code>: 输入的信息不会直通到输出<br/>
  > * <code>Yes</code>: 输入的信息会直通到输出<br/>
  > * <code>Yes, 但将输入消息放入输出消息的 msg.inputmessage 属性中</code>: 输入消息将与输出消息合并，但会合并到单独的 msg.inputmessage 属性中。 如果输入消息的属性名称与 knx-ultimte 输出消息属性冲突，这将非常有用。


### 输出（发送 KNX 数据报至总线）

- **输出类型**

  > * <code>写入</code>:<br/> 节点会将<code>msg.payload</code>作为“写入”消息（标准）发送到 KNX 总线。 <br/>
  > * <code>响应</code>:<br/> 节点会将 <code>msg.payload</code> 作为“响应”消息发送到 KNX 总线（如果您希望创建自己的“响应”，以响应读取请求）。<br/>
  > * <code>读取</code>:<br/> 节点将向 KNX 总线发送“读取”请求（然后您将期望来自被查询设备的“响应”类型的电报）。<br/>
  > * <code>没有输出. 仅更新（更新值而不向 KNX 总线发送任何电报）</code>：<br/>不会向 KNX 总线发送任何内容。 只有属于同一组地址的所有节点的数据才会被更新。 这在虚拟设备中很有用。 请参阅 wiki 中的示例。<br/>
  

- **仅在更改时才将数据发送到 KNX 总线（RBE 过滤器）**

  > RBE (异常报告) 过滤器，仅当数据发生变化时才传递数据。 仅当接收到的<code>msg.payload</code>与当前值不同时，设备节点才会写入到 KNX 总线。 例如，如果厨房灯亮起 (true) 并且您再次向节点发送 msg.payload=true ，则该值将不会再次写入总线。 这对于避免发生数据循环很有用。


### 输入 (监听来自 KNX 总线的数据报)

- **在连接/重新连接时发送 GrpValue 读取一次数据**
  > 在连接/重新连接时，节点将向 <b>组地址</b> 上指定的组地址发送“读取”请求，或者，如果 <i>通用模式（监听所有组地址）（使用 ETS 文件） </i> 被选中，在 ETS csv 文件中所有的组地址都会被读取。
  > KNX-Ultimate 将组地址的所有值保存在文件中，并且在 node-red 断开/重新连接/重新启动时，它们将再次可供所有节点使用。 您可以选择是从总线上读取还是从文件中读取节点值，或者从文件中读取节点值，如果没有文件，则从总线上读取。 如果您还选择了“GroupValue 响应事件”，则该值会从节点中发送出去。

- **仅当 KNX 总线的数据发生变化时才做出反应（RBE 过滤器）**

  > RBE（异常报告）过滤器仅在来自总线上的 KNX 电报发生更改时才传递流上的数据。 仅当接收到的 KNX 电报与当前节点中的数据（msg.payload）不同时，节点才会接收数据。 这对于避免数据循环很有用。

- **反馈组地址写入的事件**

  > 当选中时，节点会传输总线上的写入的事件数据（默认选项，经常用）

- **反馈组地址响应的事件**

  > 当选中时，节点会传输总线上的响应的事件数据（最好选上，配合读取一起用，用以更新状态）

- **反馈组地址读取的事件**

  > 当选中时，节点会传输总线上的读取事件的数据（这个一般不常用）

- **自动发送节点值作为对 KNX 总线的响应**
  > 仅在未选择“通用模式（侦听所有组地址）”时启用，它与 **反馈组地址读取的事件** 一起使用。 选中时，每当节点收到来自总线的读取请求时，它都会向 KNX 总线发送一个响应，其中包含存储的输出。 如果该值未知/未初始化，它会发送您在文本框中选择的默认值。

---

## 自定义 KNX 数据格式

此部分允许操作来自 KNX总线上的数据并且可以格式化输出到流。</p>
### 数值 

- **乘**

    > 乘以或除以该值。

- **小数**

    > 选择要保留的小数位数。（四舍五入）

- **负数**

    > 如果这些没有意义，有时可能需要操纵负值。 例如，如果您有一台关闭的洗衣机，并且连接了一个功率计，有时功率计会显示负值，例如 -0.4 瓦。 使用此选项，您可以在每次值为负时发送 0。

<br/>
<br/>

## 其他文章
* [网关配置](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/1.-Gateway-configuration)
* [从设备节点接收消息](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/3.-Messages-from-the-node)
* [发送消息到设备节点](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/4.-Messages-to-the-node)
* [设备节点数据保护](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)
* *案例*
  * [设备节点案例](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-SamplesHome)

<br/>
<br/>
<p>
    <table style="font-size:12px">
        <tr>
        <th colspan="2" style="font-size:14px">节点状态颜色说明</th>
        </tr>
        <tr>
        <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greendot.png"></img></td>
        <td> GroupValue 写入</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greenring.png"></img></td>
            <td>数据循环保护。 <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki" target="_blank">请参阅这个页面</a></td>
        </tr>
        <tr>
        <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/bluedot.png"></img></td>
        <td>GroupValue 响应</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/bluering.png"></img></td>
            <td>自动发送节点值作为对 BUS 的响应。 <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Virtual-Device" target="_blank">请参阅虚拟设备。</a></td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greudot.png"></img></td>
            <td>GroupValue 读取</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/greyring.png"></img></td>
            <td>RBE 过滤器: 没有发送电报。</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/reddot.png"></img></td>
            <td>错误或断开连接。</td>
        </tr>
        <tr>
            <td><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/redring.png"></img></td>
            <td>由于循环引用组地址，节点已禁用。 <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki" target="_blank">请参阅这个页面。</a></td>
        </tr>
    </table>
</p>