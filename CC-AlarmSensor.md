## Get
See enum [Alarm Sensor Type](Enum-AlarmSensorType) for possible parameter values.  
`endpoint` is optional, and will default to 0, if not provided.
```javascript
let Message = {
    payload: {
        node: 12,
        endpoint: 2,
        class: "AlarmSensor",
        operation: "Get",
        params: ["Smoke"]
    }
}
return Message
```

## GetSupportedSensorTypes
`endpoint` is optional, and will default to 0, if not provided.
```javascript
let Message = {
    payload: {
        node: 12,
        endpoint: 2,
        class: "AlarmSensor",
        operation: "GetSupportedSensorTypes"
    }
}
return Message
```


