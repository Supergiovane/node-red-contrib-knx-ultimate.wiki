The Node Device accepts flow's input and transmits flow's output. Below, an explanation of the message's format to be sent to or trasmitted from the node.

### MESSAGE FORMAT

**msg.readstatus=true**
> Issues a read request to the KNX bus. You'll expect a 'response' from the bus. When you issue a 'read' request, you can only override the group address specified in the <b>Group Address</b>, with 

**msg.knx.destination**
> If you've selected <i>Listen to all Group Addresses (using ETS file)</i>, the node is able to issue a 'read' request to ALL group addresses specified in the ETS csv file.

**msg.payload**
> Value to be transmitted to the KNX bus. You can issue a write (default) or response request (based on the options <b>Output Type</b> above) to the KNX bus.

**msg.knx.event**
> "GroupValue_Write" or "GroupValue_Response", overrides the option <b>Output Type</b> above.

**msg.knx.destination**
> Overrides or sets the node's <b>Group Address</b>.

**msg.knx.dpt**
> Overrides or sets the <b>Datapoint</b> option. (Datapoints can be sent as 9 , "9" , "9.001" or "DPT9.001")


This is an example. All the properties (except the Payload) are optional.

```js
node.send ({
      payload: true,
      knx: {
        destination: "0/0/1",
        dpt: "1.001"}
    });
```