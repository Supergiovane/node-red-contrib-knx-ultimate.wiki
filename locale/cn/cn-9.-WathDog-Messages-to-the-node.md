# 发送消息到看门狗节点

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-9.-WathDog-Messages-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

看门狗节点既接受流的输入也传输流的输出。 下面是要发送到节点或从节点传输的消息格式的说明。    

## 启用或者停用看门狗节点
要启动和停止看门狗，您可以将其作为消息传递给节点<br/>

**启用开门狗节点** <br/>
<pre>
msg.start = true;
return msg;
</pre>

**停止开门勾结点** <br/>
<pre>
msg.start = false;
return msg;
</pre>


## 即时更改 KNX/IP 路由器/接口设置

使用**msg.setGatewayConfig**，您可以更改之前在配置节点中设置的 KNX/IP 接口或路由器的 IP、端口、物理地址等<br/>
网关配置将更改设置并使用新参数重新连接。<br/>
请注意，如果重新启动 node-red，将会启用新的设置。<br/>
所有的参数都是可选项 <br/>
 <a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Sample---WatchDog" target="_blank">参考案例</a>.

```javascript
// IP: KNX路由器或者KNX接口的IP地址
// Port: KNX路由器或者KNX接口的端口号
// PhysicalAddress: KNX路由器或者KNX接口的IP物理地址 (这不是组地址，这是指示 KNX 中的安装物理设备的物理地址)
// BindToEthernetInterface: "Auto" (for 自动探测) 或者为网络接口名, 例如 "en0".
// 所有的参数都是可选项
msg.setGatewayConfig={IP:"224.0.23.12",Port:3671,PhysicalAddress:"15.15.1",BindToEthernetInterface:"Auto"};
return msg;
```

All properties are optional. For example, to only change the IP:

```javascript
// IP: IP of your KNX/IP Router or Interface
msg.setGatewayConfig={IP:"224.0.23.12"};
return msg;
```


**强制网关断开连接并禁用自动重新连接尝试** <br/>

```javascript

msg.connectGateway = false;
return msg;
```

**强制网关连接并启用自动重新连接尝试** <br/>

```javascript

msg.connectGateway = true;
return msg;
```




