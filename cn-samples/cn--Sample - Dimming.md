# 案例介绍

假设您从 **函数节点** 向设置了组地址和数据类型的 knx-ultimate 节点发送消息。<br/>

## 相对调光
要将灯调暗，需要传递调光方向（增加/减少）和调光值（实际百分比）<br/>
创建一个 knx-ultimate 节点，组地址设置为相对调光地址，数据点设置为 3.007.<br/>
请注意，需要在 knx-ultimate 配置高级选项的“输出（将数据报发送到 KNX BUS）”部分中取消选中**“仅在更改时才将有效负载发送到总线（RBE 过滤器）”**。
然后添加一个函数节点，并粘贴这段代码<br/>

**增加亮度**

```javascript

// 参数“data”表示调光命令的相对量（调光多少）
// 参数“data”的取值是0-7
// 参数 decr_incr:1 增加亮度
// 参数 decr_incr:0 减少亮度
msg.payload={decr_incr: 1, data: 5};
return msg;

```

**减少亮度**

```javascript

// 参数“data”表示调光命令的相对量（调光多少）
// 参数“data”的取值是0-7
// 参数 decr_incr:1 增加亮度
// 参数 decr_incr:0 减少亮度
msg.payload={decr_incr: 0, data: 5};
return msg;

```

## 绝对调光
要想自定义设置灯的绝对亮度值，需要将绝对亮度值发送到 knx-ultimate 节点<br/>
创建一个knx-ultimate节点并且绑定了组地址和数据类型 DPT5.001<br/>
然后在此节点前面增加一个函数节点，并且把以下内容粘贴到函数节点里<br/>

**设置灯光的绝对亮度值**

```javascript

msg.payload=50; // 可以输入0-100之间的整数
return msg;

```

