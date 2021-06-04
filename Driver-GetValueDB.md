This retrieves the value cache, that the driver uses for persistence, and is restored when the driver starts up.  
The cache, in 99.9999% of cases will be up-to date, as an when your devices send updates.  

An array of node IDs is optional, but if you have a large list of Devices, you may find this helpful

```javascript
let Message = {
    payload: {
        class: "Driver",
        operation: "GetValueDB",
        params:[Number, Number, Number...]
    }
}
return Message;
```