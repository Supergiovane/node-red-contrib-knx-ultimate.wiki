![Logo](https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/logo-big.png)


该节点执行操作并从 KNX 总线读取电报。
想要实现这些功能，KNX IP路由器是必需的，您可能已经拥有了一个网关，并且您可能已经使用过过来自 npm 的其他 knx 节点。
我希望你喜欢这个插件，因为我已经付出了很大的努力去做我真正需要的一个使用简单而且方便，并且具有许多功能和 ETS csv 导出的组地址的插件。
在导航栏上，您可以选择维基页面获取更多知识。

## 特点

<details><summary>独立或使用 CSV 或 ESF 格式的 ETS 导出文件（ETS Inside）</summary>

您可以设置自己的组地址、数据点和设备名称，也可以导入 ETS 组地址列表并在输入组地址时自动填充数据点和设备名称。

</details>
<details><summary>自动填写</summary>

如果您导入了 ETS CSV 文件，只需开始在组地址文本框中键入组地址或设备名称，就会出现可能匹配的列表。 只需在列表中选择一个项目，并自动填充数据点和设备名称。 然后您可以接受自动填充的字段或更改它。

</details>
<details><summary>KNX 数据报的自动编码/解码</summary>

只需将简单的消息传输给节点（true、false、字符串或任何数字），然后接收一个简单（true、false、字符串或任何数字）即可在您的流中使用。

</details>
<details><summary>双重功能</summary>

该节点可以充当单个设备（例如具有组地址 0/0/1），也可以用作通用节点，捕获来自 KNX 总线的所有消息（在这种情况下，节点将向流输出综合消息 ，包含组地址、设备名称、自动解码的有效载荷和其他有用信息）。 节点也可以充当通用 KNX 发送器（您可以向节点传递消息，其中包含目标组地址、数据点类型和数据）。

</details>
<details><summary>模拟真实的 KNX 设备</summary>

您可以使用该节点来模拟物理上不存在的 KNX 设备。 该节点的行为与普通 KNX 设备完全相同，并且还将通过将当前数据值发送到 KNX 总线来响应来自 KNX 总线的读取请求。

</details>
<details><summary>可定制的状态显示</summary>

您可以选择要在状态中看到的内容（节点下方的数据）。 例如，您可以选择查看当前的消息数据和上次更新数据时间，或设备名称。

</details>
<details><summary>自我保护</summary>

节点数据的自我保护[节点的保护](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)

</details>
<details><summary>内置输入/输出滤波器</summary>

您可以选择激活或停用它。 如果处于激活状态，则节点仅在来自 KNX 总线或输入 msg 的数据发生变化时才会做出反应。

</details>
<details><summary>自动KNX接口类型</summary>

完全支持 IP 接口以及 IP 路由器。 建议使用 IP 路由器，因为在大型环境中设置简单且稳定性好。

</details>
<details><summary>兼容旧网关</summary>

“Suppress ACK”选项有助于兼容旧的 IP 接口，例如 Siemens SWG1 148-1AB22 IP 接口固件等...

</details>
<details><summary>多重选项</summary>

该节点使用“开箱即用”非常简单，但您可以将其整合以实现您想要的任何目标。

</details>
<details><summary>用于 KNX 备份连接和通知的看门狗节点</summary>

如果主路由器出现故障，您可以检查 KNX 总线连接的通信状况并切换到另一个 KNX/IP 路由器。

</details>
<details><summary>看门狗节点可即时更改 KNX 网关配置</summary>

通过 msg 以编程方式更改 KNX/IP 接口或路由器的 IP、端口等。

</details>
<details><summary>积极的开发</summary>

我自己在家里也使用这个插件，所以我花了很多精力来开发这个插件并且我可以非常快速地响应你的“github问题”

</details>



<br/>

### 使用 ETS CSV 文件
您可以导入 ETS csv 组地址文件，而不是为每个要控制的组地址创建 knx-ultimate 节点。
通过这个功能当你选择 **监听所有组地址** 的 knx-ultimate 节点成为通用输入/输出节点，就可以知道所有数据点、组地址和设备名称（例如：客厅灯）。 只需将数据发送到 knx-ultimate 节点，它就会使用正确的数据类型对其进行编码并将其发送到总线。 同样，当 knx-ultimate 节点收到来自总线的电报时，它会使用 ETS 文件中指定的数据点输出正确解码的数据。
> 您可以混合使用 knx-ultimate 节点，有些节点已选中 **监听所有组地址**，有些则未选中。 使用完全免费的！ 看看这个youtube视频，

<a href="https://youtu.be/egRbR_KwP9I"><img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/yt.png' width='60%'></a>

