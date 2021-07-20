All events in your z-wave network, will be injected into your flow via the the **Z-Wave Controller** node and the **Z-Wave Device** node, if you have set that up.  

The event payload will have the following shape.  

```javascript
{
  payload: {
    node: 10,
    event: "SOME_EVENT",
    object: {},
    timestamp: "23-12-2020T12:23:23+000",
  }
}
```

The contents of `object` differs between the type of event, an object may not even be provided, if no data is to be utilized.  
The same can be said for `node`, if the event is not node specific, then ti will not be provided.

See the event table below, for all possible events:

| event           | node     | object    |
|-----------------|----------|-----------|
|NODE_ADDED       |&#10004;  |           |
|NODE_REMOVED     |&#10004;  |           |
|NODE_NAME_SET    |&#10004;  |&#10004;   |
|NODE_LOCATION_SET|&#10004;  |&#10004;   |