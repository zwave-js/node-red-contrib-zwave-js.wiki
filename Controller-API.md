The Controller API, is used for network wide operations, but offers some utility methods also.  
Its responsible for starting or stopping an Inclusion process for an example, as well as healing your network.

Whilst _most_ of the below, can be achieved using the User Interface Tab, the User Interface its self, is making use of the below.

## beginFirmwareUpdate
Update the Firmware for a ZWave Device
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "beginFirmwareUpdate",
        params: [<NodeID>, <TargetChipID>, <FileName>, <DataBuffer>]
    }
}
return Message
```

## abortFirmwareUpdate
Aborts a firmware update
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "abortFirmwareUpdate",
        params: [<NodeID>]
    }
}
return Message
```

## getRFRegion
Obtains the RF Region of your USB Stick
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "getRFRegion"
    }
}
return Message
```

## setRFRegion
Sets the RF Region of your USB Stick.  
Go [Here](https://zwave-js.github.io/node-zwave-js/#/api/controller?id=configuring-the-z-wave-radio) for a list of regions
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "setRFRegion",
        params: ["Europe"]
    }
}
return Message
```

## toggleRF
Turns on or off the usb Radio 
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "toggleRF",
        params: [true]
    }
}
return Message
```

## getNodes
Fetches a list of all nodes
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "getNodes"
    }
}
return Message
```

## keepNodeAwake
Keeps a node awake, until it's been allowed to fall back to sleep.  
Remember to switch back to `false`, else you could drain the battery of your device 
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "keepNodeAwake",
        params: [<NodeID>, true | false]
    }
}
return Message
```

## getNodeNeighbors
Returns the reported Neighbors, for a node as reported by the controller
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "getNodeNeighbors",
        params: [<NodeID>]
    }
}
return Message
```

## setNodeName
Sets the name of a node.  
If the Node supports the `Node Naming and Location` CC, the value is also written to the device
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "setNodeName",
        params: [<NodeID>,'Some Name']
    }
}
return Message
```

## setNodeLocation
Sets the location of the node  
If the Node supports the `Node Naming and Location` CC, the value is also written to the device
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "setNodeLocation",
        params: [<NodeID>,'Some Location']
    }
}
return Message
```

## refreshInfo
Re-interviews a z-wave device
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "refreshInfo",
        params: [<NodeID>]
    }
}
return Message
```

## hardReset
Resets your USB Z-Wave stick
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "hardReset"
    }
}
return Message
```

## healNode
Heals an Individual node
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "healNode",
        params: [<NodeID>]
    }
}
return Message
```

## beginHealingNetwork
Start a network wide heal
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "beginHealingNetwork"
    }
}
return Message
```

## stopHealingNetwork
Stops a network heal that is in progress.
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "stopHealingNetwork"
    }
}
return Message
```

## removeFailedNode
Removes a no longer communicating node from the network
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "removeFailedNode",
        params: [<NodeID>]
    }
}
return Message
```

## replaceFailedNode
Replaces a no longer communicating node from the network.  
The 2nd parameter states if the inclusion process for the replacement node, will be non secure,  
if not provided - inclusion will be attempted in secure mode.
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "replaceFailedNode",
        params: [<NodeID>, true]
    }
}
return Message
```

## beginInclusion
Begins an inclusion process
The parameter states if the inclusion process for the new node, will be non secure,  
if not provided - inclusion will be attempted in secure mode.
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "beginInclusion",
        params: [true]
    }
}
return Message
```

## stopInclusion
Stop an inclusion process
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "stopInclusion"
    }
}
return Message
```

## beginExclusion
Begins an exclusion process
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "beginExclusion"
    }
}
return Message
```

## stopExclusion
Stop an exclusion process
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "stopExclusion"
    }
}
return Message
```

## proprietaryFunction
Some controllers have proprietary functions built in.  
One example is to disable the LED on the Aeotec Gen5 Z Stick.  

The first argument is the manufacture function ID, and the 2nd is the data portion for that request.  
As an example, the byte array ```[0x01, 0x08, 0x00, 0xF2, 0x51, 0x01, 0x00, 0x05, 0x01, 0x51]```  
disables the LED on the GEN 5 Z-Stick,  
breaking it down we have the following Z-Wave serial API payload:  

```javascript
/* 
┌──── Serial API Stuff
| 0x01 - SOF
| 0x08 - Total Length
| 0x00 - REQ
| 0xF2 - Aeotec Set Configuration Function (Proprietary Function ID)
└────
┌──── User Request Data
| 0x51 - LED Configuration
| 0x01 - Configuration Value Size
| 0x00 - Value
| 0x05 - ??
| 0x01 - ??
└──── 
┌──── Serial API Stuff
| 0x51 - Serial API Checksum
└──── 
*/
```
This means we do:

```javascript

let OffBufferData = Buffer.from([0x51, 0x01, 0x00, 0x05, 0x01]) /* User Request Data */
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "proprietaryFunction",
        params: [0xF2, OffBufferData]
    }
}
return Message
```

The serial API parts will be provided for you internally.