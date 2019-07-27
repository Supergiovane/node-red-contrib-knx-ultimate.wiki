# Samples

### Assuming you send a message from a **function node**, to a knx-ultimate node with Group Address and Datapoint properties set.

**Turn on/off a Lamp**
```js
return {payload:true}
```
```js
return {payload:false}
```

**Read Lamp Status**
```js
return ({
      readstatus: true,
    });
```
> You'll expect a "response" from the KNX bus, that you can read using a knx-ultimate node set to react to "response" messages. [Please see the node config wiki](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/2.-Node-Configuration)

