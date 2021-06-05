## Set
The set command allows providing a [Duration](Object-Duration) as the 2nd parameter.  

```javascript
let Message = {
    payload: {
        node: 12,
        class: "BinarySwitch",
        operation: "Set",
        params: [true]
    }
}
return Message
```

## Get
```javascript
let Message = {
    payload: {
        node: 12,
        class: "BinarySwitch",
        operation: "Get"
    }
}
return Message
```