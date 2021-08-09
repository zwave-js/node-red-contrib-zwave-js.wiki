The messages you send and receive are of a typical payload.  
the module only works with a `payload` object, and does employ the use of `topic` or any other `msg` part.

## Incoming Messages (messages from Z-wave into Node-RED)

All events in your z-wave network, will be injected into your flow via the **ZWave JS Controller** node and the **ZWave Device** node, if you have set that up, and the event is for the specified node(s)  

The event messages coming "out" of a z-wave node will have the following shape.  

```json
{
  "payload": {
    "node": 10,
    "event": "SOME_EVENT",
    "object": {},
    "timestamp": "23-12-2020T12:23:23+000",
  }
}
```

The contents of `object` differs between the type of `event`, an object may not even be provided, if no data is to be utilized.  
The same can be said for `node`, if the event is not node specific, then it will not be provided.

Detailing all object types might make for some unpleasant reading; it is best to attach a debug node to simply watch the messages as they are emitted. This will help you learn the functionality of your device.

See the event table below, for all possible events:

## Event Table

| event                       | node       | object    | Meaning                           |
| --------------------------- | ---------- | --------- | --------------------------------- |  
| NODE_ADDED                  | &#10003;   |           | A Node Was Added                  |
| NODE_REMOVED                | &#10003;   |           | A Node Was Removed                |
| NODE_NAME_SET               | &#10003;   |           | Node name was set                 |
| NODE_LOCATION_SET           | &#10003;   |           | Node location was set             |
| INCLUSION_STARTED           |            | &#10003;  | Include Mode Started              |
| INCLUSION_STOPPED           |            |           | Include Mode Stopped              |
| INCLUSION_FAILED            |            | &#10003;  | Include Failed                    |
| EXCLUSION_STARTED           |            |           | Exclude Mode Started              |
| EXCLUSION_STOPPED           |            |           | Exclude Mode Stopped              |
| EXCLUSION_FAILED            |            | &#10003;  | Exclude Failed                    |
| NODE_HEAL_STARTED           | &#10003;   |           | Started Healing A Node            |
| NODE_HEAL_FINISHED          | &#10003;   | &#10003;  | Finished Healing A Node           |
| NETWORK_HEAL_DONE           |            | &#10003;  | Done Healing Network              |
| NETWORK_HEAL_STARTED        |            |           | Started Healing Network           |
| NETWORK_HEAL_STOPPED        |            |           | Stopped Healing Network           |
| CONTROLLER_RESET_COMPLETE   |            |           | The controller was reset          |
| VALUE_UPDATED               | &#10003;   | &#10003;  | A Value Was Updated               |
| VALUE_NOTIFICATION          | &#10003;   | &#10003;  | A Value Notification Was Received |
| NOTIFICATION                | &#10003;   | &#10003;  | A Notification Was Received       |
| WAKE_UP                     | &#10003;   |           | A Node Has Woken Up               |
| SLEEP                       | &#10003;   |           | A Node Has Gone To Sleep          |
| INTERVIEW_COMPLETE          | &#10003;   |           | The node has been interviewed     |
| INTERVIEW_FAILED            | &#10003;   | &#10003;  | Could not interview node          |
| INTERVIEW_STARTED           | &#10003;   |           | Node interview started            |
| NODE_LIST                   |            | &#10003;  | Response to getNodes              | 
| VALUE_ID_LIST               | &#10003;   | &#10003;  | Response to getDefinedValueIDs    | 
| GET_VALUE_RESPONSE          | &#10003;   | &#10003;  | Response to getValue              | 
| GET_VALUE_METADATA_RESPONSE | &#10003;   | &#10003;  | Response to getValueMetadata      | 
| ASSOCIATION_GROUPS          | &#10003;   | &#10003;  | Response to getAssociations       |  
| ALL_ASSOCIATION_GROUPS      | &#10003;   | &#10003;  | Response to getAllAssociations    |  
| ASSOCIATIONS                | &#10003;   | &#10003;  | Response to getAssociations       |  
| ALL_ASSOCIATIONS            | &#10003;   | &#10003;  | Response to getAllAssociations    |  
| ASSOCIATIONS_ADDED          | &#10003;   |           | Associations Were Added           |  
| ASSOCIATIONS_REMOVED        | &#10003;   |           | Associations Were Removed         |  
| ALL_ASSOCIATIONS_REMOVED    | &#10003;   |           | All Associations Were Removed     |  
| VALUE_DB                    |            | &#10003;  | Response to getValueDB            |  
| NODE_NEIGHBORS              | &#10003;   | &#10003;  | Response to getNodeNeighbors      |  
| NODE_KEEP_AWAKE             | &#10003;   | &#10003;  | Response to keepNodeAwake         |  
| CURRENT_RF_REGION           |            | &#10003;  | Response to getRFRegion           |  
| RF_REGION_SET               |            | &#10003;  | Response to setRFRegion           |  
| RF_STATUS                   |            | &#10003;  | Response to toggleRF              |  
| FIRMWARE_UPDATE_COMPLETE    | &#10003;   | &#10003;  | Firmware Update finished          |  
| FIRMWARE_UPDATE_STARTED     | &#10003;   | &#10003;  | Firmware Update Started           |  
| FIRMWARE_UPDATE_ABORTED     | &#10003;   |           | Firmware Update Aborted           |  
| NODE_STATISTICS             |            | &#10003;  | Response to getNodeStatistics     |  
| CONTROLER_STATISTICS        |            | &#10003;  | Response to getControllerStatistics |  

## Outgoing Messages (messages from Node-RED sent to Z-wave)

Sending a command is no different to anything else in node red, wrap it in a `msg.payload` object

The shape of your message will match the form of the below structure.

In this example, we are using the CC API, and setting a value for the Binary Switch CC on node 5
```json
{
  "payload": {
    "node": 5,
    "mode": "CCAPI",
    "cc": "Binary Switch",
    "method": "set",
    "params": [true]
  }
}
```

`mode` is certainly always going to be needed, but the rest are dependent on the combination of `mode`, `method`, and which node you're sending to (i.e. the device node will not always require `node` value).  

<!--NOTE TO FUTURE EDITOR: Make these things links?-->
So, now that you understand the basics- explore the pages for each API, details for how the `Controller Node` and `Device Node` work, and start interacting with your devices! 
