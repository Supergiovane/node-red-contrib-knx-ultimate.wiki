# 疑难解答
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/5.-FAQ-Troubleshoot"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-5.-FAQ-Troubleshoot"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-5.-FAQ-Troubleshoot"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-5.-FAQ-Troubleshoot"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

> 作者引言
> 
> *首先感谢您使用我的一个node-red节点！ 我在这个节点上做了很多工作，我希望你会喜欢我向所有用户提供我的工作的努力。<br/> 
如果你在使用过程中可能会遇到一些问题。 <br/>**别担心**，我们会找到你的问题所在，因为 **knx-ultimate 插件**，它在全球有大约一千个安装，我也在家里使用这个程序。 所以有疑问，请先按照常见问题进行解决，如果常见问题中没有的话，请提issue。*

<details><summary>节点没有工作</summary>

#### 参考以下方法

- 你有没有添加网关（多播或单播） [网关配置](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/1.-Gateway-configuration) with the IP and Port pointing to your KNX/IP Router/Interface?
- 如果你用的是KNX-IP **Router**, 你需要输入多播地址 **224.0.23.12** 和端口号 **3671**
- 如果你用的是KNX-IP **Interface**, 你需要输入网关的IP地址和端口号， 例如IP地址 **192.168.1.22** 端口号 **3671**
- 如果你有 **两个或者多个网络接口** (例如树莓派), 那么需要在网关配置界面选择一下网络接口 [网关配置](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/1.-Gateway-configuration), 或者禁用wifi. 记得 **重启 node-red**!
- 只有经过认证的纯 KNX/IP 路由器（首选）或纯 KNX/IP 接口。 千万别把所有功能都附加在网关上，比如代理设置，或者其他功能； **网络和KNX之间的通讯稳定性才是最重要的**
- 如果你有一个 **IP interface** 试试禁止ACK请求在[网关配置](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/1.-Gateway-configuration)选择*抑制ACK请求*  .
- 如果你碰到了 **只能接收消息但是无法发送消息** ，请在下面的问题中找解决方法
- 如果你在一个容器内运行Node-Red, **在容器启动的时候延迟node-red启动**. 有用户反映node-red启动时以太网链接不上. 您可以通过手动停止 node-red，在启动时禁用 noder-red 的自动启动，重新启动容器，等待 2-3 分钟并手动启动 node-red 来尝试它。如果 KNX-Ultimate 有效，问题就是容器设置的问题。

</details>

<details><summary>节点停止工作</summary>

#### 参考以下方法

- 参考 **节点无法工作** .
- 检查并**禁用**交换机/路由器上的 DDOS 保护或 UDP 洪水保护。否则可以阻止KNX的UDP数据包。
- 在电脑上尝试直接连接 KNX/IP 路由器/接口和node-red。
- 如果您使用 KNX/IP 接口，请确保没有达到最大连接限制（请参阅 KNX/IP 接口的用户手册）。 **KNX/IP 路由器** 更可取，它们没有连接限制。

</details>

<details><summary>KNXD 配置</summary>

#### 参考以下方法

- 如果你在一个机器上同时运行 **knxd** 和**node-red**, 请使用127.0.0.1作为网络地址, 否则knxd会出现问题.
- 如果你使用的是 **knxd**, 请检查过滤表并相应地更改 KNX 配置节点的物理地址。
- 在网关配置页面的高级选项中启用 **发送消息到所有相同的组地址** 

</details>

<details><summary>在ETS中看到消息，但是继电器没有动作</summary>

#### 参考以下方法

可能安装了其他 Node-Red KNX 插件

- 在node-red的节点管理中，卸载其他knx插件只保留knx-ultimate插件
- 如果使用 **IP接口网关** 尝试在网关配置页面中禁用*抑制ACK请求*[网关配置](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/1.-Gateway-configuration).

</details>

<details><summary>我只能接收电报，不能发送 - 反之亦然</summary>

#### 参考以下方法

你得路由器可能启用了地址过滤功能

- 如果路由器启用了过滤，在ETS中进行测试。 如果是，请在 KNX 路由器的所有配置页面中允许 **forwarding**，或者根据路由器的过滤表更改 knx-ultimate 配置节点的物理地址。
- 如果您使用 **knxd**，请检查过滤表并相应地更改 KNX 配置节点物理地址。

</details>

<details><summary>来自节点的错误值</summary>

#### 参考以下方法

- 确认使用的是正确的数据类型，例如温度的数据类型是 DPT 9.001
- 最好在网关配置节点中导入 ETS csv 文件。 数据类型会比较准确
- 确保没有两个或更多 knx-ultimate 节点，具有 **相同的组地址**但是是**不同的数据点**。

</details>

<details><summary>如果我从 Node-RED 向节点发送消息，则流中具有相同组地址的其他节点不会收到/不响应此消息</summary>

#### 如果您使用隧道/单播连接，如 KNX/IP 接口或 knxd 那样，就会发生这种情况。

- 在网关配置页面的高级选项中启用 **发送消息到所有相同的组地址** 

</details>

<details><summary>它是否适用于安全的 KNX 路由器/接口?</summary>

#### 参考以下方法

如果设置为安全，则安全 IP 路由器/接口不起作用。 相反，如果您允许与路由器的不安全连接，它会起作用。

- 确保禁用安全路由或允许不安全的连接。
- 如果你觉得你可以被黑客入侵，你可以使用第二块以太网卡，用一根专用的 LAN 电缆将节点红色的机器直接连接到你的 KNX 路由器/接口。 在knx-ultimate config节点**绑定到本地接口**选项中，然后可以将该接口设置为默认的KNX/IP接口。
- 安全链接目前正在开发中~

</details>

<details><summary>什么是数据洪水保护</summary>

#### 参考以下方法

洪水保护可以防止node-red卡死, 由于在 1 秒的指定时间范围内发送到节点的信息数量过多<br/>
您可以发送到节点的最大消息数为每秒 120 个。 如果需要向节点发送大量消息，请考虑“延迟”节点，将每个消息延迟一点。<br/>
[参阅这里](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)

- 检查程序。向节点发送较少的消息或使用**延迟**节点。
- 使用 RBE 过滤器, 防止重复的数据循环发送。

</details>

<details><summary>已经导入了 ETS 文件，但有关于数据点的警告</summary>

#### 参考以下方法

在 ETS 编程中，专业编程人员一般都会给每个群组地址设置数据类型。<br/>
使用数据类型，设备节点会更准确的解析总线上发来的消息

- 听着你喜欢的音乐, 打开ETS给组地址都绑定好数据类型.
- 或者在导入文件的时候选择“没有数据类型的跳过”或者“给予一个假的数据类型1.001”
- 记得在设置数据类型的时候，帮子类型也设置一下，这样才会更准确。否则默认子类型为0.001. 如图所示 ![Subtype pic](https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/subtype.png)

</details>

<details><summary>循环参考保护</summary>

#### 参考以下方法

通过禁用具有相同组地址链接的两个节点，循环引用保护可避免您的节点node-red无响应以及 KNX 系统无法控制。<br/>
例如，如果您将具有组地址 0/1/1 的节点的 **输出** 引脚链接到具有相同组地址 0/1/1 的另一个节点的 **输入** 引脚，则开始保护。<br/>
[案例](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)

- 使用 RBE 过滤器, 防止重复的数据循环发送。

</details>

<details><summary>仍然有问题</summary>

#### 在github上提issue

- 打开一个issue [Github](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/issues). 

</details>

如果您觉得有帮助, 请作者喝杯咖啡吧☕  [![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg?style=flat-square)](https://www.paypal.me/techtoday) 