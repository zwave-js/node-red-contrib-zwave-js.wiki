The messages you send and receive are of a typical payload.  
the module only works with a `payload` object, and does not employ the use of `topic` or any other `msg` part.

## Incoming Messages (messages from Z-wave into Node-RED)

All events in your z-wave network, will be injected into your flow via the **ZWave JS Controller** node and the **ZWave Device** node, if you have set that up, and the event is for the specified node(s)  

The event messages coming "out" of a z-wave node will have the following shape.  

```json
{
  "payload": {
    "networkId": 1,
    "node": 10,
    "event": "SOME_EVENT",
    "object": {},
    "timestamp": 1637014660258,
  }
}
```

The contents of `object` differs between the type of `event`, an object may not even be provided, if no data is to be utilized.  
The same can be said for `node`, if the event is not node specific, then it will not be provided.

`netwokrId`, denotes the source network

Detailing all object types might make for some unpleasant reading; it is best to attach a debug node to simply watch the messages as they are emitted. This will help you learn the functionality of your device.

See the event table below, for all possible events:

## Event Table

|event	|node	|object	|Meaning|
| --------------------------- | ---------- | --------- | --------------------------------- | 
|ALL_ASSOCIATION_GROUPS	|✓	|✓	|Response to getAllAssociations|
|ALL_ASSOCIATIONS	|✓	|✓	|Response to getAllAssociations|
|ALL_ASSOCIATIONS_REMOVED	|✓	|	|All Associations Were Removed|
|ALL_NODES_READY	|	|	|Zwave JS sent "all nodes ready" status|
|ASSOCIATION_GROUPS	|✓	|✓	|Response to getAssociations|
|ASSOCIATIONS	|✓	|✓	|Response to getAssociations|
|ASSOCIATIONS_ADDED	|✓	|	|Associations Were Added|
|ASSOCIATIONS_REMOVED	|✓	|	|Associations Were Removed|
|CONTROLER_STATISTICS	|	|✓	|Response to getControllerStatistics|
|CONTROLLER_RESET_COMPLETE	|	|	|The controller was reset|
|CURRENT_RF_REGION	|	|✓	|Response to getRFRegion|
|EXCLUSION_FAILED	|	|✓	|Exclude Failed|
|EXCLUSION_STARTED	|	|	|Exclude Mode Started|
|EXCLUSION_STOPPED	|	|	|Exclude Mode Stopped|
|FIRMWARE_UPDATE_ABORTED	|✓	|	|Firmware Update Aborted|
|FIRMWARE_UPDATE_FINISHED	|✓	|✓	|Firmware Update finished|
|FIRMWARE_UPDATE_STARTED	|✓	|✓	|Firmware Update Started|
|GET_VALUE_METADATA_RESPONSE	|✓	|✓	|Response to getValueMetadata|
|GET_VALUE_RESPONSE	|✓	|✓	|Response to getValue|
|HEALTH_CHECK_RESULT    |       |✓      |Node Health Check Result|  
|HEAL_NETWORK_DONE	|	|✓	|Done Healing Network|
|INCLUSION_FAILED	|	|✓	|Include Failed|
|INCLUSION_STARTED	|	|✓	|Include Mode Started|
|INCLUSION_STOPPED	|	|	|Include Mode Stopped|
|INTERVIEW_COMPLETED	|✓	|	|The node has been interviewed|
|INTERVIEW_FAILED	|✓	|✓	|Could not interview node|
|INTERVIEW_STARTED	|✓	|	|Node interview started|
|NETWORK_HEAL_STARTED	|	|	|Started Healing Network|
|NETWORK_HEAL_STOPPED	|	|	|Stopped Healing Network|
|NODE_ADDED	|✓	|	|A Node Was Added|
|NODE_HEAL_FINISHED	|✓	|✓	|Finished Healing A Node|
|NODE_HEAL_STARTED	|✓	|	|Started Healing A Node|
|NODE_KEEP_AWAKE	|✓	|✓	|Response to keepNodeAwake|
|NODE_LIST	|	|✓	|Response to getNodes|
|NODE_LOCATION_SET	|✓	|	|Node location was set|
|NODE_NAME_SET	|✓	|	|Node name was set|
|NODE_NEIGHBORS	|✓	|✓	|Response to getNodeNeighbors|
|NODE_REMOVED	|✓	|	|A Node Was Removed|
|NODE_STATISTICS	|	|✓	|Response to getNodeStatistics|
|NOTIFICATION	|✓	|✓	|A Notification Was Received|
|RF_REGION_SET	|	|✓	|Response to setRFRegion|
|RF_STATUS	|	|✓	|Response to toggleRF|
|SLEEP	|✓	|	|A Node Has Gone To Sleep|
|VALUE_DB	|	|✓	|Response to getValueDB|
|VALUE_ID_LIST	|✓	|✓	|Response to getDefinedValueIDs|
|VALUE_NOTIFICATION	|✓	|✓	|A Value Notification Was Received|
|VALUE_UPDATED	|✓	|✓	|A Value Was Updated|
|WAKE_UP	|✓	|	|A Node Has Woken Up|
|WATCHDOG	|	|✓	|Serilaport Monitoring event|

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
