All events in your z-wave network, will be injected into your flow via the the **Z-Wave Controller** node and the **Z-Wave Device** node, if you have set that up.  

The event payload will have the following shape.  

```javascript
{
  payload: {
    node: <Node ID>,
    event: <EVENT NAME>,
    object: any
    timestamp: "23-12-2020T12:23:23+000",
  }
}
```