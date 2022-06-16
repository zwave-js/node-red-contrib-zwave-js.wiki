The Associations API allows you to manage automations between specific devices,  
using the Z-Wave Associations Specification. The commands make use of an `AssociationAddress` object detailed below.
```javascript
/* The Association Address Object */
{
    nodeId: Number,
    endpoint: Number /* (optional - defaults to 0) */
}
```

## getAssociationGroups
Obtains the Association Groups, for the specified Address
```javascript
let Message = {
    payload: {
        mode: "AssociationsAPI",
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
        mode: "AssociationsAPI",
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
        mode: "AssociationsAPI",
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
        mode: "AssociationsAPI",
        method: "getAllAssociations",
        params: [<NodeID>]
    }
}
return Message
```

## addAssociations
Adds the collection of Associations, to the specified address and Group ID
```javascript
let Message = {
    payload: {
        mode: "AssociationsAPI",
        method: "addAssociations",
        params: [<AssociationAddress>,<GroupID>,[<AssociationAddress>,<AssociationAddress>]]
    }
}
return Message
```

## removeAssociations
Removes the the collection of Associations from the Association Address and Group ID
```javascript
let Message = {
    payload: {
        mode: "AssociationsAPI",
        method: "removeAssociations",
        params: [<AssociationAddress>,<GroupID>,[<AssociationAddress>,<AssociationAddress>]]
    }
}
return Message
```

## removeNodeFromAllAssociations
Removes the specified node, form all associations
```javascript
let Message = {
    payload: {
        mode: "AssociationsAPI",
        method: "removeNodeFromAllAssociations",
        params: [<NodeID>]
    }
}
return Message
```