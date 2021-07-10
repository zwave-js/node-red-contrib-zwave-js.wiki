The Driver API, contains a small set of methods to aid in your setup. It also allows to obtain some network stats

## getValueDB
```javascript
let Message = {
    payload: {
        mode: "DriverAPI",
        method: "getValueDB",
        params: [...<NodeIDs>] /* Optional */
    }
}
return Message
```

## getControllerStatistics
```javascript
let Message = {
    payload: {
        mode: "DriverAPI",
        method: "getControllerStatistics",
    }
}
return Message
```

## getNodeStatistics
```javascript
let Message = {
    payload: {
        mode: "DriverAPI",
        method: "getNodeStatistics",
        params: [...<NodeID>s] /* Optional */
    }
}
return Message
```
