The Associations API allows you to manage automations between specific devices,  
using the Z-Wave Associations Specification. The commands make use of an `AssociationAddress` object detailed below.
```javascript
/* The Association Address Object */
{
    nodeId: Number,
    endpoint: Number (optional - defaults to 0)
}
```

## getAssociationGroups
Obtains the Association Groups, for the specified Address
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "getAssociationGroups",
        params: [<AssociationAddress>]
    }
}
return Message
```

## getAllAssociationGroups
Obtains all the Association Groups, for the specified node
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "getAllAssociationGroups",
        params: [<NodeID>]
    }
}
return Message
```

## getAssociations
Obtains the current Associations, for the specified address
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "getAssociations",
        params: [<AssociationAddress>]
    }
}
return Message
```

## getAllAssociations
Obtains all the Associations, for the specified node
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "getAllAssociations",
        params: [<NodeID>]
    }
}
return Message
```

## addAssociations
Add the collection of Associations, to the specified address and group ID
```javascript
let Message = {
    payload: {
        mode: "ControllerAPI",
        method: "addAssociations",
        params: [<AssociationAddress>,<GroupID>,[<AssociationAddress>,<AssociationAddress>]]
    }
}
return Message
```