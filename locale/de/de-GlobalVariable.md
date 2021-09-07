<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## KNX GLOBAL VARIABLE SETTING

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **Gateway**

> Gateway KNX.

- **Variablenname**

> Name der globalen Variablen. Es werden 2 Variablen mit diesem Namen erstellt, eine mit dem Suffix _READ (zum Lesen von Gruppenadressen) und die andere mit dem Suffix _WRITE (zum Schreiben von Gruppenadressen). Wenn der Variablenname beispielsweise "KNXGlobalContext" lautet, werden die beiden Variablen KNXGlobalContext_READ und KNXGlobalContext_WRITE erstellt. Da die globale Variable von allen Knoten aus sichtbar ist (auch von Nicht-KNX-Ultimate-Knoten), legen Sie aus Sicherheitsgründen einen anderen Namen als den Standardnamen fest. Klicken Sie unten auf der Seite auf den Beispiellink.

```javascript
// Eigenschaften der Variablen, sowohl beim Lesen als auch beim Schreiben
{
    address : "0/0/1",
    dpt: "1.001", 
    payload: true
}

```


- **Als globale Variable verfügbar machen**

> Wählen Sie aus, ob und wie Sie die globale Variable verfügbar machen möchten. Wenn Sie aus Sicherheitsgründen nicht auf den KNX-BUS schreiben möchten, lassen Sie "Nur Lesen".

- **BUS-Schreibintervall**

> Der Knoten überprüft die Variable in regelmäßigen Abständen mit dem Suffix _WRITE, um auf den KNX-Bus zu schreiben. Wählen Sie das gewünschte Intervall.

<br/>

**BEISPIEL**
> [Read and Write variable](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleGlobalContextNode)