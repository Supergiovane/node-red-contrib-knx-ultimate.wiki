# 安全政策
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SECURITY"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SECURITY"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SECURITY"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-SECURITY"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

家庭自动化不是闹着玩的。 请考虑使用此插件来控制您的房屋或建筑物的所有危险。
例如，当您不在家时，一盏灯一直亮着，**可能会成为严重的火灾危险**。<br/>
所有无人值守的设备都会使您的建筑物处于危险之中。<br/>
更不用说，是否因为编程问题或 knx-ultimate 插件的 BUG，当一个孩子坐在中间时车库门关闭了。
**建筑安全** 必须是您的首要关注点。<br/>
请仅使用 knx-ultimate（但对于所有插件通常都相同）仅用于控制已通过其他认证方式保护的执行器。<br/>
对于上面的示例，车库门必须由**认证的机械或电子系统** 保护，以防止对人、动物或物品造成损坏。
knx-ultimate 存储库的开发者和参与该项目的所有开发者，对任何损害不承担任何责任，如您可以找到的 MIT 许可证所述 [MIT 许可证](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/blob/master/LICENSE).<br/>


## 家庭自动化规则

根据我的经验，我制定了一些**最佳实践**来保护我的家免受火灾、损坏和第三者的风险。<br/>
下面是一些有趣的自动化案例，给予参考。 希望你对此表示赞赏。<br/>

* 安装一个或多个空气开关，在您离开时切断整个房子的电源，只为最少数量的必要设备（如冰箱、报警面板、路由器交换机等）供电。 如果您在外出时需要一些自动化，您可以暂时打开主电源开关并重新获得完全访问权限。 这对于避免有人可能侵入您的家是有价值的，例如，访问安全不当、始终通电的 IOT 设备。
* 使用另一条广域网线路（例如 LTE 连接）安装冗余路由器。 万一你失去了一个 wan，你还有另一个可以依靠。
* 找到一种方法来**进入**您的家，即使在停电的情况下（例如，花园中某处的物理机械钥匙）。
* 找到一种方法来**退出**您的家，即使在停电的情况下（例如，在大门附近某处的物理机械钥匙）。
* 想办法在发生盗窃或火警时**逃离**家中（例如，通过阳台上的可伸缩梯子）。
* 仅使用专业且经过认证的消防安全系统，并由 KNX 进行指挥。 请注意，安全系统的 KNX 部分将成为可能出现问题的后门。 永远不要让 KNX 节点在没有密码的情况下解除您的安全系统。 如果您使用触摸屏，请避免使用**单按钮撤防**功能。 创建模拟安全面板**键盘**按压的按钮。
* 安装一个**医疗急救** KNX 按钮并将其放置在例如您的床边。 在紧急情况下，自动通知您的家人或可以帮助您的人，打开所有重要的灯，为护理人员创建**可见的入口模式**，打开门和通道，即使您成为 不自觉的。 重复一条音频消息以帮助 **医护人员装备**，例如使用您的 Sonos 扬声器，说明 **如何在您家中找到您**、**给谁打电话**、已经存在的**疾病** 你有。 您甚至可以使用 Alexa、Siri 或 Google Home 来触发这个 KNX 按钮（参见 wiki 的示例部分），以防您中风而无法移动。
* 安装 **KNX物理按钮** 
* 考虑到这一点：如果有人强迫和威胁你，千万不要进入你的家，特别是如果你的家人在里面。 一旦你在里面，**罪犯可以为所欲为**，而外面的任何人都不会关心你。 在您的外门和车库附近的某处安装一个 **紧急按钮**。
* 如果您安装了外部周界传感器，一旦有人在黄昏或夜晚进入周界，就通过至少 4 个（您家的每个角度一个）强大的探照灯照亮家中的一小时。
* 只要有人打开窗户、外门或百叶窗，即使您在家，也可以立即通过警报发出通知。



## 请记住：您是您财产安全的唯一责任人。 遵守法律，仅将此 KNX-Ultimate 节点视为自动化帮助，仅依赖经过认证且机械或电子安全的自动化设备。 考虑您的安全。 认为某些事情可能会出错或失败，因此要有备份，并且为了健康和安全风险，要有双重安全备份。 只有这样，您才能享受家庭自动化带来的帮助和乐趣！
