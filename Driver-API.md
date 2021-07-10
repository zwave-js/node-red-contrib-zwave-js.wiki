The Driver API, contains a small set of methods to aid in your setup. It also allows to obtain some network stats

## getValueDB
```javascript
let Message = {
    payload: {
        mode: "DriverAPI",
        method: "getValueDB",
        params: [...<NodeID>s] /* Optional */
    }
}
return Message
```
