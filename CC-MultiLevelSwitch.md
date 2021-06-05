## Set
The set command allows providing a [Duration](Object-Duration) as the 2nd parameter.  
`endpoint` is optional, and will default to 0, if not provided.

```javascript
let Message = {
    payload: {
        node: 12,
        endpoint: 2,
        class: "MultiLevelSwitch",
        operation: "Set",
        params: [20]
    }
}
return Message
```

## Get
`endpoint` is optional, and will default to 0, if not provided.
```javascript
let Message = {
    payload: {
        node: 12,
        endpoint: 2,
        class: "MultiLevelSwitch",
        operation: "Get"
    }
}
return Message
```