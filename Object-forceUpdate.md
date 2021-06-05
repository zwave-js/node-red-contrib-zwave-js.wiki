In Managed mode, providing an object of **forceUpdate**, will cause the driver to query the value, after a set command.  
the properties in the  **forceUpdate** object, are those that are provided in **VALUE_UPDATED** events.  
namely a `property` and sometimes `propertyKey`.

Whilst you can provide properties to override this query, such as an `endpoint`, and the `commandClass`, it is best to allow the driver to control this. For special circumstances however, you are free to modify it.

```javascript
let Message = {
    payload: {
        ...,
        forceUpdate: {
          property: "currentValue"
        }
    }
}
return Message
```