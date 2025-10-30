🌐 Language: [EN](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Configuration) | [IT](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Logger-Configuration) | [DE](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Logger-Configuration) | [FR](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/fr-Logger-Configuration) | [ES](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/es-Logger-Configuration) | [简体中文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Logger-Configuration)

<!-- NAV START -->
导航: [首页](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Home)  
概览: [Changelog](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/blob/master/CHANGELOG.md) • [常见问题](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-FAQ-Troubleshoot) • [安全](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-SECURITY) • [文档：语言栏](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Docs-Language-Bar)  
KNX 设备: [网关](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Gateway-configuration) • [设备](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-KNX+Node+Configuration) • [KnxUltimate](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-knxUltimate) • [节点保护](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Protections)  
其他 KNX 节点: [场景控制器](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-SceneController-Configuration) • [看门狗](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-WatchDog-Configuration) • [日志节点](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Logger-Configuration) • [全局上下文](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-GlobalVariable) • [告警器](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Alerter-Configuration) • [负载控制](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-LoadControl-Configuration) • [查看器](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-knxUltimateViewer) • [自动响应](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-KNXAutoResponder) • [HA 翻译器](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HATranslator) • [物联网桥接](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-IoT-Bridge-Configuration)  
HUE: [Bridge](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Bridge+configuration) • [灯](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Light) • [电池](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Battery) • [按钮](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Button) • [接触](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Contact+sensor) • [设备软件更新](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Device+software+update) • [光照传感器](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Light+sensor) • [运动](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Motion) • [场景](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Scene) • [Tap Dial](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Tapdial) • [温度](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Temperature+sensor) • [Zigbee 连接](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-HUE+Zigbee+connectivity)  
示例: [日志](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Logger-Sample) • [Switch Light](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Switch-light) • [Dimming](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Dimming) • [RGB color](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---RGB-Color) • [RGBW color + White](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---RGBW-Color-plus-White) • [Command a scene actuator](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Control-a-scene-actuator) • [Datapoint 213.x 4x Setpoint](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---DPT213) • [Datapoint 222.x 3x Setpoint](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---DPT222) • [Datapoint 237.x DALI diags](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---DPT237) • [Datapoint 2.x 1 bit proprity](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---DPT2) • [Datapoint 22.x RCHH Status](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---DPT22) • [Datetime to BUS](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---DateTime-to-BUS) • [Read Status](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Read-value-from-Device) • [Virtual Device](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Virtual-Device) • [Subtype decoded](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Subtype) • [Alexa](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Alexa) • [Apple Homekit](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Apple-Homekit) • [Google Home](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---Google-Assistant) • [Switch on/off POE port of Unifi switch](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---UnifiPOE) • [Set configuration by msg](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample-setConfig) • [Scene Controller node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Sample-Scene-Node) • [WatchDog node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog) • [Global Context node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleGlobalContextNode) • [Alerter node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleAlerter) • [Load control node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleLoadControl) • [Viewer node](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/knxUltimateViewer) • [MySQL, InfluxDB, MQTT Sample](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Sample-KNX2MQTT-KNX2MySQL-KNX2InfluxDB)  
Contribute to Wiki: [Link](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/zh-CN-Manage-Wiki)
<!-- NAV END -->

---


# Logger（日志）

Logger 节点会记录所有报文，并输出一份与 ETS Bus Monitor 兼容的 XML 文件。

你可以用 file 节点将其保存到磁盘，或发送到 FTP 等。该文件可在 ETS 中用于诊断或回放报文。
该节点还可统计报文数量（每秒或自定义间隔）。 <br/> <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample" target="_blank">示例在此</a>

## 设置

|属性|说明|
|--|--|
| Gateway | KNX 网关。|
| Topic | 节点的 topic。|
| Name | 节点名称。|

## ETS 兼容的总线诊断文件

|属性|说明|
|--|--|
| Auto start timer | 在部署或启动时自动启动定时器。|
| Output new XML every (in minutes) | 多少分钟输出一次 ETS 兼容的 XML。|
| Max number of rows in XML (0 = no limit) | XML 在该时间窗口内的最大行数；0 表示不限制。|

## KNX 报文计数器

|属性|说明|
|--|--|
| Auto start timer | 在部署或启动时自动启动定时器。|
| Count interval (in seconds) | 以秒为单位向流程输出计数的间隔。|

---

# 节点输出

**PIN 1：ETS 兼容的 XML**

使用 file 节点保存 `msg.payload`，或发送至 FTP 等。

```javascript
msg = {
  topic: "MyLogger",
  payload: "CommunicationLog xmlns=http://knx.org/xml/telegrams/01 Telegram Timestamp=2020-03-27T07:32:39.470Z Service=L_Data.ind...." // XML 字符串
}
```

**PIN 2：KNX 报文计数**

每个计数周期输出：

```javascript
msg = {
  topic: "",
  payload: 10,
  countIntervalInSeconds: 5,
  currentTime: "25/10/2021, 11:11:44"
}
```

---

# 输入消息（INPUT）

ETS 兼容 XML 控制

**启动计时器**

```javascript
msg.etsstarttimer = true; return msg;
```

**停止计时器**

```javascript
msg.etsstarttimer = false; return msg;
```

**立即输出 XML**

```javascript
// 立刻输出 XML；若计时器在运行，则一并重启
msg.etsoutputnow = true; return msg;
```

报文计数器控制

**启动计时器**

```javascript
msg.telegramcounterstarttimer = true; return msg;
```

**停止计时器**

```javascript
msg.telegramcounterstarttimer = false; return msg;
```

**立即输出计数**

```javascript
msg.telegramcounteroutputnow = true; return msg;
```

## 参见

- [Sample Logger](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Logger-Sample)
