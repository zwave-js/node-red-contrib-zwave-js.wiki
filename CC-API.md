The Z-Wave JS CC API, is a no fuss, to the point and easy to use API.
 - Set the `cc`
 - Set the CC `method`
 - Provide any `params` the `method` needs.
 - Move on

# Examples
Turn on a binary switch
```javascript
let Message = {
    payload: {
        node: 2,
        cc: "Binary Switch",
        method: "set",
        params: [true]
    }
}
return Message
```
You can also specify an `endpoint`. i.e. for those devices that may have multiple outlets let say.
```javascript
let Message = {
    payload: {
        node: 2,
        cc: "Binary Switch",
        endpoint: 2,
        method: "set",
        params: [true]
    }
}
return Message
```
Or specify a duration, for the CC's that support a duration of time.
```javascript
let Message = {
    payload: {
        node: 2,
        cc: "Multilevel Switch",
        method: "set",
        params: [20,"1m20s"]
    }
}
return Message
```