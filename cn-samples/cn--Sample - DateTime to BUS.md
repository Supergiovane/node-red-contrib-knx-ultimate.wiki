# 发送时间/日期到KNX总线


<img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/datetime.png" width="70%"><br/>

**设置日期的数据类型为 DPT 11.001**


```javascript

// 这是 set date 函数节点里的内容
msg.payload = new Date().toString();
return msg;

```

**设置日期的数据类型为 DPT 10.001**


```javascript

// 这是 set time 函数节点里的内容
msg.payload = new Date().toString();
return msg;

```

**设置日期的数据类型为 DPT 19.001**


```javascript

// 设置 日期/时间 使用 DPT 19.001
// This sends both date and time to the KNX BUS
msg.payload = new Date();
return msg;

```


