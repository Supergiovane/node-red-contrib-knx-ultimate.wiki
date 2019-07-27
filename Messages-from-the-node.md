### MESSAGE OUTPUT FORMAT

When the node receives a telegram ("write" or "response") from the KNX bus, it outputs a message.

```js
msg = {
    "topic": "1/1/1",
    "payload": 0,
    "knx": {
        "event": "GroupValue_Write" (or "GroupValue_Response"),
        "dpt": "1.001",
        "dptDetails": {
        "name": "DPT_Switch",
        "desc": "switch",
        "use": "G"
     },
    "devicename": "Kitchen Lamp", --only if ETS csv file is used--
    "source": "2.2.2",
    "destination": "1/1/1",
    "rawValue": [0]
}}
```

When the node receives a "read" requesto from the KNX bus, it outputs a message.

```js
msg = {
    "topic": "1/1/1",
    "payload": null,
    "knx": {
        "event": "GroupValue_Read",
        "dpt":"1.001",
        "dptDetails": {
        "name": "DPT_Switch",
        "desc": "switch",
        "use": "G"
    },
    "source": "2.2.2",
    "destination": "1/1/1",
    "rawValue": null
}}
```