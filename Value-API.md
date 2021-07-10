The Z-Wave JS Value API, is very much used to drive User Interfaces (as such is used on the UI tab).
You can however, still use it via a message only protocol.

It's a little more involved, and is generally not as straight forward to use.
One benefit however, is that it confirms that Values are actually updated.

## getDefinedValueIDs
```javascript
let Message = {
    payload: {
        mode: "ValueAPI",
        node: 2,
        method: "getDefinedValueIDs",
    }
}
return Message
```
## getValueMetadata
```javascript
let Message = {
    payload: {
        mode: "ValueAPI",
        node: 2,
        method: "getValueMetadata",
        params: [<ValueID>]
    }
}
return Message
```
## setValue
```javascript
let Message = {
    payload: {
        mode: "ValueAPI",
        node: 2,
        method: "setValue",
        params: [<ValueID>,<Value>]
    }
}
return Message
```
## getValue
```javascript
let Message = {
    payload: {
        mode: "ValueAPI",
        node: 2,
        method: "setValue",
        params: [<ValueID>]
    }
}
return Message
```
## pollValue
```javascript
let Message = {
    payload: {
        mode: "ValueAPI",
        node: 2,
        method: "pollValue",
        params: [<ValueID>]
    }
}
return Message
```