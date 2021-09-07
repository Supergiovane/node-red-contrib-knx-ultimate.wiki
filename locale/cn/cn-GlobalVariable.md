<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## KNX 全局变量节点

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **网关**

> KNX网关.

- **变量名**

> 全局变量的名称。将创建 2 个具有此名称的变量，一个带有 _READ 后缀（用于读取组地址），另一个带有 _WRITE 后缀（用于写入组地址）。 例如，如果变量名称是“KNXGlobalContext”，则创建两个变量 KNXGlobalContext_READ 和 KNXGlobalContext_WRITE。 由于全局变量对所有节点（甚至非 KNX-Ultimate 节点）都是可见的，出于安全原因，请设置一个不同于默认名称的名称。 单击页面底部的示例链接。

```javascript
// 变量的属性，包括读取和写入
{
    address : "0/0/1",
    dpt: "1.001", 
    payload: true
}

```


- **公开的全局变量**

> 选择是否以及如何公开全局变量。 如果不打算在 KNX BUS 上写入，为了安全起见，请保留“只读”。

- **总线写入间隔**

> 节点定期检查带有_WRITE 后缀的变量以写入KNX 总线。
<br/>

**参考案例**
> [变量的读写](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleGlobalContextNode)