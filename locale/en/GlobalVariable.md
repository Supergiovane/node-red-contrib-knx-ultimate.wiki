<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## KNX GLOBAL VARIABLE SETTING

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **Gateway**

> Gateway KNX.

- **Variable Name**

> Name of the global variable. 2 variables with this name will be created, one with _READ suffix (for reading group addresses) and the other with _WRITE suffix (for writing group addresses). For example, if the variable name is "KNXGlobalContext", the 2 variables KNXGlobalContext_READ and KNXGlobalContext_WRITE are created. Since the global variable is visible from all nodes (even non-KNX-Ultimate ones), for security reasons, set a name other than the default one. Click the sample link at the bottom of the page.

```javascript
// Properties of the variable, both in reading and in writing
{
    address : "0/0/1",
    dpt: "1.001", 
    payload: true
}

```


- **Expose as Global variable**

> Choose if and how you want to expose the global variable. If you do not intend to write on the KNX BUS, for safety, leave "read only".

- **BUS write interval**

> The node checks the variable with _WRITE suffix at regular intervals to write on the KNX bus. Choose the interval you prefer.

<br/>

**SAMPLE**
> [Read and Write variable](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleGlobalContextNode)