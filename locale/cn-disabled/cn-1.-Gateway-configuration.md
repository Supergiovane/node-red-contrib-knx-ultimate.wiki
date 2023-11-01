<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/1.-Gateway-configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-1.-Gateway-configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-1.-Gateway-configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-1.-Gateway-configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

为了能够与 KNX 总线交互，你需要配置节点的KNX-IP网关。它初始化是 ETH/KNX 路由器的多播地址（224.0.2.12）以及默认端口（3671）。

如果你得IP网关不支持多播那么你可以将它改为单播地址，就是你得网关IP地址。

* **名称**
> 设备节点的名称.

* **普通的KNX连接**
> 设备节点以普通模式连接到 KNX 网关（这是最简单和最容易配置的连接，但不提供从设备节点到 KNX/IP 网关的 IP 电报加密）. <br/>
> * **网关IP/Hostname**: ETH/KNX 路由器组播地址或接口单播 IP 地址，类型为自动发现. **这是必填项** 如果你有 KNX/IP 接口，请使用该接口的 IP 地址，例如 192.168.1.22，如果您有 KNX/IP 路由器，请使用多播地址 224.0.23.12.<br/> 如果输入 **EMULATE** 代替 IP 地址，这样就会生成一个虚拟网关（在这种情况下，节点将不与 KNX BUS 通信）。 此选项对于进行测试有很大的帮助。 <br/>
> * **Port**: ETH/KNX 路由器/接口端口（3671）.<br/>

* **KNX 安全连接 (预计2021 年 12 月上线**
> 该节点以安全和加密模式连接到 KNX 网关。 需要从 ETS 导出“密钥”文件，其中包含加密连接的所有详细信息，并将其导入 *密钥文件* 字段。 在这里你可以看到如何从 ETS 导出密钥文件：https://youtu.be/OpR7ZQTlMRU <br/>
> * **密钥文件**: 将 ETS 导出的密钥文件的 XML 粘贴到此处。 你可以在此处查看如何从 ETS 导出密钥文件：https://youtu.be/OpR7ZQTlMRU。 KNX-Ultimate 将使用该文件的加密密钥的哈希值，以便使用 KNX 安全协议进行通信。<br/>
> * **密码**: 输入在导出 ETS 密钥文件时使用的密码。<br/>
> * **登录**: 按此按钮解密密钥文件并验证密码是否正确。 <br/>

* **绑定到本地网络接口**
> 节点将使用此本地网络接口进行通信。 如果选择“自动”则会进行自动选择。 如果有多个局域网连接，例如以太网和 Wifi，强烈建议手动选择网络接口，否则并非所有 UDP 报文都能到达您的计算机，因此节点可能无法按预期工作。


* **在启动时自动链接到KNX总线**

选择是否在启动时自动连接到 KNX BUS。 默认为是。 如果选择“否”，则必须手动连接到 KNX 总线，方法是将 msg.connectGateway = true 发送到 看门狗 节点。 有关如何手动连接/断开连接和动态更改配置的进一步说明，请参阅 Wiki（看门狗节点）。

## 高级选项

* **KNX 物理地址**
> 本地 KNX 物理地址，标识 KNX 设备。 默认“15.15.22”。 这不是组地址，它代表 KNX 系统中 KNX 设备的唯一地址.

* **向所有具有相同组地址的节点发送消息**
> 当您的网关是 **KNX/IP 接口**（不是 KNX/IP 路由器）或单播模式下的 **knxd** 并且如果您的流上有多个节点且具有相同的 *组地址*, 每当您向节点发送 MSG 时，具有相同 *组地址* 的其他节点不会对此发送的消息做出反应。 将此选项设置为 *true*（默认），其他节点会收到已发送的电报。 如果您使用 KNX/IP 路由器作为网关，则此行为已内置于网关中，**此选项将被忽略**。

* **在状态中显示上次更新日期和时间**
> 显示上次更新日期和时间，格式为 (day, hh:mm:ss);

* **在状态中显示设备名称（需要勾选“监听所有组地址”）**
> 在节点状态中显示设备名称。 如果选中“监听所有组地址”，则仅考虑此选项。 以此显示 KNX 设备的名称。

* **在状态中显示数据类型**
> 显示设备节点的 KNX 数据类型。 

* **抑制来自总线上重复（R-Flag）电报**
> 启用后，此选项会抑制来自总线上标记为“重复”（带有 R 标志）的报文。 网关不会对来自 KNX 总线的电报做出反应，标记为“重复”。 每当 KNX 设备向总线发送电报到特定组地址时，它会等待确认信号，确认电报已到达。 如果它没有收到这个确认，它会再次发送相同的电报（最多 3 次）。 这可能导致 KNX-Ultimate 节点输出多个 msg。 您可以通过在标准 KNX-Ultimate 节点上设置 RBE 过滤器来避免这种情况，但对于设置为“通用”的 KNX-Ultimate 节点，RBE 过滤器不可用，因此您必须启用此选项。 https://support.knx.org/hc/en-us/articles/115003805665-Multiple-LL-acknowledgements

* **抑制 ACK 请求**
> 此选项有助于与旧的 Siemens SWG1 148-1AB22 IP 接口固件和其他不喜欢 ACK 的 EHT/KNX 接口兼容。 默认“未选中”， 选中的话会提升兼容性

* **每个电报之间的延迟（以毫秒为单位）**
> 此选项允许你指定发送到 KNX 总线的每个报文之间的延迟。 如果你的 KNX/IP 接口/路由器在接收以太网报文时遇到问题，或者在 ETS 调试器中丢失了一些报文，请增加延迟时间。 默认值是 50。另一个选项 **and进一步乘以延迟仅在 -read-telegrams** 之间，如果您想进一步增加 *读取* 电报之间的延迟 **only** ，它很有用，具有较低的优先级。 例如，如果您将延迟设置为 ***50ms***，并将此值设置为 ***10x***，则 * 读取 * 电报之间将有 500 毫秒的延迟。 其他 *写入* 和 *响应* 电报之间的延迟保持为 50 毫秒。

* **日志等级**
> 定义底层 KNX 库的日志级别。在出现问题时选择调试。通常，不需要更改此设置；默认设置为“信息”

* **所有流中的设备节点列表**
> 这是你插入到node-red流程中的所有 设备 节点的列表。 例如，这对于复制每个组地址并将其粘贴到 KNX 路由器过滤器表中非常有用。 或者可以检查一下，如果错误地添加了两个具有相同组地址但具有不同数据类型的 设备 节点。

<img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/etslogo.png'>

### 使用 ETS CSV 或 ESF 文件
你可以导入 ETS csv 组地址文件，或者从 V1.1.35 开始，就可以导入 ESF 文件了（例如，如果您只有 ETS Inside），而不是为每个组地址创建 设备 节点以进行控制. 支持的 ETS 版本：ETS 4 及更高版本。<br/>
多亏了这个功能，如果选择 **通用模式（侦听所有组地址）** 的设备节点成为通用的输入/输出节点，这样就可以知道所有数据点、组地址和设备名称（例如：客厅灯 ）。 只需将有效消息发送到设备节点，它就会使用正确的数据类型对其进行编码并将其发送到总线。 同样，当设备节点收到来自总线的电报时，它会使用 ETS CSV 或 ESF 文件中指定的数据类型输出正确解码的有效信息。
从 **Version 1.1.11** 开始，可以使用 **通用模式 (监听所有组地址)** 选项，而无需导入 ETS CSV 或 ESF 文件。 当你需要向节点传递一条消息，其中包含数据点类型和值。 一旦节点收到来自 KNX 总线的电报，它就会输出一个 RAW 值，除此之外，它会在不知道数据类型的情况下尝试解码该值。<br />
从 1.4.18 版本开始，您还可以在此字段中简单地输入文件的路径（例如：/home/pi/mycsv.csv）。<br/>
**注意**：*ETS CSV组地址导出文件* 是最佳选择，因为它包含具有子类型的精确数据类型。 *ETS ESF 导出文件* 更简单，但是它没有子类型。<br />
如果两者都可以使用，请优先选择 **ETS CSV 组地址导出文件**，因为 ESF 会导致错误的输出值。 每次导入 **ESF** 文件时，请手动检查并最终调整数据点。<br /> From version 1.4.1 you can import group addresses also at runtime, via msg, using the WatchDog node. <br />

> 您可以混合使用 设备 节点，其中一些带有 **通用模式（监听所有组地址）** 选中，而另一些则不选中。 你是完全免费的！


<br />
<br />
<img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/yt.png'>


* **ETS CSV 组地址列表导入**

  ***ATTENTION: THERE MUST NOT BE TABULATION CHARACTERS IN THE NAME OF THE GROUP ADDRESS***

**如果组地址没有数据类型**
> 如果组地址没有在 ETS 中设置数据点，您可以选择**停止并中止导入**，**跳过受影响的组地址**，或**添加带有假数据类型的受影响组地址并继续导入**。<br/ >

**如何导出 ETS -> CSV <- 组地址列表**
> 在 ETS 上，单击组地址列表，然后右键单击，然后选择“导出组地址”。 在导出窗口中，选择以下选项： <br />
> **输出格式**: CSV <br />
> **CSV 格式**: 1/1 名称/地址 <br />
> **导出表头行**: 勾选 <br />
> **CSV 分隔符**: 制表器.  <br />
> 然后将文件内容粘贴到这里. <br />
> 请注意，ETS CSV 文件必须包含每个组地址的数据类型.  <br />
> 该节点在使用之前会解析您的 ETS CSV 文件，并将在 Node-Red 页面的 调试页面 中告诉您结果. <br />
> 结果会有两种类型：**ERROR** 和 **WARNING** <br />
> **ERROR** 当未为组地址指定数据类型时发生。 这是一个严重错误，会停止导入 ETS CSV 文件的过程。 <br />
> **WARNING** 当未指定数据类型的子类型时发生。 在这种情况下，节点解析器将附加一个默认值，但会警告您应该通过添加子类型来监视和更正数据类型。 子类型是位于“.”右侧的数字。 在数据类型中（例如：5.001）。<br />
> Note: the fields must be surrounded by **"** For example:<br />
>>"Group name"	"Address"	"Central"	"Unfiltered"	"Description"	"DatapointType"	"Security"<br />
>>"Attuatori luci"	"0/-/-"	""	""	""	""	"Auto"<br />

**如何导出 ETS -> ESF <- 组地址列表**
> 在 ETS 窗口中，选择您的项目，然后单击导出图标（带有向上箭头的图标）<br />
> 选择以 ESF 格式导出项目（不是默认的 .knxprod）<br />
> 然后复制文件内容并将其粘贴到网关配置“ETS 组地址列表”字段中。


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
