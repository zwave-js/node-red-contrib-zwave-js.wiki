The Controller API, is used for network wide operations, but offers some utility methods also.  
Its responsible for starting or stopping an Inclusion process for an example, as well as healing your network.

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
        params:["Europe"]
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
        params:[true]
    }
}
return Message
```